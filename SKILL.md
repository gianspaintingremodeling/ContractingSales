---
name: context-token-efficiency
description: Diagnose and improve context-window and token efficiency for AI agents. Use when reviewing an agent architecture, prompt stack, tool usage, memory design, conversation history, MCP/tool schemas, or implementation plan for token cost, context bloat, latency, or long-running agent reliability; when turning a plain-English agent description into a context-management design; or when designing context editing, durable memory, conversation compaction, token instrumentation, or selective tool loading. Produce a practical, prioritized plan and implementation-ready pseudocode where useful. Connector-free by default.
---

# Context and Token Efficiency

Design agents around one principle: **context is working memory, not permanent storage**.

Separate information into four layers:

1. **Instructions** — stable, cacheable rules and constraints.
2. **Durable memory** — selectively retrieved facts that must survive beyond a turn or session.
3. **Session state** — compacted conversation summary plus recent verbatim turns.
4. **Ephemeral tool context** — recent tool results needed for current reasoning; aggressively disposable.

Use this lifecycle rule:

**Keep instructions. Persist important facts. Summarize old conversation. Clear stale tool payloads.**

## Core workflow

### 1. Establish the agent shape

Accept either:
- an agent description in plain English;
- prompts/system instructions;
- architecture notes;
- tool definitions or MCP setup;
- code/config snippets;
- token/cost observations.

Do not require a specific framework. Work connector-free and make reasonable assumptions explicit.

Identify:
- model-call boundaries;
- what enters context on each call;
- tool payload size and frequency;
- conversation growth pattern;
- memory sources and retrieval behavior;
- caching opportunities;
- current token/cost instrumentation;
- failure modes caused by context growth.

If details are missing, infer conservatively and label assumptions rather than blocking on clarification.

### 2. Diagnose context waste

Inspect every context component and classify it as:

| Component | Default treatment |
|---|---|
| Stable system/developer instructions | Keep stable and cacheable |
| Current user request | Keep |
| Recent assistant reasoning/conclusions | Keep when needed for continuity |
| Recent tool results | Keep temporarily |
| Old raw API/search/database/MCP payloads | Clear or replace |
| Older conversation | Compact into a summary |
| Durable facts/decisions/constraints | Persist as structured memory |
| Large tool catalogs/schema descriptions | Scope dynamically |
| Repeated boilerplate | Deduplicate or move to stable prefix |

Look specifically for **raw tool output that has already been interpreted**. This is often the highest-leverage pruning target.

### 3. Add token instrumentation first

Before optimizing, recommend measuring at minimum:

- input tokens;
- output tokens;
- conversation/session ID;
- turn number;
- tool-result tokens;
- history/context tokens;
- memory tokens;
- latency;
- estimated model cost;
- cache hit/miss information when available.

Track **input tokens per turn**. The target is a bounded or flattening curve rather than indefinite growth.

Use measurements to rank optimizations. Do not claim savings without data.

### 4. Implement batched context editing

Default policy:

- keep the most recent few tool-result turns verbatim (start around 3 turns and tune from measurements);
- replace older raw tool payloads with a compact placeholder after the useful information has been extracted;
- preserve the assistant's interpretation, decision, or action derived from the tool result;
- prune in batches or at token thresholds rather than on every turn.

Prefer this transformation:

```text
[large raw tool result]
        -> [assistant interpretation]
        -> [tool result cleared]
```

Do **not** remove information that is still required to reproduce a decision, satisfy an explicit user constraint, or execute a pending action. Persist it first when it needs to survive.

### 5. Design selective durable memory

Persist only facts with future value, such as:

- user preferences;
- stable project facts;
- decisions and commitments;
- important IDs or references;
- constraints and requirements;
- state that must survive compaction or a new session.

Prefer a compact record such as:

```text
entity
fact
source
timestamp
confidence
expires_at
```

Treat memory as a curated knowledge layer, not a transcript dump.

Retrieve memory selectively for the current task. Do not inject the entire memory store into every model call. Start with a small relevant set and tune using relevance and token measurements.

### 6. Compact conversation history

When session history crosses a meaningful token threshold:

- summarize older human/assistant exchanges;
- keep recent turns verbatim;
- preserve goals, decisions, constraints, unresolved questions, commitments, and important references;
- remove redundant dialogue and low-value chatter.

A useful session layout is:

```text
Stable instructions
Relevant durable memory
Compacted older conversation
Recent conversation
Recent tool context
Current user request
```

Do not repeatedly summarize tiny increments. Compact in meaningful batches.

### 7. Keep the cacheable prefix stable

Preserve long-lived instructions and other stable prefixes where the platform supports prompt caching.

Avoid frequent edits to earlier context solely to save a small number of tokens. Batch pruning so cache invalidation does not erase the benefit.

When evaluating an optimization, compare:

**tokens saved + latency saved + cache benefit**

against

**extra summarization/retrieval cost + cache misses + implementation complexity**.

### 8. Scope tools dynamically

Treat tool descriptions and schemas as context too.

If an agent has many tools:
- expose only the tools relevant to the current task when possible;
- group tools by domain or task;
- avoid injecting large catalogs on every call;
- keep descriptions concise and non-redundant;
- measure tool-schema tokens separately.

For MCP-heavy systems, make tool discovery/routing a first-class context-management problem rather than assuming schemas are free.

## Default implementation priority

When asked what to implement first, use this order unless measurements justify another order:

1. **Instrument tokens and cache behavior.**
2. **Batch-clear stale tool results.**
3. **Add structured durable memory with selective retrieval.**
4. **Compact older conversation at a threshold.**
5. **Scope tools dynamically.**
6. **Tune thresholds from production measurements.**

## Output format

For an architecture review, produce:

### Executive diagnosis
State the main source(s) of context waste and the highest-leverage fix.

### Context map
Show what belongs in instructions, memory, session state, and ephemeral tool context.

### Prioritized actions
For each action include:
- what to change;
- why it matters;
- where it should happen in the request lifecycle;
- expected tradeoffs;
- how to measure success.

### Implementation sketch
Provide framework-neutral pseudocode or concise code patterns when useful. Prefer lifecycle-oriented pseudocode over vendor-specific APIs unless the user supplies a framework.

### Measurement plan
Define a small set of metrics and a before/after comparison. At minimum include input tokens per turn and total cost per task/session when available.

### Guardrails
Call out anything that must not be deleted, summarized, or moved to memory because doing so could change behavior or lose required state.

For a plain-English design request, convert the description into the same structure and state key assumptions.

## Pseudocode pattern

Use a pattern like this when implementation guidance is needed:

```text
on_model_call(state, user_input):
    relevant_memory = retrieve_relevant_memory(user_input, state)
    session = load_session_summary(state)
    recent = keep_recent_turns(state, limit=N)
    recent_tools = keep_recent_tool_results(state, limit=M)

    context = assemble(
        stable_instructions,
        relevant_memory,
        session.summary,
        recent,
        recent_tools,
        user_input,
    )

    response = model(context)

    facts = extract_durable_facts(response, state)
    persist_memory(facts)

    append(response, state)

    if token_threshold_exceeded(state):
        compact_old_conversation(state)
        clear_stale_tool_results(state)

    return response
```

Choose thresholds empirically. Start with a few recent tool turns retained and batch pruning at a token threshold; do not treat those numbers as universal constants.

## Quality and safety rules

- Never optimize for token count alone; protect answer quality, state fidelity, and reliability.
- Never silently delete information that can change the correct answer or pending action.
- Distinguish **derived knowledge** from **raw evidence**. Preserve provenance when important.
- Avoid storing secrets, credentials, or sensitive data in durable memory unless the user's architecture explicitly requires it and the storage controls are appropriate.
- Prefer reversible context edits and auditable memory writes.
- Make assumptions visible when the provided architecture is incomplete.
- Do not invent benchmark results or guaranteed token savings.
- Recommend measurement before claiming an optimization worked.
