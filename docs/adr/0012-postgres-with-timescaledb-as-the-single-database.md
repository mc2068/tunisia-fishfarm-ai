# 0012. PostgreSQL with TimescaleDB is the single database

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

The system stores two very different kinds of data:

- **Readings** (see [`CONTEXT.md`](../../CONTEXT.md)) are an append-only time series.
  - Cage oxygen, temperature and salinity come from simulated probes ([#12](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12)). Public data comes from six feeds.
  - The sampling rate is set in [#28](https://github.com/mc2068/tunisia-fishfarm-ai/issues/28). For sizing, assume 11 farms × 8 cages × 3 parameters, once a minute. That is about 380,000 rows a day, or 140 million a year.
  - The dashboard and the twin draw curves over hours to weeks.
- **Investigations, evidence, verdicts and alerts** are linked records with JSON evidence payloads. They are low in volume and need transactions and joins, for example "this verdict → its evidence → the readings it rests on".

Postgres is already required: LangGraph's checkpointer runs on it ([ADR 0008](0008-langgraph-investigation-orchestration.md)), and the live-event fan-out uses its `LISTEN/NOTIFY` ([ADR 0011](0011-live-events-over-sse-from-an-events-table.md)). The question is how Postgres handles the time series, or whether a second store does.

Hosting is coupled to this choice ([serving-storage-hosting.md §2–3](../research/serving-storage-hosting.md)). The backend runs on a VM the project controls ([ADR 0015](0015-one-vm-with-docker-compose.md)).

## Options considered

1. **PostgreSQL with TimescaleDB, self-hosted.**
   - For:
     - **Hypertables** split readings into time chunks automatically, so a query over the last 6 hours touches only recent chunks.
     - **Columnar compression** shrinks old chunks roughly 10–20×.
     - **Continuous aggregates** keep hourly and daily summaries up to date incrementally, so a 30-day curve reads about 720 rows instead of 43,000.
     - **Retention policies** drop old chunks in one statement.
     - It stays one database, with joins between verdicts and readings.
   - Against:
     - Compression, continuous aggregates, retention and job policies are under the Timescale License (TSL). It allows running TimescaleDB yourself but forbids offering it as a service. So it is self-hosted, or bought as Tiger Cloud (from $30 a month).
     - Cheap managed Postgres (RDS, Azure, Render, Neon) has none of these features.
     - Hypertables and refresh policies are extra concepts to learn.
2. **Plain PostgreSQL** with native partitioning, and possibly `pg_partman`.
   - For: runs on every host and managed service under the PostgreSQL licence, and dropping a partition is cheap. TimescaleDB can be added later, because it is an extension of the same engine.
   - Against: no compression, so storage grows about ten times faster. Rollups are our own incremental code, or materialized views that recompute fully. Partitions are created by a job we write.
3. **A separate time-series store (InfluxDB 3 Core or DynamoDB) plus Postgres.**
   - For: built for very high ingest, or serverless.
   - Against:
     - two databases to run, back up, secure and explain, and no joins between a verdict and its readings;
     - InfluxDB Core reserves long historical queries for its paid edition;
     - DynamoDB has no rollups and is AWS-only;
     - our volume is small for either.

## Decision

**Option 1: PostgreSQL with TimescaleDB Community, self-hosted on the backend VM, as the only database.**

- **Readings** live in a hypertable partitioned by time. Hourly continuous aggregates per cage and parameter feed the dashboard, the twin and the *cage sensors* specialist's curve checks. Chunks older than a few days are compressed. Retention is set in configuration.
- **Investigations, evidence, verdicts, alerts and the events table** are ordinary relational tables in the same database. So is the LangGraph checkpointer, kept apart as in-flight state only.
- **Personal data** sits in its own schema ([ADR 0013](0013-personal-data-in-a-separate-contact-directory.md)).
- **Binary files** are not stored in the database ([ADR 0014](0014-binary-files-in-cloudflare-r2.md)).
- **Both profiles use the same engine.** The free prototype and the paid target both self-host it on a VM ([ADR 0015](0015-one-vm-with-docker-compose.md)). If the target later wants a managed database, Tiger Cloud is the path that keeps every feature.

## Consequences

- A year of readings fits comfortably on the prototype VM's disk, and curves stay fast without hand-written rollup jobs.
- The licence position must be stated correctly: the TSL features are free to use on our own server, and we never offer the database to others as a service.
- Moving to a cheap managed Postgres later would mean losing compression and continuous aggregates, or rewriting them as plain partitions and rollups. This is the lock-in being accepted.
- Backups cover a single database ([ADR 0015](0015-one-vm-with-docker-compose.md)).

## In brief

The system needs both a time series and a graph of verdicts and evidence. TimescaleDB gives Postgres the time-series features of a specialised database: chunking, compression, self-updating rollups and retention. The data stays in one engine, so a verdict can be joined to the readings behind it. Its licence only forbids reselling it as a service, and since we run our own VM that costs nothing.
