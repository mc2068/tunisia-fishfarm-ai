# 0008. Investigations run as a LangGraph graph, provisionally

- **Status:** Proposed. To be confirmed or overturned by [Run the supervisor bake-off](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38).
- **Date:** 2026-12-06
- **Decided in:** [Choose the LLM provider and agent framework](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13)

## Context

An investigation has a **fixed shape**:

1. look up the specialists in the dispatch table;
2. run them in parallel;
3. check what came back, and re-dispatch once if needed;
4. compute the guardrail bounds;
5. the supervisor chooses a level and writes cited sentences;
6. check the citations;
7. record exactly one verdict.

This shape is fixed by [ADR 0001](0001-fixed-dispatch-and-guardrail-bounded-verdicts.md), [ADR 0002](0002-computed-calibrated-verdict-confidence.md) and [ADR 0003](0003-specialists-share-one-evidence-contract.md).

The research reaches the same shape:

- an orchestrator with an explicit plan and progress ledger that re-plans when a worker fails (Magentic-One);
- written procedures and structured hand-offs (MetaGPT);
- a verification step before the verdict (MAST).

See [papers-agentic.md §2](../research/papers-agentic.md).

The framework therefore has to let **code own the control flow**, with:

- parallel fan-out;
- persistence and resume;
- per-step retries;
- tracing;
- support for any model provider, which the cross-vendor fallback in [ADR 0007](0007-provider-fallback-and-fallback-verdict.md) requires.

The research ([llm-and-agent-framework.md §3](../research/llm-and-agent-framework.md)) splits frameworks into two kinds:

- **Orchestration frameworks**, where the code owns the flow: LangGraph, PydanticAI, a hand-written loop.
- **Agent harnesses**, where the model decides when to delegate: Claude Agent SDK, deepagents, CrewAI crews, LangChain `create_agent`. The OpenAI Agents SDK supports both styles.

[#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) already plans a framework comparison inside the bake-off. The same single-path slice is built in LangGraph and in PydanticAI, and both are compared with a hand-written loop on a checklist: parallel fan-out, trace quality, persistence and resume, lines of code, and how errors surface. Like [ADR 0006](0006-provisional-llm-provider-per-role.md), this ADR records a provisional pick, which that comparison confirms or replaces.

## Options considered

1. **LangGraph** (1.2.x, MIT).
   - For:
     - the investigation maps directly onto a graph, with typed shared state and reducers that merge parallel writes;
     - `Send` fans out to a dynamic set of specialists in one super-step;
     - a Postgres checkpointer gives resumable, replayable runs;
     - per-node retry policies;
     - OpenTelemetry export;
     - `interrupt()` if a human step is ever added;
     - model-agnostic, with no need for the rest of LangChain;
     - the largest community of the contenders (about 45.9K stars).
   - Against:
     - graph, reducer and super-step concepts add boilerplate to a small graph;
     - the LangChain family has overlapping layers (LangGraph, `create_agent`, deepagents) that need explaining;
     - the documentation steers toward LangSmith, a commercial product.
2. **PydanticAI** (2.x, MIT).
   - For:
     - typed, validated outputs map naturally onto Evidence and Verdict records;
     - dependency injection makes specialists easy to replace with fakes;
     - OpenTelemetry-native;
     - durable execution on Temporal, DBOS or Prefect;
     - model-agnostic.
   - Against:
     - a smaller community (about 21.5K stars);
     - fast-moving major versions;
     - its graph layer has fewer worked examples for this shape.
   - **Close to LangGraph on everything that matters here.**
3. **OpenAI Agents SDK.**
   - For: small primitives; code-driven fan-out with `asyncio.gather`; serialisable run state for human-in-the-loop.
   - Against:
     - it is OpenAI-first, so the Anthropic fallback would go through Chat Completions or LiteLLM adapters, which reject Responses-only features and have uneven structured-output support. That weakens exactly the path that must work during an outage;
     - tracing is exported to OpenAI by default, and is unavailable under zero data retention;
     - pre-1.0.
4. **Agent harnesses** (Claude Agent SDK, deepagents, CrewAI crews, `create_agent`). In these the model decides when and how many sub-agents to start. That contradicts the fixed dispatch table, and with it the trace grading in #29. The Claude Agent SDK is also Claude-only, and runs a bundled CLI binary as a subprocess, which is heavy for a backend service.
5. **Hand-written `asyncio` loop.**
   - For: a few dozen lines for the core shape; every line explainable; no framework lock-in. This is Anthropic's own advice to start without a framework.
   - Against: persistence, resume, retry policies, tracing and the provider adapter would all have to be written and tested here.
   - It remains the **baseline** in #38: LangGraph must show what it adds over it.

## Decision

**Provisionally LangGraph.** LangGraph and PydanticAI tie on the requirements: both let code own the flow, both are model-agnostic, and both export OpenTelemetry. LangGraph wins the tie on the project's standing preference for FDE-curriculum tools when a comparison is close, and on its native fan-out with reducers and its Postgres checkpointer.

**Investigation graph**

```
dispatch ──Send──▶ specialist × N ──▶ verify ──(once, if a specialist failed
   ▲                  (parallel)        │        or returned no data)──▶ re-dispatch
   │                                    ▼
anomaly                           weigh: guardrail bounds (code)
                                        → supervisor picks a level and cites (LLM)
                                        → citation check (code)
                                        ▼
                                  record: verdict + confidence (ADR 0002)
```

- **The graph state is the progress ledger:** the anomaly, the dispatched specialists, the Evidence received (merged by a reducer), the re-dispatch count, the guardrail bounds and the draft verdict.
- **Code specialists are plain nodes. LLM specialists are small subgraphs** running a bounded tool loop ([ADR 0003](0003-specialists-share-one-evidence-contract.md)).
- **Models are called through the project's model-client interface,** never through vendor classes inside nodes. Whether that interface wraps LangChain chat models or the vendor SDKs directly is a build-time choice.

**State**

- **The Postgres checkpointer holds in-flight runs only,** for resume after a crash and for replaying a run step by step. The thread id is the investigation id.
- **The system of record is the project's own tables:** investigation, evidence and verdict. The liaison, the dashboard and the digital twin read those tables, never the checkpoints.

**Budgets** (tuning values, fixed in configuration and covered by scenarios)

| Level | Budget | When exhausted |
|---|---|---|
| Tool call | 2 retries with backoff, transient errors only | Error returned to the specialist |
| LLM specialist | At most 4 tool calls and about 60 s | Evidence with status *failed* |
| Supervisor | One re-dispatch (ADR 0001) | Weigh what is there |
| Investigation | About 5 min deadline | Verdict on the evidence that arrived; missing evidence lowers confidence, never the level |
| Provider | After retries, the fallback pair; then a **fallback verdict** | [ADR 0007](0007-provider-fallback-and-fallback-verdict.md) |

**Tracing.** Spans are exported over OpenTelemetry. The backend is chosen in [#14](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14), within the privacy boundary of [ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md).

**How #38 settles it.** If the checklist shows LangGraph no worse than PydanticAI and clearly better than the hand-written loop on persistence and resume, trace quality and error surfacing, this ADR becomes *Accepted*. Otherwise a new ADR supersedes it.

## Consequences

- The dispatch table, the re-dispatch rule and the verify and citation steps become graph structure. A trace shows which node ran, which lets #29 grade the trace separately from the verdict.
- A crashed worker resumes an investigation from its last checkpoint instead of re-running specialists, which matters inside a 5-minute budget.
- Keeping the domain tables separate from the checkpoints means a later switch to PydanticAI or a plain loop rewrites the orchestration, not the data model or its readers.
- The model-client interface is the price of vendor independence: one more seam to build and test, with an OpenAI and an Anthropic implementation from the start.
- Contributors need to learn LangGraph's state, reducer and `Send` concepts.

## In brief

The investigation is a fixed workflow, not an open-ended agent, so the choice was between frameworks where code owns the flow. LangGraph and PydanticAI were equally good fits. LangGraph won on its native parallel fan-out, Postgres checkpoints and curriculum preference. Model-driven harnesses were rejected because they would make dispatch non-deterministic, and the OpenAI Agents SDK because it would weaken the cross-vendor fallback. The hand-written loop stays as the baseline the framework has to beat in the bake-off.
