# 0021. Deterministic checks run in CI; the scored scenario suite runs on demand

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

[#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) defines what is evaluated: about 36 **Scenarios** (two-thirds development, one-third held out), each run 3 times for regression and 5 times at milestones, with strict pass gates. It also requires deterministic unit tests for the guardrails and the fallback-verdict path ([ADR 0007](0007-provider-fallback-and-fallback-verdict.md)). It does not say where these run.

Two kinds of checks differ in cost:

- **Deterministic checks** call no model:
  - guardrail bounds and the fallback verdict;
  - confidence computation ([ADR 0002](0002-computed-calibrated-verdict-confidence.md)) and the code part of the citation check;
  - pseudonymisation and trace masking ([ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md), [ADR 0020](0020-langsmith-tracing-with-masked-message-text.md));
  - run isolation ([ADR 0017](0017-scenario-runs-are-isolated-from-live.md)) and tool schemas.

  They are free and fast.
- **The scored scenario suite** calls the supervisor, the specialists and a judge from another family. A regression pass is about 108 investigations, and a milestone pass about 180. That is real model spend, or a large share of a free quota.

GitHub Actions is free for public repositories ([free-tiers-hosting-and-models.md §3](../research/free-tiers-hosting-and-models.md)).

## Options considered

1. **Split by cost.** Deterministic checks run in GitHub Actions on every pull request and block a merge. The scored suite runs on demand, from a local command or a manually triggered workflow, and is recorded as a LangSmith experiment.
2. **Everything in CI on every pull request.** Catches regressions earliest, but every push spends model money, needs provider keys as CI secrets, and runs about a hundred investigations for a typo fix.
3. **Everything local.** Free, but nothing guards a pull request, and results depend on one machine.

## Decision

**Option 1.**

- **On every pull request (GitHub Actions):** lint, types, unit tests and the deterministic checks above, plus a smoke run of one quiet-day scenario against fixture tools with a scripted fake model. This proves the graph wiring without calling a provider.
- **On demand:** the scored suite runs from a single command, and the same command backs a manually triggered workflow.
  - **Development set:** before merging changes to prompts, the graph, specialists or models.
  - **Held-out set:** only at milestones, such as the bake-off ([#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38)) and a release.
- **Results are LangSmith experiments** over a versioned dataset of scenarios and expected outcomes ([ADR 0020](0020-langsmith-tracing-with-masked-message-text.md)). Each experiment records the code commit, the model profile and the scenario-bundle checksums. A milestone summary (gates, pass^k, calibration) is committed to the repository so it outlives the trace retention.
- **Which providers:** milestone runs use the target providers, as #29 and ADR 0006 require. Development runs may use the free profile ([ADR 0019](0019-free-model-profile-for-the-prototype.md)) as a cheap smoke signal, labelled as such, and never count toward a gate.
- **Recorded runs for playback** ([ADR 0017](0017-scenario-runs-are-isolated-from-live.md)) are taken from passing milestone runs.

## Consequences

- Every pull request is guarded for free, and the safety-critical code paths are tested without any provider.
- A prompt or model change can be merged without a scored run, unless the contributor follows the rule. The rule is in the contributing guide, and the PR template asks for the experiment link.
- Provider keys never live in CI, unless a manual workflow is used. In that case they are environment-protected secrets that only the owner can trigger.
- The scenario dataset in LangSmith must be kept in sync with the catalogue in the repository ([#36](https://github.com/mc2068/tunisia-fishfarm-ai/issues/36)). The repository is the source and the dataset is uploaded from it.

## In brief

Checks are split by what they cost. Everything that needs no model runs free on every pull request and blocks the merge: guardrails, fallback verdict, pseudonymisation, run isolation. The model-scored scenario suite runs when prompts or models change and at milestones, and is recorded as a LangSmith experiment with a committed summary. Pull requests stay guarded without spending money on every push.

## Related

- [ADR 0023](0023-llm-judges-are-aligned-and-versioned-before-they-gate.md): how the judged scores in these experiments are aligned, corrected and versioned. The process rules are in [`docs/evaluation/README.md`](../evaluation/README.md).
