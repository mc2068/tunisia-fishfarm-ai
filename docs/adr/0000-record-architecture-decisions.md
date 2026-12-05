# 0000. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-05

## Context

This project makes many technology choices — model provider, agent framework, API layer, storage, hosting, 3D engine — each with credible alternatives. Months later, the reasons behind a choice are easy to forget and hard to reconstruct, and every choice must be explainable to reviewers, collaborators and clients.

## Decision

Record every significant, hard-to-reverse decision as an Architecture Decision Record (ADR) in `docs/adr/`, using a lightweight [MADR](https://adr.github.io/madr/)-style template:

```markdown
# NNNN. <Decision title>

- **Status:** Proposed | Accepted | Superseded by NNNN
- **Date:** YYYY-MM-DD
- **Decided in:** <link to the issue>

## Context
<the forces at play: requirements, constraints, what the research found>

## Options considered
1. <Option A> — pros / cons
2. <Option B> — pros / cons
3. <Option C> — pros / cons

## Decision
<the chosen option, in one or two sentences>

## Consequences
<what becomes easier, what becomes harder, what we must now watch>
```

Rules:

- Files are numbered sequentially: `NNNN-short-kebab-title.md`.
- Every ADR names the rejected options and why they lost.
- An accepted ADR is never edited in substance; a new ADR supersedes it.
- An ADR links the issue where the decision was made, and that issue links back.

## Consequences

- Each technology choice has a durable, reviewable justification.
- Writing an ADR adds a small cost to every significant decision; small, easily reversed choices do not need one.
