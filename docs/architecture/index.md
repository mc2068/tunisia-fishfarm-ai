# Architecture overview

Five diagrams that put the whole project on a few pages. Each answers one question, and each is drawn only from what is already decided in the [ADRs](../adr/), the glossary in [`CONTEXT.md`](../../CONTEXT.md) and the [planning map](https://github.com/mc2068/tunisia-fishfarm-ai/issues/1). Anything still undecided is drawn with a **dashed outline** and labelled with the ticket that will settle it.

Read them in order: who the system serves, what runs where, how one investigation works, the words it is built on, and what is left to decide.

| # | Diagram | Question it answers |
|---|---|---|
| 1 | [System context](#1-system-context) | Who and what does the system talk to? |
| 2 | [Containers and services](#2-containers-and-services) | What runs where? |
| 3 | [Investigation flow](#3-investigation-flow) | How does one reading become one verdict? |
| 4 | [Domain model](#4-domain-model) | How do the glossary terms relate? |
| 5 | [Roadmap](#5-roadmap) | Where does the map stand, and what comes next? |

---

## 1. System context

![System context: data sources feed the system, which reaches the farm manager through WhatsApp, the dashboard and the 3D twin](01-system-context.svg)

Four kinds of input come in on the left. Copernicus Marine and Open-Meteo give regional ocean and weather data. Official notices are injected by scenarios in the MVP. Simulated cage sensors give the only on-site readings. The system turns them into a verdict, and the farm manager sees it in three places: WhatsApp (alerts out, Darja replies in), the dashboard and the 3D digital twin.

- Decided in: [#11](https://github.com/mc2068/tunisia-fishfarm-ai/issues/11), [#12](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12), [ADR 0004](../adr/0004-mcp-for-public-data-with-replay-mode.md), [ADR 0015](../adr/0015-one-vm-with-docker-compose.md).
- Open: how realistic the simulated sensors must be ([#28](https://github.com/mc2068/tunisia-fishfarm-ai/issues/28)); what the WhatsApp messages look like ([#15](https://github.com/mc2068/tunisia-fishfarm-ai/issues/15)); what the twin shows ([#16](https://github.com/mc2068/tunisia-fishfarm-ai/issues/16)); the visual direction of the dashboard and twin ([#39](https://github.com/mc2068/tunisia-fishfarm-ai/issues/39)). Automated ingestion of official notices is listed under *Not yet specified* on the map.

## 2. Containers and services

![Containers: Next.js on Vercel, and API, worker, MCP service and Postgres on one Compose VM, with managed services alongside](02-containers.svg)

The backend is one Docker Compose stack on a single VM: the FastAPI **API** (REST, the SSE stream and the WhatsApp webhook, behind Caddy), the **agent worker** that runs schedules and investigations, one **MCP service** holding the three read-only data servers, and **Postgres with TimescaleDB** as the only database. The API never runs an investigation; it queues one in Postgres and the worker claims it. The frontend is Next.js on Vercel, and browsers stream live events straight from the API.

- Decided in: ADRs [0010](../adr/0010-fastapi-serves-the-api.md)–[0018](../adr/0018-one-mcp-service-with-per-session-mode.md), [0020](../adr/0020-langsmith-tracing-with-masked-message-text.md) and [0022](../adr/0022-online-monitoring-code-metrics-and-heartbeats.md).
- **Proposed, not accepted:** the LLM providers ([ADR 0006](../adr/0006-provisional-llm-provider-per-role.md), OpenAI provisionally, with Claude as the fallback pair) and LangGraph as the orchestration framework ([ADR 0008](../adr/0008-langgraph-investigation-orchestration.md)). The supervisor bake-off ([#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38)) confirms or replaces both. The prototype runs on a free Gemini and Groq profile ([ADR 0019](../adr/0019-free-model-profile-for-the-prototype.md)).
- Open: the 3D engine for the twin (React Three Fiber is the owner's preference) is confirmed in an ADR from [#16](https://github.com/mc2068/tunisia-fishfarm-ai/issues/16) and [#17](https://github.com/mc2068/tunisia-fishfarm-ai/issues/17); authentication, rate limiting and versioning are *Not yet specified*.

## 3. Investigation flow

![Investigation flow: anomaly, specialists, guardrail bounds, supervisor, verdict, then alert, digest or record, and the liaison](03-investigation-flow.svg)

A reading or forecast that breaks one of the 11 rules raises an **anomaly**. A fixed dispatch table picks which of the six **specialists** run, in parallel; two are plain code and four are small-model agents, and all return the same **Evidence** records. Code computes the **guardrail bounds**, the lowest and highest level the evidence allows. The **supervisor** chooses a level inside those bounds and cites evidence for every sentence, and code checks the citations. The **verdict** carries a confidence computed from the evidence, never stated by the model.

A *warn* is sent at once and escalates to the backup contact if nobody acknowledges it. A *monitor* waits for the 07:00 digest. A *benign* verdict is recorded and never sent. The farm manager's reply goes to the **liaison**, which classifies it as *explain*, *fresh check*, *acknowledge* or *ambiguous*; only code acts on it, and a fresh check starts a new investigation through the same path.

- Decided in: ADRs [0001](../adr/0001-fixed-dispatch-and-guardrail-bounded-verdicts.md), [0002](../adr/0002-computed-calibrated-verdict-confidence.md), [0003](../adr/0003-specialists-share-one-evidence-contract.md), [0007](../adr/0007-provider-fallback-and-fallback-verdict.md), [0008](../adr/0008-langgraph-investigation-orchestration.md) (Proposed) and [0009](../adr/0009-intent-routed-liaison.md); actions come only from the [playbook](../playbook.md).

## 4. Domain model

![Domain model: Farm, Cage, Reading, Anomaly, Investigation, Evidence, Verdict and Alert](04-domain-model.svg)

The glossary as one data model. A farm in the Bay of Monastir holds cages; each cage records readings; a reading (or an official notice) can raise an anomaly. Anomalies on the same farm join one **investigation**, the aggregate root, which gathers evidence and ends in exactly one verdict. A verdict may be delivered as one alert. Every record carries its run, live or a scenario run, so scenario runs never reach a real phone ([ADR 0017](../adr/0017-scenario-runs-are-isolated-from-live.md)). People appear only as opaque ids; names and numbers live in a separate contact directory ([ADR 0013](../adr/0013-personal-data-in-a-separate-contact-directory.md)).

Terms not drawn as entities: *Specialist*, *Guardrail* and *Playbook* are fixed configuration; *Digest* is a daily bundle of *monitor* verdicts; *Liaison* is the conversation layer; *Scenario*, *Expected outcome*, *Look-alike* and *Playback* belong to evaluation. All are defined in [`CONTEXT.md`](../../CONTEXT.md).

## 5. Roadmap

![Roadmap board: decided, frontier, blocked, spec and build](05-roadmap.svg)

Sixteen tickets are closed and ADRs 0000–0022 are written, two of them still *Proposed*. Five questions are on the frontier (unblocked, unassigned). Three tickets wait on them, and the MVP spec ([#18](https://github.com/mc2068/tunisia-fishfarm-ai/issues/18)) waits on five. Build milestones are defined by the spec and are not written yet. The bake-off ([#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38)) runs at the first build milestone and settles ADRs 0006 and 0008.

The design direction ([#39](https://github.com/mc2068/tunisia-fishfarm-ai/issues/39)) blocks three tickets (#16, #17 and #18), more than any other open question, so it is highlighted as the one to take next.

## Open / to decide

| Question | Ticket | Blocks |
|---|---|---|
| Visual and motion design direction | [#39](https://github.com/mc2068/tunisia-fishfarm-ai/issues/39) | #16, #17, #18 |
| How realistic the simulated cage sensors must be | [#28](https://github.com/mc2068/tunisia-fishfarm-ai/issues/28) | #16, #18 |
| How alerts and conversations work on WhatsApp | [#15](https://github.com/mc2068/tunisia-fishfarm-ai/issues/15) | #18 |
| Scenario catalogue and expected outcomes | [#36](https://github.com/mc2068/tunisia-fishfarm-ai/issues/36) | #38 |
| Darja intent set | [#37](https://github.com/mc2068/tunisia-fishfarm-ai/issues/37) | #38 |
| What the 3D twin shows and how it is wired | [#16](https://github.com/mc2068/tunisia-fishfarm-ai/issues/16) | #17, #18 |
| Code layout and engineering conventions | [#17](https://github.com/mc2068/tunisia-fishfarm-ai/issues/17) | #18 |
| Supervisor bake-off (settles ADRs 0006 and 0008) | [#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38) | first build milestone |
| MVP spec | [#18](https://github.com/mc2068/tunisia-fishfarm-ai/issues/18) | build |

The diagrams are plain SVG. When a ticket closes, update the matching diagram in the same pull request as its ADR.
