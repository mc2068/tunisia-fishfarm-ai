# 0001. Fixed dispatch and guardrail-bounded verdicts

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Which signals and specialists does the MVP watch?](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12)

## Context

An investigation turns an anomaly into a verdict that can wake a farm manager at 03:00. Each verdict must be defensible from its evidence, and the system must be testable against scripted scenarios. Two choices shape every investigation: which specialists the supervisor dispatches, and how their evidence becomes a *benign*, *monitor* or *warn* verdict.

The research points the same way:

- Naively chained agents compound errors; written procedures and structured hand-offs do better (MetaGPT). An orchestrator with an explicit plan and progress ledger can re-plan when a specialist fails (Magentic-One).
- Task-verification failures are a leading cause of multi-agent breakdown (MAST).
- Some limits are domain facts, not judgement calls. Public oxygen data is daily model output on a ~4 km grid, so it cannot justify a *warn*. Satellite chlorophyll is weak evidence of a toxic bloom (González Vilas et al. 2024). The system must never diagnose disease.
- A missed incident costs more than a false alarm.

## Options considered

**Dispatch**

1. **Fixed dispatch table.** Each anomaly rule maps to a written list of specialists, and *cage sensors* and *farm history* always run. The supervisor may re-dispatch once when a specialist fails or returns no data. Predictable and easy to test, but a new kind of anomaly needs a table entry.
2. **Supervisor plans freely.** The LLM picks any subset of specialists for each anomaly. Flexible, but runs vary from one to the next and are hard to test, and a skipped specialist goes unnoticed.
3. **Always all six.** Complete and simple, but it costs more and gives the supervisor irrelevant evidence to discard.

**Weighing**

1. **Guardrails bound, the LLM decides.** Deterministic guardrails set the lowest and highest verdict level the evidence allows. The supervisor picks within those bounds and cites the evidence for every sentence. Domain limits are enforced in code, and judgement is used only where it adds value.
2. **The LLM judges freely.** The fullest use of the model, but its verdicts cannot be defended or regression-tested, and a prompt change can silently turn a *warn* into a *monitor*.
3. **Fully deterministic scoring.** A scoring function over stances and authority computes the level, and the LLM only writes the explanation. The most testable option, but brittle on combinations the rules did not foresee, and it leaves the agent with nothing to decide.

## Decision

Investigations use a **fixed dispatch table** with one re-dispatch on failure, and **guardrail-bounded verdicts**. The guardrails are:

- On-site cage readings outrank regional public data for the water at the cage now.
- An oxygen *warn* needs an on-site reading. A public oxygen forecast alone allows at most *monitor*.
- Satellite chlorophyll alone allows at most *monitor*. An official harmful-algal-bloom notice may justify *warn*.
- Storms and heatwaves may reach *warn* on forecasts or official notices alone.
- Disease risk alone allows at most *monitor*. It is referred to the veterinary chain, never diagnosed.
- No *warn* may rest on a reading judged a likely sensor fault unless neighbouring cages or forecasts corroborate it.
- Missing evidence lowers confidence, never the level.
- A real conflict within the bounds resolves upward.

## Consequences

- Every verdict can be checked mechanically against its guardrails, and every scripted scenario has a predictable set of dispatched specialists. This lets the evaluation grade the trace separately from the verdict.
- Adding an anomaly rule or a specialist means editing the dispatch table and, where needed, the guardrails. Both changes are explicit and reviewable.
- The guardrails encode domain thresholds that are not yet validated by a farm. They must cite their sources and are expected to change.
- How verdict confidence is computed is decided separately, in the evaluation ticket.
