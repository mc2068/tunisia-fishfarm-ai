# tunisia-fishfarm-ai

**Agentic water-quality intelligence for Tunisian sea-cage fish farms.**

[![Status: design phase](https://img.shields.io/badge/status-design%20phase-blue)](https://github.com/mc2068/tunisia-fishfarm-ai/issues/1)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-yellow.svg)](https://www.conventionalcommits.org)

---

## The problem

Tunisia farms sea bream and sea bass in floating cages along its eastern coast — Monastir, Hergla, Bizerte. A single bad night can wipe out a cage: dissolved oxygen collapses, a heatwave stratifies the water column, an algal bloom drifts in, or a storm hits. Continuous monitoring instruments are expensive, and grab samples miss the events that matter.

By the time a farm manager sees dead fish, it is too late to act.

## The idea

A system that watches the water around each cage and, when something looks wrong, **investigates before it alerts**:

1. **Readings** stream in from cage sensors (simulated in this project, behind an interface a real sensor can plug into) and from public ocean, satellite and weather data.
2. An **anomaly** — a reading or forecast that breaks a rule — opens an **investigation**.
3. A supervisor agent dispatches **specialists** in parallel (ocean forecast, satellite imagery, weather, farm history, …). Each returns **evidence**.
4. The supervisor weighs the evidence and records a **verdict**: *benign*, *monitor* or *warn*, with a confidence and the evidence behind it.
5. The farm manager receives the verdict on **WhatsApp**, in French, and can ask follow-up questions in French or Tunisian Darja.
6. A **live 3D digital twin** of the bay shows the whole chain end to end: data flowing, the investigation running, the alert going out.

The vocabulary above is defined precisely in [`CONTEXT.md`](CONTEXT.md).

For the whole picture on a few pages (system context, containers, the investigation flow, the domain model and the roadmap), see the [architecture overview](docs/architecture/index.md).

## Status

The project is in its **design phase**. Every open question is tracked as an issue on the planning map:

➡️ **[Map: Tunisian fish-farm water intelligence](https://github.com/mc2068/tunisia-fishfarm-ai/issues/1)**

Each technology choice is recorded as an Architecture Decision Record in [`docs/adr/`](docs/adr/) together with the alternatives that were rejected and why. The build starts once the MVP specification (`docs/spec.md`) is complete.

## Repository layout

```
.
├── CONTEXT.md            # Domain glossary — the project's shared language
├── docs/
│   ├── adr/              # Architecture Decision Records
│   ├── architecture/     # Overview diagrams and how they fit together
│   ├── research/         # Research findings that back decisions
│   └── planning.md       # How the planning map and its issues work
└── .github/              # Issue and pull-request templates
```

The code layout is itself an open decision on the map and will appear here once it is settled.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the workflow, commit conventions and the ADR process.

## License

[MIT](LICENSE) © 2026 Mohamed Chakroun
