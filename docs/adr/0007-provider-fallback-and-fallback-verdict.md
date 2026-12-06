# 0007. Provider fallback ends in a fallback verdict

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose the LLM provider and agent framework](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13)

## Context

An oxygen crash happens before dawn. If the model provider is down, rate-limited or timing out at 03:00, the investigation still has to end in exactly one **Verdict** (see [`CONTEXT.md`](../../CONTEXT.md)). And a *warn* still has to reach the farm manager within the lead time set in [#11](https://github.com/mc2068/tunisia-fishfarm-ai/issues/11): at least 2 hours ahead for hypoxia.

The project has accepted from the start that a missed incident costs more than a false alarm ([ADR 0001](0001-fixed-dispatch-and-guardrail-bounded-verdicts.md)).

Two parts of the design work without any model:

- the guardrails, which already compute the lowest and highest verdict level the evidence allows;
- the two code specialists ([ADR 0003](0003-specialists-share-one-evidence-contract.md)).

## Options considered

1. **Retry, then give up.** The investigation fails and is retried later, and nothing is sent until a model answers. This is the simplest option, but a provider outage becomes a silent missed alert.
2. **Second vendor only.** Fail over to another provider. This covers single-vendor outages, but if both providers fail, or a network fault cuts off both, the result is still a missed alert.
3. **Guardrails only.** Skip the second vendor and record a verdict from the guardrails whenever the primary fails. There is nothing extra to integrate, but every outage, however short, produces a cruder verdict.
4. **Second vendor, then guardrails.** Fail over to a second vendor, and if that fails too, record a guardrails-only verdict.

## Decision

Option 4. A model call goes through three steps:

1. **Bounded retries** on the primary, for transient errors (5xx, 429, timeout, connection), with backoff. The budgets are in [ADR 0008](0008-langgraph-investigation-orchestration.md).
2. **Fallback pair.** A call that still fails is re-issued on the fallback pair at the matching tier: the mid model replaces the mid model, and the small model replaces the small one.
   - Provisionally the fallback is Claude Sonnet 5.5 and Haiku 5.5 ([ADR 0006](0006-provisional-llm-provider-per-role.md)).
   - Once [#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38) has run, it is the best-ranked pair from another vendor that passed every gate.
   - The fallback goes through the same model-client interface and pseudonymisation boundary ([ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md)).
3. **Fallback verdict.** If the supervisor step still cannot get an answer, a **Fallback verdict** is recorded:
   - its level is the **highest level the guardrails allow** for the evidence that arrived;
   - its confidence is always *low*;
   - it is marked in the alert as an automated check, made without the usual analysis;
   - its text comes from a template that cites the evidence behind the level.

   A fallback *warn* is sent and escalated like any other.

LLM specialists that still fail after step 2 return Evidence with status *failed*. The code specialists are not affected, so the guardrails always have at least the on-site cage evidence to work from.

## Consequences

- No provider outage can silently suppress a *warn*. This is the safety property that justifies the cost of keeping a second vendor integrated.
- During a double outage, false *warn*s become more likely, because "highest allowed" resolves every uncertainty upward. That follows the project's cost asymmetry, and the low confidence and automated marking tell the farm manager how much weight to give it.
- The fallback pair has to be exercised, not just configured. Evaluation runs a subset of scenarios on the fallback pair. Those runs are judged by a model from another family than the fallback pair ([#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29)). The fallback-verdict path gets deterministic unit tests alongside the guardrail tests.
- Two provider contracts and two ZDR requests have to be maintained.
- How often fallback verdicts happen is an operational metric to watch. If they are frequent, the providers or the budgets need revisiting.

## In brief

A night-time oxygen alarm cannot depend on one vendor's uptime. The system fails over to a second vendor that passed the same evaluation gates. If both are down, it records a deterministic verdict from the guardrails, at the highest level the evidence allows, clearly labelled as automated. It accepts more false alarms during a rare double outage rather than a missed one.
