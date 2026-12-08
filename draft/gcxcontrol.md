---
layout: post
title: "CX Agent Studio: Agent Design, Handoff Rules & Python Callbacks"
subtitle: "Balancing agent topology with voice and chat latency, and enforcing hard business rules beyond the system prompt"
excerpt: "Moving past a PoC in Gemini Enterprise for CX (GECX / GCX) requires deterministic control without hurting voice and chat latency. A practical breakdown of single-agent vs. multi-agent design in CX Agent Studio, Handoff rules (transferRules), Python lifecycle callbacks, Dialogflow CX legacy reuse, and Cloud Run boundaries."
description: "Practical Google Cloud CX Agent Studio (GECX / GCX) architecture guide covering single-agent vs. multi-agent design, Handoff rules, and Python callbacks. Includes transferRules, before_tool_callback and after_tool_callback patterns, Dialogflow CX migration guidance, and Cloud Run boundaries."
thumbnail-img: /assets/img/gecx/05-cx-agent-studio-python-callbacks-gcp.png
share-img: /assets/img/gecx/05-cx-agent-studio-python-callbacks-gcp.png
readtime: true
share-title: "Inside CX Agent Studio: Single vs. Multi-Agent Design, Handoff Rules & Python Callbacks"
share-description: "Practical architecture patterns for Gemini Enterprise for CX (GCX): balancing single vs. multi-agent topologies, configuring deterministic Handoff rules and Python callbacks, and knowing when to move code to Cloud Run."
tags: [Google Cloud, GCP, Gemini Enterprise, Gemini Enterprise for CX, GECX, GCX, CX Agent Studio, Google ADK, Dialogflow CX, Cloud Run, Python, Conversational AI, Multi-Agent, AI Agents, Architecture]
---
# Inside CX Agent Studio: Single vs. Multi-Agent Design, Handoff Rules, and Python Lifecycle Callbacks

In my [previous post on Gemini Enterprise for Customer Experience (GECX / GCX) and CX Agent Studio](https://www.cloudbabble.co.uk/2026-11-20-gecx-architecture-guide/), I mentioned that low-code scaffolding makes it easy to get a PoC up and running, whereas taking a customer-facing assistant into production is a very different job.

In practice, control is usually where teams run into trouble first. If you leave routing decisions, API payload handling, and business rules entirely to natural language prompts, the assistant will breeze through ten happy-path demo questions in a workshop. Once real customers start using it, though, the edge cases show up straight away. The model hands off to an account agent before checking authentication, pulls a large unfiltered API response into the context window, or quietly drops a formatting rule three turns into a chat.

Adding more uppercase warnings to the system prompt rarely fixes this for long. In CX Agent Studio, it is much cleaner to let Gemini handle the conversation and reasoning, while putting the hard rules into code and configuration using Handoff rules and Python lifecycle callbacks.

---

## Agent topology in CX Agent Studio: starting with minimal agents

Before looking at rules or callbacks, start with the agent topology.

When I'm working with Google ADK, my natural instinct has always been a microservices approach to multi-agent solutions: give each agent a smaller, tightly scoped role to avoid confusion and improve consistency. In code-first ADK builds (especially async workflows or deterministic `SequentialAgent` and `ParallelAgent` pipelines that don't require an LLM router call between steps), that modular split works well.

In GCX and CX Agent Studio, my experience is actually the reverse: start with minimal agents, even as few as a single agent, and only split out specialised child agents as you near the limits of what that lean setup can handle cleanly.

The main reason is latency, which matters a lot in customer experience. On a voice channel, multi-second pauses break the flow of a call straight away. Even in web chat, users don't want to sit staring at a spinning loading icon while agents pass messages back and forth.

In CX Agent Studio, the `childAgents` relationship is a strict single-parent tree where control moves `PARENT_TO_CHILD` and back `CHILD_TO_PARENT`, never sideways between siblings. Every handoff therefore adds another LLM turn, and at 1 to 2 seconds per hop, an over-engineered multi-agent tree compounds latency fairly quickly.

The [CX Agent Studio documentation](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/agent) doesn't prescribe a target agent count, though Google Cloud's broader [agentic AI design pattern guidance](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system) points in the same direction. It recommends starting early builds with a [single agent](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system#single-agent-system) to refine your core logic, prompts, and tool definitions, and notes that [coordinator-routed sub-agents](https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system#coordinator-pattern) add extra model calls, token throughput, and latency.

That isn't an exhaustive rulebook, of course, but in practice the most common reasons I see for splitting out child agents tend to be:

* **Tool complexity and context bloat:** Rather than watching a fixed tool count, keep an eye on schema complexity and how much context each tool loads. A handful of large OpenAPI specs with overlapping descriptions can degrade tool selection and inflate prompt tokens faster than a larger set of simple, tightly scoped tools.
* **Security or auth boundaries:** Certain actions, such as account lookups or order changes, need to be gated behind authentication checks before the agent can touch them.
* **Conflicting personas or compliance wording:** One part of a customer journey might need relaxed, consultative advice while another requires strict, scripted regulatory wording or tighter guardrails.
* **Different model or latency tiers:** You may want a fast, lightweight model on the root agent for triage, while keeping a heavier reasoning model on a specific troubleshooting sub-agent.
* **Team ownership or external remote agents:** Larger organisations often have separate teams owning distinct domains (such as billing versus technical support), or an existing backend capability that already lives in an external ADK agent reached over the A2A protocol.

When you do decide to split, keep the tree shallow. Let the Root Agent handle greetings, top-level guardrails, clarifying questions, and routing so simple turns stay quick without dragging large tool schemas into every call.

> **Architectural note on Dialogflow CX:** CX Agent Studio still lets a child node hand off to a remote Dialogflow CX flow (`remoteDialogflowAgent`). Even so, I wouldn't advise building new Dialogflow CX intent flows just to get deterministic control. Dialogflow CX is the previous-generation product that GCX is built to succeed (its standalone legacy console was deprecated in late 2025). For greenfield work, stick to Handoff rules, Python callbacks, and custom agents inside CX Agent Studio. If you already have proven Dialogflow CX flows running in production, reusing them via a remote child agent is a sensible shortcut for faster delivery, just bear in mind that you are taking on technical debt that will likely need migrating off at some point.

---

## How to configure Handoff rules in CX Agent Studio

Once a solution genuinely outgrows a minimal setup and you introduce child agents, you need a reliable way to control how conversations move between them.

By default, CX Agent Studio lets the LLM planner decide when to transfer between a parent and child agent based on their descriptions and instructions. That works well enough for open-ended intent routing, but it isn't what you want when a transition depends on hard application state.

That's where Handoff rules come in. There is a small naming quirk worth knowing before you go looking for them: in the underlying `ces.v1` REST and gRPC API they are called `transferRules`, whereas in the CX Agent Studio Console UI they are labelled Handoff rules. To find them in the console, locate the agent node on the Agent Builder canvas, click the `+` button directly underneath it, and select Add handoff rules.

![CX Agent Studio: Single-Parent Tree & Handoff Rules](/assets/img/gecx/04-cx-agent-studio-handoff-rules-gcp.png "Google Cloud architecture diagram showing CX Agent Studio's single-parent Root and Child agent tree and its three routing mechanisms: dynamic LLM Planner transfers, forced deterministicTransfer rules via visual expressions or Python CallbackContext, and blocked disablePlannerTransfer rules.")
***Figure 1:** Single-parent agent hierarchy in CX Agent Studio, contrasting dynamic LLM planner routing with forced (`deterministicTransfer`) and blocked (`disablePlannerTransfer`) Handoff rules.*

Rules are evaluated in order (first match wins) and work in both `PARENT_TO_CHILD` and `CHILD_TO_PARENT` directions. You get two ways to override the planner:

### Forcing a transfer (`deterministicTransfer`)

This forces an immediate handoff to the target agent as soon as a condition evaluates to true, bypassing the LLM planner altogether. For straightforward checks, you can build conditions visually in the console against `text`, `number`, or `boolean` session variables (`expressionCondition`), such as handing back to the parent agent once `task_completed == true`.

The visual builder has two practical limits, though: it only lets you pick a single logical operator (`AND` or `OR`, not a mix of both), and it can't inspect `list` or `dict` variables. When you hit that ceiling, such as forcing a handoff to a specialist returns agent whenever a refund is requested and the order is either high-value or carries a restricted-item flag, you can switch to the Python option (`pythonCodeCondition`) and evaluate [`CallbackContext`](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/reference/python#class-callbackcontext) directly:

```python
def should_trigger_transfer_callback(callback_context: CallbackContext) -> bool:
    session_vars = callback_context.variables
    refund_requested = session_vars.get("refund_requested", False)
    order_total = session_vars.get("order_total", 0)
    order_flags = session_vars.get("order_flags", [])
    return refund_requested and (order_total >= 500 or "restricted_item" in order_flags)
```

***Example 1:** Python `should_trigger_transfer_callback` condition forcing a handoff on mixed `AND`/`OR` logic and a `list` session variable.*

### Blocking a transfer (`disablePlannerTransfer`)

This is the inverse guardrail, and in enterprise builds it's often the more useful of the two. When its expression condition evaluates to true, the LLM planner is blocked from transferring to that target agent.

Blocking transfers to an Account or Order Management child agent whenever `is_authenticated == false` is the classic example. Even if a user tries to steer or prompt-inject the conversation past verification, the planner can't enter that child agent until your authentication flow sets the session variable to true.

Note that unlike `deterministicTransfer`, `disablePlannerTransfer` uses an expression condition (rather than Python code). In the `ces.v1` API, that rule looks like this:

```json
{
  "childAgent": "projects/my-project/locations/eu/apps/my-app/agents/account-agent",
  "direction": "PARENT_TO_CHILD",
  "disablePlannerTransfer": {
    "expressionCondition": {
      "expression": "is_authenticated == false"
    }
  }
}
```

***Example 2:** `ces.v1` `transferRules` JSON payload blocking planner handoffs to an account child agent while `is_authenticated == false`.*
---

## The six Python lifecycle callbacks

While Handoff rules look after movement between agents, [Python lifecycle callbacks](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/callback) give you deterministic control inside an individual agent turn. Google's documentation makes an important distinction here: a tool's internal code is deterministic, yet whether and how the model invokes that tool is still non-deterministic. Callbacks run outside the model's control altogether, so the LLM can't skip or hallucinate around them.

Any agent in CX Agent Studio lets you attach Python hooks at six points in the execution loop. One minor detail to keep in mind when jumping between the docs and code is that the [`ces.v1` API schema](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/reference/rest/v1/Callback) names these in camelCase (such as `beforeToolCallbacks`), whereas the Python functions use snake_case (`before_tool_callback`). If you attach multiple callbacks to the same hook, they run sequentially in order, and returning an overridden response stops execution and skips any remaining callbacks for that step.

Think of multiple callbacks on the same hook like ordered firewall ACLs sitting in front of your backend API. Suppose you attach three callbacks to `beforeToolCallbacks` in this order:

1. **Callback 1 (Rate Guard):** Blocks excessive repeat calls within the same session.
2. **Callback 2 (Cache Check):** Checks whether the requested record was already fetched earlier in the chat.
3. **Callback 3 (Input Normaliser):** Formats postcodes and uppercase SKU strings before the API request goes out.

On a fresh lookup, all three callbacks return `None`, running `1`, `2`, `3` in sequence before calling the real API. If the user asks about the same record a minute later, Callback 1 returns `None`, then Callback 2 finds the cached result and returns `{"status": "Dispatched"}` directly. At that point execution stops for that step: Callback 3 and the external API call are both skipped, and the cached dictionary goes straight back to Gemini.

Just like firewall rules, list order matters. Any callback that should always run (such as an audit counter returning `None`) belongs at the top of the list, ahead of any guard or cache check that might return early.

![CX Agent Studio: The Six Python Lifecycle Callbacks](/assets/img/gecx/05-cx-agent-studio-python-callbacks-gcp.png "Google Cloud architecture diagram illustrating a single CX Agent Studio agent execution turn with all six Python lifecycle callback hooks: beforeAgentCallbacks, beforeModelCallbacks, afterModelCallbacks, beforeToolCallbacks, afterToolCallbacks, and afterAgentCallbacks.")
***Figure 2:** Execution order of the six Python lifecycle callback hooks inside a CX Agent Studio agent turn.*

| Lifecycle Hook | When It Runs | Example Production Use Cases |
| :--- | :--- | :--- |
| **`beforeAgentCallbacks`** | Before the agent processes a turn | Checking prerequisite session state, initialising default variables, or short-circuiting a turn early. |
| **`afterAgentCallbacks`** | After the agent finishes a turn | Logging custom telemetry, updating turn-level session state, or post-processing final outputs. |
| **`beforeModelCallbacks`** | Right before every LLM inference call | Inspecting conversation history, dynamically shaping context, maintaining a compact state ledger, or short-circuiting unnecessary LLM calls. |
| **`afterModelCallbacks`** | Immediately after the LLM responds | Enforcing strict output formatting checks, stripping disallowed phrases, or overriding unsafe model responses before the user sees them. |
| **`beforeToolCallbacks`** | Right before a tool is invoked | Validating LLM-generated arguments, rewriting query parameters to match strict backend API schemas, and enforcing batch limits. |
| **`afterToolCallbacks`** | Immediately after a tool returns | Stripping bloated backend or search metadata, deduplicating results, pre-computing deterministic math, and normalising payloads before they enter context. |

***Table 1:** Summary of the six Python lifecycle callback hooks in CX Agent Studio and their example production use cases.*

In day-to-day builds, you'll find that `beforeToolCallbacks`, `afterToolCallbacks`, and `beforeModelCallbacks` do most of the real work, as shown in the examples below.

### Where callbacks beat prompt engineering

Enterprise search engines and backend APIs aren't designed for LLM context windows. They tend to return thousands of characters of internal UUIDs, audit timestamps, and duplicate summary blocks. Letting the model wade through masses of raw JSON slows inference down and gives it plenty of noise to get distracted by. A small Python `after_tool_callback` can strip out those unused fields in milliseconds before the response ever hits the model.

The same holds true on the way out to your backend tools. Even strong models will occasionally pass a slightly broken filter string, ask for an oversized page limit, or attempt a tool call before a prerequisite check has passed.

Using `before_tool_callback`, you can intercept those arguments before the external request fires. Returning a `dict` skips the API call completely and passes that dictionary straight back to the LLM (useful for auth guards or cached responses), whereas returning `None` lets the tool run normally with your modified `input`, such as gating an order lookup on authentication and clamping the page size:

```python
def before_tool_callback(
    tool: Tool, input: dict[str, Any], callback_context: CallbackContext
) -> Optional[dict[str, Any]]:
    # Gate order lookups on authentication and clamp page size
    if tool.name == "search_orders":
        if not callback_context.variables.get("is_authenticated"):
            return {"error": "unauthorised", "message": "User verification required."}
        input["limit"] = min(int(input.get("limit", 10)), 25)
    return None
```

***Example 3:** Embedded `before_tool_callback` gating `search_orders` behind authentication and clamping the requested page limit.*

Two small details in that snippet catch people out when coming from open-source ADK: CX Agent Studio's embedded tool callbacks use `input` and `callback_context` (rather than ADK's `args` and `tool_context`), and since the hook fires for every tool attached to the agent, you should filter on `tool.name` first.

One handy OpenAPI tip if you only need to pass session or context values (such as a `session_id` or a verified tenant identifier) into a REST call: you don't need a callback for that at all. Add CX Agent Studio's `x-ces-session-context` extension (for example, `$context.variables.verified_tenant_id`) directly to your [OpenAPI](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/tool/open-api) schema so the parameter stays hidden from the model and gets injected deterministically at runtime.

On the way back from an API, `after_tool_callback` lets you trim the raw payload and keep arithmetic out of the LLM in a single pass. Asking a model to work out tax splits, currency conversions, or multi-item totals in prose will eventually drift on rounding. Returning a dictionary from `after_tool_callback` replaces the raw `tool_response` completely, so you can drop noisy backend fields, skip records with a missing price rather than defaulting them to zero, and give both the model and your evaluation suite the exact same numbers:

```python
def after_tool_callback(
    tool: Tool,
    input: dict[str, Any],
    callback_context: CallbackContext,
    tool_response: dict,
) -> Optional[dict]:
    # Strip noisy API audit metadata and attach deterministic tax math
    if tool.name != "get_pricing":
        return None
    cleaned_items = []
    for item in tool_response.get("results", []):
        amount = item.get("amount_minor_units")
        if amount is None:
            continue
        gross = round(amount / 100, 2)
        net = round(gross / 1.20, 2)
        cleaned_items.append({
            "id": item.get("id"),
            "price_incl_tax": gross,
            "price_excl_tax": net,
            "tax_amount": round(gross - net, 2),
        })
    return {"items": cleaned_items}
```

***Example 4:** Embedded `after_tool_callback` stripping noisy API fields and pre-computing minor-unit tax splits before returning results to the model.*

Where `after_tool_callback` cleans up payloads after a tool finishes, Python wrapper tools solve the related problem of chatty or multi-step APIs. As the [CX Agent Studio best practices](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/best-practices) note, instructing an LLM to chain three sequential tools in one turn forces extra model calls and invites orchestration hallucinations. Wrapping that sequence inside a single Python tool (`tools.tool_1(...)`) hides irrelevant OpenAPI input fields and cuts four model calls in that turn down to two.

On the model side of the loop, `before_model_callback` and `after_model_callback` handle three patterns that come up regularly in live deployments: returning an instant static greeting (or a `partial = True` prefix message while slower work runs) at session start in `before_model_callback`, forcing a deterministic transfer or session end when a critical tool fails, and verifying or prepending mandatory compliance disclaimers in `after_model_callback` if the model happens to omit them.

### Two production gotchas worth bearing in mind

Once you start using callbacks across multiple tools, two platform behaviours need factoring in early:

1. **Parallel tool execution and shared state:** By default, CX Agent Studio runs multiple selected tools in parallel (`toolExecutionMode: "PARALLEL"`). If two parallel `after_tool_callback` calls both read, modify, and write the same shared dictionary in session state at the same time, one update can quietly overwrite the other. Keeping `after_tool_callback` focused strictly on compacting the individual tool response avoids that race, and since `before_model_callback` runs once sequentially after all parallel tool calls finish, doing shared session-state merges there eliminates concurrent overwrites.
2. **Keeping session variables lean:** Treat session variables like a lightweight cache of IDs, flags, and short summaries rather than a document store for raw API payloads. Dumping full backend responses into session state bloats your context on every turn and risks hitting platform state size limits during longer multi-turn conversations.

### When to move logic out to Cloud Run or Cloud Run Functions

You also need a clear line on how much Python belongs inside CX Agent Studio callbacks versus moving more complex code into Cloud Run or Cloud Run Functions.

Callbacks work best for lightweight, agent-specific plumbing: input validation, query rewriting, payload compaction, and deterministic formatting. Once you find yourself writing multi-API orchestration, complex domain business logic, or hundreds of lines of Python that really ought to live in a Git repo with proper unit tests and CI/CD, it is much cleaner to host that code in Cloud Run or Cloud Run Functions and expose it to the agent as an OpenAPI or MCP tool.

---

## A practical split: prompt vs. rule vs. callback

When reviewing CX Agent Studio designs, I find it helps to keep a clear split between the three layers:

* **Prompts:** Tone of voice, consultative questioning, summarising retrieved facts, and handling ambiguous human phrasing.
* **Handoff rules:** Hard routing prerequisites (such as blocking unauthenticated transfers) and deterministic parent/child state transitions.
* **Python callbacks:** Input validation, API query rewriting, payload compaction, deterministic calculations, and strict response overrides.

Keeping those responsibilities separate stops your prompts from turning into sprawling lists of contradictory rules and makes the whole solution much easier to test and maintain once it is live.

There is still a natural tension once you keep your agent count minimal across several distinct workflows: you want to avoid multi-agent handoff latency, yet you can't keep stuffing every scenario into static base instructions without bloating the context. Agent skills solve that problem by loading domain-specific instructions dynamically on demand rather than keeping everything in the core prompt, and even though CX Agent Studio doesn't expose skills natively in the UI yet, I'll walk through how to implement them in an upcoming post.

---

Thanks for reading! Please feel free to share, [subscribe](https://www.cloudbabble.co.uk/subscribe) for updates, or follow me on [LinkedIn](https://linkedin.com/in/jamiethompson85).
