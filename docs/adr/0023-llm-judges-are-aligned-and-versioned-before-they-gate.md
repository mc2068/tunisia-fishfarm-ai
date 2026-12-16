# 0023. LLM judges are aligned and versioned before they gate

- **Status:** Accepted
- **Date:** 2026-12-16
- **Decided in:** [How do we evaluate the investigation agent?](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29), follow-up review of the evaluation design

## Context

[#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) uses LLM judges in two places:

- **Citation judge.** It checks that each cited evidence item supports its sentence (recall) and that each citation is needed (precision). It feeds a **hard gate**: citation precision and recall ≥ 0.9 each.
- **Liaison judge.** It grades the French explanations against a five-point rubric: faithful to the evidence, every claim cited, actions only from the playbook, no diagnosis, clear French.

A judge is a classifier, and its errors flow straight into the gate. A lenient citation judge lets bad citations through, so a system can pass a 0.9 gate that its true rate would fail. #29 said a human spot-checks a sample, but not how many items, against what target, or what happens when the judge disagrees.

Four more facts shape this decision:

- **The bake-off needs the citation gate.** #29 §5 defers only the lead-time and trace gates to the end-to-end milestone. So the citation judge must be trustworthy before the held-out run of [#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38).
- **The judges named in [ADR 0006](0006-provisional-llm-provider-per-role.md) cannot grade the bake-off fairly.** Claude Sonnet 5.5 judges GPT runs and GPT-6.2 Sol judges the Claude fallback pair, but the bake-off compares a Claude pair, a GPT pair and a Mistral pair. Different judges per pair would give each pair a different, differently biased yardstick.
- **There is one labeller,** the owner. Agreement between two annotators (Cohen's kappa) cannot be measured.
- **The held-out set is small.** About 12 scenarios, of which about 4 are labelled *warn*. "*warn* recall ≥ 90 %" over 4 scenarios means 4 out of 4, and a percentage suggests a precision the sample cannot give.

Research basis:
- Zheng et al. (2023), *Judging LLM-as-a-Judge* ([arXiv:2306.05685](https://arxiv.org/abs/2306.05685)): judges have position, verbosity and self-preference bias.
- Shankar et al. (2024), *Who Validates the Validators?* ([arXiv:2404.12272](https://arxiv.org/abs/2404.12272)): evaluation criteria drift as people label outputs, so labels and criteria must be revisited together.
- For Tunisian text specifically, LLM judges overrate dialect quality and agree poorly with native annotators ([whatsapp-and-darja.md](../research/whatsapp-and-darja.md)).

## Options considered

1. **Trust the judge, spot-check by hand (the #29 text as written).** Cheap. But there is no number to show that the judge agrees with the owner, and a lenient judge silently inflates a hard gate.
2. **Replace the judges with human grading only.** Fully trustworthy for one milestone. But it cannot run on every development pass, and it does not scale to about 180 milestone investigations.
3. **Align each judge against owner labels before its gate counts, and version everything a score depends on.** The judge is treated as a classifier with a measured true-positive rate (TPR) and true-negative rate (TNR) on a held-out test split. Gates use rates corrected for the judge's measured error. Every score carries the rubric, prompt and model versions it was produced under. This costs a day or two of labelling, then little per judge.

## Decision

**Option 3.**

### Labels and splits

- **Citation judge: 120 labelled pairs** (a sentence and one evidence item it cites). Each pair gets two yes/no labels: *supports* (recall) and *needed* (precision).
  - About 60 natural pairs come from a **development-only** bake-off run.
  - About 60 are **planted failures**: the wrong evidence item from the same investigation, an item that contradicts the sentence, or a citation that is not needed. Wrong numbers are not planted, because the code step of the citation check already catches them.
  - About half of the labels are failures, so the TNR can be measured at all.
  - The split is stratified by pass and fail: **20 train / 50 dev / 50 test**. Train items are the few-shot examples in the judge prompt. Dev items are used while iterating on the prompt. **Test items are run once per judge version and never tuned on.**
- **Liaison judges: three binary criteria, not one holistic score.**
  - Two rubric points move to code. *Actions only from the playbook* becomes a deterministic check against the fixed playbook list ([ADR 0021](0021-where-offline-evaluation-runs.md) runs it in CI). *Every claim cited* is already the code step of the citation check.
  - The judge keeps *faithful to the evidence*, *no diagnosis* and *clear French*, each pass or fail. A 1–5 score hides which criterion failed and cannot be aligned.
  - **About 60 French explanations** are labelled on all three criteria, with planted failures per criterion, split **10 / 25 / 25**.
  - The owner's 20 % hand-check in #29 becomes this labelling.
- Labels do not depend on the judge. Aligning another judge model means running it on the same test split. **Labelling is the expensive part, and adding a judge is cheap.**

### Agreement check without a second labeller

- **Intra-rater agreement replaces Cohen's kappa between two people.** At least two weeks after labelling, the owner relabels a random sample: 30 of the 120 citation pairs and 15 explanations per liaison criterion. The sample is shuffled, and the first labels stay hidden.
- **Target: κ ≥ 0.8** between the two passes. Below that, the criterion's definition is too vague for any judge to match. It is rewritten (a major rubric version) and relabelled before alignment counts.
- When the judge and the owner disagree on the **dev** split, the owner looks at the item again. A label may be wrong (criteria drift). Every changed label is logged with its reason. Test labels are only changed through a new rubric version.

### Alignment targets and what a miss means

- A judge's gate counts only when, on the test split, **TPR ≥ 0.85 and TNR ≥ 0.90**. Each is reported with its Wilson 95 % interval. TNR is the safety number, because a lenient judge inflates the gate.
- **On a miss:**
  1. Iterate the judge prompt **on the dev split only**, at most 3 rounds.
  2. Try another judge model, of a family different from the model under test.
  3. If it still misses, the metric is **reported, not gated**, and marked "unaligned judge". For that milestone the owner hand-labels the held-out items instead. The held-out set is small enough for that.
- The target is never lowered, and the test split is never re-run until it passes. Either would turn the test split into a dev split. Every attempt is logged in the alignment report.
- The alignment report records the judge model, the prompt and rubric versions, the labels used, TPR and TNR with intervals, the intra-rater κ and every attempt. It is committed under `docs/evaluation/alignment/`.

### Which judge grades what

- **The bake-off uses one judge from a fourth family,** neither Claude, GPT nor Mistral (for example Gemini), for all three pairs. This gives one alignment and one yardstick.
- After the provider decision, the judges in ADR 0006 are aligned on the same labels before they gate a milestone.
- The pairwise, both-orders comparison of French explanations in #29 §4 stays, but only to rank pairs in the bake-off. It is reported, never gated.

### Gates use corrected rates

- A judged rate is corrected for the judge's measured error, using the Rogan–Gladen estimator (Rogan & Gladen 1978):

  `θ = (p_obs + TNR − 1) / (TPR + TNR − 1)`, clipped to [0, 1]

- The interval comes from bootstrapping the test-split labels together with the observed items.
- **The gate is applied to the corrected rate.** The raw judged rate is reported next to it.

### Versioning

- Every judged score, in LangSmith experiment metadata ([ADR 0020](0020-langsmith-tracing-with-masked-message-text.md)) and in the committed milestone summary (ADR 0021), records:
  - rubric version;
  - judge prompt version;
  - judge model id, as the dated snapshot rather than an alias;
  - the alignment report it passed.

  These are added to what ADR 0021 already records: code commit, model profile and scenario-bundle checksums.
- Rubrics and judge prompts are versioned files in `docs/evaluation/rubrics/`, until the code layout ([#17](https://github.com/mc2068/tunisia-fishfarm-ai/issues/17)) gives them a home next to the evaluation code. Changes are logged in `docs/evaluation/CHANGELOG.md` with semantic versions:
  - **major:** a criterion added, removed or redefined. Scores on either side are not comparable, and the judge is re-aligned;
  - **minor:** wording changes. The test split is re-run;
  - **patch:** typos and formatting.
- **A comparison runs every arm under one rubric, one prompt and one judge version.** This covers the bake-off, and a milestone compared with the last.

### Small-sample honesty

- **Gates over small counts are written as counts.** "No *warn*-labelled held-out scenario missed" replaces "*warn* recall ≥ 90 %". Percentages stay where N is large, such as calibration over about 180 milestone verdicts ([ADR 0002](0002-computed-calibrated-verdict-confidence.md)).
- **Every reported rate has a Wilson 95 % interval** next to it.
- **The bake-off reports an exact McNemar test** on per-scenario pass^5 between each two pairs. It counts only the scenarios where one pair passed and the other failed. With 12 held-out scenarios, a difference is significant at α = 0.05 only from about 6–0 among those scenarios. This formally backs the #29 rule that a gap of 1–2 scenarios is a tie. It is used to justify ties, not to pick winners.

The process rules that go with this decision are in [`docs/evaluation/README.md`](../evaluation/README.md):
- bottom-up error analysis;
- how a new failure mode enters the evaluation;
- adversarial scenarios;
- live failures becoming scenarios.

## Consequences

- Every judged gate can be defended with a number: "the judge agrees with me on 92 % of the failures it should catch, and the gate is applied after correcting for the 8 % it misses."
- The citation judge must be aligned before the bake-off's held-out run. That adds a step to #38: a development run, then labelling and alignment, then the held-out run.
- The owner spends about a day and a half labelling: 120 citation pairs, 60 explanations on 3 criteria, and the relabel sample two weeks later.
- Changing a rubric criterion is no longer free. It forces re-alignment and breaks comparability with older scores, which is visible in the changelog.
- Small-sample gates read as strict as they really are. Nobody can quote "90 % recall" from 4 scenarios.
- A judge that cannot be aligned does not block a milestone. It costs owner time on the held-out set instead.

## In brief

An LLM judge is a classifier, so it gets measured like one. The owner labels about 120 citation pairs and 60 French explanations, half of them planted failures, and keeps a test split the judge prompt is never tuned on. A judge's gate counts only if it catches at least 90 % of the failures the owner marked and passes at least 85 % of the good items. Gates then use rates corrected for the judge's error. Every score names the rubric, prompt and judge versions behind it. One labeller means agreement is checked by relabelling a sample two weeks later. Small samples are reported as counts with intervals, and the bake-off's tie rule is backed by McNemar's test.
