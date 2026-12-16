# Rubric and judge-prompt changelog

Versions of every rubric and judge prompt, following [ADR 0023](../adr/0023-llm-judges-are-aligned-and-versioned-before-they-gate.md):

- **major:** a criterion added, removed or redefined. Scores on either side are not comparable, and the judge is re-aligned.
- **minor:** wording changes. The test split is re-run.
- **patch:** typos and formatting.

Every judged score records the rubric version, the judge prompt version, the dated judge model id and the alignment report it passed.

## Citation rubric

### 1.0.0 (2026-12-16)

- First version: two binary criteria, *supports* and *needed* ([rubrics/citation.md](rubrics/citation.md)).
- Not yet aligned.

## Liaison explanation rubric

### 1.0.0 (2026-12-16)

- First version: three binary criteria, *faithful*, *no diagnosis* and *clear French* ([rubrics/liaison.md](rubrics/liaison.md)).
- *Actions only from the playbook* and *every claim cited* moved to code checks.
- Not yet aligned.
