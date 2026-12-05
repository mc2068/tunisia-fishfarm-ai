# Contributing

Thanks for your interest. This document describes how work flows through the repository.

## Workflow

1. **Every change starts from an issue.** Open questions live on the [planning map](https://github.com/mc2068/tunisia-fishfarm-ai/issues/1); see [`docs/planning.md`](docs/planning.md) for how the map and its tickets work.
2. **Branch from `main`** using one of these prefixes:
   - `feat/<slug>` — new functionality
   - `fix/<slug>` — bug fixes
   - `docs/<slug>` — documentation and ADRs
   - `research/<slug>` — research findings that back a decision
   - `chore/<slug>` — tooling and maintenance
3. **Open a pull request** that links its issue (`Closes #<n>`) and fills in the template.
4. **Squash-merge** once checks pass and the change is reviewed.

## Commit messages

Commits follow [Conventional Commits 1.0](https://www.conventionalcommits.org):

```
<type>(<optional scope>): <imperative summary, ≤ 72 chars>

<optional body: what changed and why>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `chore`.

Examples:

```
docs(adr): record the choice of agent framework
feat(ingest): pull Copernicus Marine forecasts for each farm
fix(alerts): stop duplicate WhatsApp messages on webhook retries
```

Keep commits small and atomic: one logical change each.

## Architecture Decision Records

Significant, hard-to-reverse decisions are recorded in [`docs/adr/`](docs/adr/) using the format described in [ADR 0000](docs/adr/0000-record-architecture-decisions.md).

- Number ADRs sequentially: `NNNN-short-title.md`.
- Every ADR lists the options considered and why the rejected ones lost.
- ADRs are immutable once accepted; a later ADR may supersede an earlier one.

## Domain language

Use the terms defined in [`CONTEXT.md`](CONTEXT.md) in code, docs and issues. If a new concept appears, add it to the glossary in the same pull request.
