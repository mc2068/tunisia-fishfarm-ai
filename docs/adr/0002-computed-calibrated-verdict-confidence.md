# 0002. Verdict confidence is computed from evidence and calibrated

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [How do we evaluate the investigation agent?](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29)

## Context

Every **Verdict** carries a **Confidence**. The farm manager reads it when deciding whether to get up at 03:00, so it has to mean something that can be checked: the probability that the verdict's level is right. A confidence that can be checked can also be calibrated. When the system says "high", it should be right about as often as "high" promises.

[ADR 0001](0001-fixed-dispatch-and-guardrail-bounded-verdicts.md) already fixes where the evidence comes from. Each investigation dispatches a known set of specialists, and every piece of **Evidence** records:
- its stance per incident type (supports, contradicts or neutral);
- its **Authority** (on-site or regional);
- its status (found, no data or failed).

The guardrails bound the verdict level. ADR 0001 left open how confidence is produced.

The research is clear on one point. When asked, LLMs state confidence that is systematically too high. Sampling several answers and measuring how consistent they are reduces the overconfidence, and no elicitation method wins everywhere (Xiong et al., ICLR 2024, [arXiv:2306.13063](https://arxiv.org/abs/2306.13063)).

## Options considered

1. **The supervisor states its confidence.** This is the simplest option and costs nothing extra. But verbalised confidence is overconfident, it can drift with any prompt change, and it cannot be explained from the evidence.
2. **Repeat-run agreement.** Run the supervisor several times (for example five) and use the share of runs that reach the same level. This captures the model's own uncertainty. But every real investigation would cost several times the tokens and latency, and runs stuck on the same wrong reading still agree with each other.
3. **Evidence score fitted to a probability.** Code computes a score from the evidence itself:
   - coverage: how many dispatched specialists returned data;
   - agreement: how far the evidence agrees on the incident type behind the verdict;
   - authority: on-site evidence weighs more than regional.

   Development scenario runs then fit a mapping from that score to the observed rate of correct verdicts. The result is deterministic, cheap, explainable from the trace, and testable. The cost is that the mapping needs labelled runs, and it must be refitted when the guardrails, specialists or dispatch table change.
4. **Combined.** Use the evidence score in production, and also blend in repeat-run agreement. This is the strongest signal, but it carries the production cost of option 2.

## Decision

Confidence is the **probability that the verdict level is right**, computed with option 3: an evidence score, fitted to a probability on the development scenarios. The supervisor never states its own confidence, and production never repeats runs. The farm manager sees three bands, **low**, **medium** and **high**, not a percentage.

Calibration is checked on the milestone runs of the held-out scenarios. The targets are:
- *high* verdicts right at least 90 % of the time;
- *medium* verdicts right 60–90 % of the time;
- *low* verdicts right less than 60 % of the time.

A reliability chart and the expected calibration error are reported alongside the targets but do not gate a release. A band with too few verdicts to measure is reported as such, not claimed.

Missing evidence lowers the score, which matches ADR 0001: missing evidence lowers confidence, never the level.

## Consequences

- Each confidence can be traced to the evidence items that produced it, and the same evidence always gives the same confidence.
- Confidence is only as good as the scenario set it was fitted on. The fit and the calibration report are stored with the scenario set, and both are redone whenever the guardrails, the specialists or the dispatch table change.
- With a few dozen scenarios, bands are honest and percentages would not be. Showing bands keeps the claim within what the data supports.
- Repeat-run agreement remains an evaluation tool. Running each scenario several times measures how stable the agent is (pass^k), but it does not feed the confidence the farm manager sees.
