# 0003. Specialists share one evidence contract; only some are LLM agents

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose the LLM provider and agent framework](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13)

## Context

[ADR 0001](0001-fixed-dispatch-and-guardrail-bounded-verdicts.md) fixes *which* specialists an investigation dispatches. There are six: *cage sensors*, *ocean forecast*, *satellite*, *weather and sea state*, *farm history* and *disease risk*. ADR 0001 does not say what a specialist is inside. Before a provider can be chosen for "the specialists", it has to be decided which of them need a language model at all.

The six differ in kind:

- **Disease risk** maps the water temperature onto a sourced table of pathogen temperature windows. That is a lookup.
- **Cage sensors** looks at the cage's recent curve, compares it with the neighbouring cages, and checks the probe for gaps, flatlines, impossible values and jumps. These are numeric checks with written rules.
- **Ocean forecast**, **satellite** and **weather and sea state** must interpret gridded products against an anomaly. They have to decide, for example, whether a chlorophyll patch 6 km away and two days old matters, what a cloud-masked ocean-colour pass means, or whether an official notice applies to this bay. The right query also depends on the anomaly: the depth level, the time window, and whether to check the forecast or the analysis.
- **Farm history** reads past verdicts, their evidence and short written lessons, which is text.

The research points the same way:

- Toolformer's lesson is to offload arithmetic and lookups to deterministic tools ([papers-agentic.md §1.2](../research/papers-agentic.md)).
- ReAct-style loops over narrow typed tools suit the open-ended lines of enquiry (§1.1).
- UnivEARTH shows that agents writing free-form geospatial code fail often (§4.2), so LLM specialists get pre-built retrieval tools, never a code interpreter.

## Options considered

1. **Every specialist is a small-model tool-calling agent.** The interface is uniform and the whole design is "agentic". But a model is paid to do table lookups and threshold checks, and it adds run-to-run variance where none is needed. A wrong disease-window lookup would be a model error rather than a testable code bug.
2. **Every specialist is plain code; only the supervisor and the liaison use a model.** This is the cheapest and most deterministic option. But interpreting forecasts, satellite passes, notices and farm history would become a growing pile of hand-written rules, brittle on cases nobody foresaw. "Multi-agent" would then describe little more than one LLM call.
3. **One contract, two kinds of implementation.** Every specialist takes the same input (the anomaly, its question from the dispatch table, the time window) and returns the same **Evidence** records defined in [#12](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12). Where the job is a lookup or a numeric check, the specialist is code. Where the job is interpretation, it is a small-model agent.

## Decision

Option 3.

| Specialist | Implementation |
|---|---|
| Cage sensors (recent curve, neighbouring cages, probe health) | Code |
| Disease risk | Code |
| Ocean forecast | Small-model agent |
| Satellite | Small-model agent |
| Weather and sea state | Small-model agent |
| Farm history | Small-model agent |

Rules for the LLM specialists:

- A bounded tool-calling loop: at most 4 tool calls and about 60 seconds (the budgets are in [ADR 0008](0008-langgraph-investigation-orchestration.md)).
- The final answer is structured output in the Evidence schema, with strict schema validation.
- **Numbers come only from tool results.** Code checks every value in an Evidence record against the tool outputs recorded in the trace, and rejects the record if any value does not match.
- Tools are pre-built and read-only. The agent never writes code.

Code specialists fill in the same fields: the one-sentence finding comes from a template, and the stance from rules.

## Consequences

- The supervisor cannot tell a code specialist from an LLM specialist. Either can be rewritten as the other later without touching the supervisor, the guardrails or the evaluation.
- The two code specialists are unit-tested like any other code. #29's specialist tool-call check applies only to the four LLM specialists.
- The cage-sensors specialist is the one whose output can block a *warn* (guardrail 6, likely sensor fault). Keeping it in code means that check is deterministic.
- When an LLM specialist fails or runs out of budget, it returns Evidence with status *failed* or *no data*. That lowers confidence ([ADR 0002](0002-computed-calibrated-verdict-confidence.md)), never the verdict level.
- The specialist model is a small tier. Its provider is set in [ADR 0006](0006-provisional-llm-provider-per-role.md).

## In brief

The model is used where interpretation adds value, and code is used where the answer is a lookup. Two of the six specialists are deterministic because their questions have exact answers. The other four read forecasts, satellite passes, notices and history, where hand-written rules would be brittle. All six return the same Evidence contract, so the choice per specialist can be reversed.
