# 0020. LangSmith traces the agent, with message text masked

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

Every investigation and liaison turn must be traceable step by step:

- which node ran, which specialist was dispatched, which tool was called with what arguments;
- what each model returned, how long it took and what it cost.

[#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) grades the trace separately from the verdict, and needs datasets and experiments for the scenario suite. [ADR 0008](0008-langgraph-investigation-orchestration.md) exports spans over OpenTelemetry and left the backend to this ticket. The backend must stay inside the privacy boundary of [ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md): it receives prompts only in pseudonymised form, or runs where the law allows the raw form.

What a trace would contain after ADR 0005:

- readings, evidence and verdicts, which are not personal;
- opaque ids instead of names and numbers;
- **the text of the farm manager's messages,** which is still personal data under Loi 2004-63.

The options were compared in [serving-storage-hosting.md §4](../research/serving-storage-hosting.md). Free-plan facts are in [free-tiers-hosting-and-models.md §3](../research/free-tiers-hosting-and-models.md). The project prefers FDE-curriculum tools when a comparison is close.

## Options considered

1. **LangSmith Cloud, EU region.**
   - For:
     - native to LangGraph;
     - accepts OpenTelemetry;
     - the most complete path from datasets to experiments to online evaluators and alerts;
     - EU instances on every plan;
     - a free Developer plan with 1 seat, 5k base traces a month and 14-day retention;
     - in the FDE curriculum.
   - Against:
     - SaaS outside Tunisia, so raw message text in traces would be a second transfer abroad;
     - short free retention;
     - self-hosting is Enterprise-only.
2. **Arize Phoenix, self-hosted.**
   - For: free and complete, runs on our own Postgres, and nothing leaves the VM.
   - Against: Elastic License 2.0 (source-available); a less polished experiment workflow; not in the curriculum.
   - **A close second.**
3. **Langfuse.** MIT and full-featured, but self-hosting needs ClickHouse, Redis and S3, with 16 GiB recommended, which is more than the whole backend. Its cloud raises the same transfer question as LangSmith without the curriculum benefit.
4. **Plain OpenTelemetry to a generic backend.** Vendor-neutral, but no datasets, experiments or LLM judges. The GenAI semantic conventions are still at *Development* status.

## Decision

**LangSmith Cloud in the EU region, behind a trace boundary stricter than the model boundary.**

- **Instrumentation.** LangGraph's native LangSmith tracing, plus OpenTelemetry spans for the API, worker and MCP calls. Instrumenting with OTel keeps a later move to Phoenix or Langfuse possible.
- **What reaches LangSmith:**
  - prompts and outputs exactly as the model saw them, already pseudonymised (ADR 0005);
  - **the liaison's inbound message text is masked.** The LangSmith client's masking hooks replace it with the classified intent, the script (Arabic, Tunizi, French or mixed), the length and a hash before anything is sent;
  - no phone numbers and no directory contents ([ADR 0013](0013-personal-data-in-a-separate-contact-directory.md)).
- **What gets traced:** investigations, liaison turns and scenario runs. The once-a-minute ingestion jobs are measured as metrics, not traced, to stay inside the free trace quota.
- **One trace per investigation.** The root carries the run, the investigation id, the profile (prototype or target, [ADR 0019](0019-free-model-profile-for-the-prototype.md)) and the model versions as metadata. Evidence links point to the specialist's trace, as [#12](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12) requires.
- **Separate projects** for live operation, scenario runs and evaluation experiments.
- **The system of record stays in Postgres.** Traces are for debugging and evaluation. The 14-day free retention loses nothing the domain tables do not already hold.
- **Profiles.** The prototype uses the free Developer plan. The target uses a paid plan for retention and seats.

## Consequences

- With message text masked, traces hold no personal data, so sending them abroad needs no transfer authorisation. That is the answer to "why is SaaS tracing acceptable under Loi 2004-63?".
- Debugging a misread Darja reply cannot rely on the trace. It is reproduced from the owner-labelled intent set ([#37](https://github.com/mc2068/tunisia-fishfarm-ai/issues/37)) or from the directory, by someone allowed to read it.
- Trace volume must stay under 5k a month on the free plan. At a few investigations a day plus scenario suites, it does. Going over returns HTTP 429, so tracing must never block or fail an investigation.
- The masking hook is privacy-critical code and is tested: a fixture message must never appear in an exported trace payload.

## In brief

LangSmith was chosen for its evaluation workflow, its native LangGraph support and the curriculum preference, with Phoenix self-hosted as a close second. Prompts already arrive pseudonymised, and the farm manager's message text is masked before tracing. So the traces that leave the VM contain no personal data, and SaaS tracing doesn't add a legal transfer abroad.
