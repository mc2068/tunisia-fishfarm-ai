# 0016. A worker runs the schedules and a Postgres investigation queue

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

Two kinds of background work run all the time.

**Periodic jobs:**

| Job | Cadence |
|---|---|
| Simulated cage readings ([#28](https://github.com/mc2068/tunisia-fishfarm-ai/issues/28)) | Every minute |
| Anomaly rules on new readings ([#12](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12)) | After each batch |
| Open-Meteo marine and weather | Hourly |
| Copernicus Marine products | Daily, after each product's update time |
| **Digest** | 07:00, Africa/Tunis |
| Escalation of an unacknowledged *warn* to the **Backup contact** ([#11](https://github.com/mc2068/tunisia-fishfarm-ai/issues/11)) | A timer per alert |
| Nightly database dump ([ADR 0015](0015-one-vm-with-docker-compose.md)) | Daily |

**Investigations.** Each anomaly starts one, and it runs for up to about 5 minutes ([ADR 0008](0008-langgraph-investigation-orchestration.md)). An investigation must not be lost if the process restarts, and two processes must never run the same one.

[ADR 0011](0011-live-events-over-sse-from-an-events-table.md) keeps the API process free of this work. The research found that APScheduler cannot share a job store across processes, and recommends one dedicated scheduler process. Celery needs a broker ([serving-storage-hosting.md §3.3](../research/serving-storage-hosting.md)). GitHub Actions schedules run every 5 minutes at most and may be dropped ([free-tiers-hosting-and-models.md §3](../research/free-tiers-hosting-and-models.md)).

## Options considered

1. **One worker process with an in-process scheduler and a Postgres job queue.**
   - APScheduler, in exactly one process, fires the periodic jobs.
   - Investigations are rows in a `jobs` table, claimed with `SELECT … FOR UPDATE SKIP LOCKED`, so each is taken by one runner and survives restarts.
   - No broker, and everything is visible in the same traces and database.
2. **Celery with Redis (or RabbitMQ), and Celery beat.** Widely known, with retries and routing. But it adds a broker service and a second scheduling model to a small VM, and nothing here needs its scale.
3. **Operating-system cron or systemd timers on the VM.** Nothing to code, but jobs run as separate commands outside the app's tracing and metrics. Escalation timers per alert do not fit a crontab.
4. **GitHub Actions schedules.** Free, but every 5 minutes at best, delays and dropped runs are documented, and schedules are disabled after 60 inactive days. That is unacceptable for a minute-level simulator and night-time escalation.
5. **`pg_cron` inside Postgres.** Runs SQL on a schedule, but our jobs are Python: API calls, agents and messages. It would only trigger something else that runs Python.

## Decision

**Option 1.**

- **The `worker` service** runs the scheduler and the investigation runners, with a bounded number of concurrent investigations. Exactly one worker replica runs the scheduler.
- **Periodic jobs** are defined in code with their cadences and time zone, Africa/Tunis. Each run records its start, end and outcome, and pings its heartbeat ([ADR 0022](0022-online-monitoring-code-metrics-and-heartbeats.md)).
- **Investigation queue:**
  - The anomaly step inserts a job row in the same transaction as the anomaly.
  - Runners claim jobs with `FOR UPDATE SKIP LOCKED` and resume from the LangGraph checkpoint after a crash ([ADR 0008](0008-langgraph-investigation-orchestration.md)).
  - A job stuck past its deadline is released and marked, and the investigation still ends in a verdict ([ADR 0007](0007-provider-fallback-and-fallback-verdict.md)).
- **Escalation timers** are due-time rows that the scheduler checks every minute. They survive restarts, and an *acknowledge* cancels them ([ADR 0009](0009-intent-routed-liaison.md)).
- **Library choice is left to build time.** The queue may be a small hand-written module or a Postgres-backed library such as Procrastinate, provided it keeps these semantics.

## Consequences

- No broker to run. Jobs, investigations, events and verdicts share one database and one backup.
- The scheduler is a singleton by design. Running two worker replicas later means splitting "scheduler" from "runner" roles, or adding a Postgres advisory lock.
- Postgres carries the queue's polling load, which is negligible at a few investigations an hour.
- An always-on worker keeps some CPU busy, which is part of why the VM was chosen ([ADR 0015](0015-one-vm-with-docker-compose.md)).

## In brief

Background work runs in one worker process: a single in-process scheduler for the clock-driven jobs, and a queue in Postgres for investigations, claimed with `SKIP LOCKED` so each runs exactly once and survives a restart. That gives Celery's guarantees without a broker. Cron and GitHub schedules lost because they are too coarse, unreliable or invisible for a night-time alert.
