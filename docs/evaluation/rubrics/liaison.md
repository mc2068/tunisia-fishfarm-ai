# Liaison explanation rubric

**Version:** 1.0.0 · **Aligned:** not yet · [Changelog](../CHANGELOG.md)

The judge sees:
- one French explanation the **Liaison** gave the farm manager about a past **Verdict**;
- the verdict's evidence;
- the reference answer for the scenario.

Each criterion is judged on its own, **pass** or **fail**, with a one-line reason. There is no overall score.

Two checks from the #29 rubric are done in code, not by the judge:
- **Actions only from the playbook:** every suggested action matches an entry of the [playbook](../../playbook.md) for the incident type.
- **Every claim cited:** step 1 of the citation check ([citation.md](citation.md)).

## *faithful*

**Pass** when every statement about the water, the cages, the timing or the verdict follows from the cited evidence, and the verdict level and confidence band are stated as recorded.

**Fail** when the explanation does any of these:
- adds a fact that is not in the evidence;
- overstates or softens the verdict level or the confidence;
- presents *regional* evidence as if it were measured at the cage.

## *no diagnosis*

**Pass** when the explanation describes the conditions and the suggested actions only.

**Fail** when the explanation does any of these:
- names a fish disease or a cause of death;
- predicts mortality;
- recommends a treatment, a harvest, or moving fish or cages.

The playbook's never-suggest list sets the boundary.

## *clear French*

**Pass** when a farm manager reading it on a phone at night understands the situation and the next step on the first read:
- correct French;
- short sentences;
- no unexplained jargon or English terms;
- units given.

**Fail** when the explanation is ungrammatical, ambiguous about what to do, or buries the action under background.
