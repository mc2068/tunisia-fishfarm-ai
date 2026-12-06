# 0017. Scenario runs are isolated from live operation, and visitors get playback

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

A **Scenario** (see [`CONTEXT.md`](../../CONTEXT.md)) drives both evaluation ([#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29)) and the **Digital twin**. On the deployed prototype, two things happen at the same time:

- **Live operation** of the bay: simulated cages, live public data, real alerts to the owner's phone.
- **Scenario runs:** the owner's evaluation runs, and demonstrations on the twin, for example a hypoxia night played for a visitor.

Neither may leak into the other:

- a scenario's *warn* must never reach a WhatsApp number or start an escalation;
- a scenario's readings must never trigger a live anomaly or appear in a live curve;
- a live event must never be counted in an evaluation.

The prototype also runs on free model quotas ([ADR 0019](0019-free-model-profile-for-the-prototype.md)), which a public button could exhaust.

## Options considered

**Keeping scenario runs apart from live operation**

1. **Tagged runs.** Every reading, anomaly, investigation, evidence item, verdict, alert and event belongs to exactly one run: the live run, or one scenario run. Everything downstream is scoped by run. Delivery to WhatsApp happens only for the live run.
2. **A separate demo deployment.** Scenarios play only in a second deployment, or locally. The data stays simple, but there are two deployments to keep free and running, and the twin cannot switch between live and a scenario.
3. **Replay pauses live.** Starting a scenario suspends live monitoring until it ends. The simplest code, but a demonstration could hide a real night-time event, which is exactly what the system exists to catch.

**What a visitor's "play scenario" button does**

4. **Playback of a recorded scenario run.** The twin re-reads the events table of a run recorded earlier ([ADR 0011](0011-live-events-over-sse-from-an-events-table.md)), at its original pace or faster. No model is called.
5. **A live scenario run per click, rate-limited.** Authentic, but the free quota can run out, and the next visitor waits or sees a fallback verdict.
6. **A live scenario run on every click.** Any crawler would exhaust the quota within hours.

## Decision

**Options 1 and 4.**

- **The run is a key on every record.**
  - The live run is a single, permanent run.
  - A **Scenario run** is created when a scenario is played through the system. It records the scenario id, the code and model versions, and the start time.
  - Anomaly rules, dispatch, investigations, confidence and the events stream are all scoped to one run.
- **Scenario runs never deliver.** Their alerts are recorded with the recipient they would have had and shown on the twin as "would have sent". The messaging layer refuses any alert whose run is not live, and a test covers it.
- **Scenario runs read frozen data.** Their MCP sessions are in replay mode for that scenario's bundle ([ADR 0018](0018-one-mcp-service-with-per-session-mode.md)), and their cage readings come from the scenario script, so they cannot reach a live API.
- **Visitors get playback.** The public twin lists recorded scenario runs and plays them back from their events. Starting a scenario run, which calls models, is limited to the owner and to scheduled evaluation jobs.
- **The twin shows one run at a time** and labels it clearly: *Live* or *Scenario: \<name\>*.

## Consequences

- Evaluation, demonstrations and live operation share one deployment and one codebase, and a scenario cannot page the owner by accident.
- Every query and index includes the run. Forgetting it is the main risk, so the data-access layer takes the run as a required argument.
- Playback is deterministic and free, but it shows what the system did when the run was recorded. Recorded runs are refreshed when the agent changes, and each carries its code and model versions.
- Glossary: **Scenario run** and **Playback** are added to [`CONTEXT.md`](../../CONTEXT.md).

## In brief

Live monitoring and scenario runs share the deployment, so every record carries the run it belongs to, and only the live run can send a WhatsApp message. Visitors watch recorded runs played back from the events table. That costs nothing, can't use up the free model quota, and never interrupts the real night watch.
