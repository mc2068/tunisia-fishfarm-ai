# Serving, storage, hosting and observability

Research for [#7](https://github.com/mc2068/tunisia-fishfarm-ai/issues/7). Input to the decision in [#14](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14).

All sources were opened on **2026-12-05**. Prices are list prices on that date, in the currency the provider publishes, and exclude VAT unless stated otherwise. Providers change prices often, so re-check them before the decision is recorded.

## Question

What should serve the system, store its data, host it, and observe it, and why?

The ticket's scope:

- **API layer:** FastAPI versus alternatives (Litestar, Django Ninja, Node/Express, serverless functions). Criteria: async support, validation, OpenAPI, and WebSocket/SSE streaming for the dashboard and the digital twin.
- **Storage:** time-series readings plus investigations and verdicts. Candidates: PostgreSQL with TimescaleDB, plain PostgreSQL, DynamoDB, InfluxDB, and object storage for satellite tiles.
- **Hosting:** AWS, Azure, GCP, Render, Fly.io, Railway, Hetzner. Criteria: cost of a small always-on deployment, background jobs and schedulers, and what Tunisian personal-data law (Loi organique n° 2004-63, INPDP) means for hosting abroad.
- **Observability and evaluation:** LangSmith versus Langfuse, Arize Phoenix and OpenTelemetry-based tracing. Covers offline evaluation datasets and online monitoring.

## Summary

- **API layer.** FastAPI, Litestar and Django Ninja all give typed validation and generated OpenAPI. FastAPI and Litestar both have first-party WebSockets and Server-Sent Events (SSE). FastAPI added native SSE in 0.135.0 [2]. Litestar goes further, with a built-in pub/sub "channels" layer that has Redis and Postgres backends [7]. With FastAPI you assemble that layer yourself; its docs point to `encode/broadcaster` [3]. Django Ninja needs Django Channels for WebSockets [9]. Express needs third-party packages for validation, OpenAPI and WebSockets [10]. Serverless functions are a poor fit for long-lived streams: API Gateway WebSocket connections are capped at 2 hours and close after 10 minutes idle [13].
- **Storage.** A single PostgreSQL database can hold readings, investigations, verdicts and alerts. TimescaleDB adds automatic time partitioning, columnar compression, continuous aggregates and retention policies, but those extras are under the source-available Tiger Data License (TSL) [15]. Managed Postgres offerings either lack TimescaleDB or ship only its Apache-2 core: Azure and Render ship Apache-2 only [18][20], and the AWS RDS extension list does not include it [19]. Plain PostgreSQL gets partitioning and BRIN indexes for free, but partitions must be created by hand or by a tool [22][23]. DynamoDB and InfluxDB 3 Core each solve part of the problem and would add a second database for the relational data. Satellite tiles belong in object storage. Cloudflare R2 charges no egress [30]. S3 Standard in Milan is $0.024/GB-month [29].
- **Hosting.** For an always-on API, worker and database, the cheapest serious options are a single Hetzner VM (from €5.49–€19.99/month for 1–2 vCPU [32]) or a PaaS bundle on Render, Fly.io or Railway (roughly $10–35/month before data growth [34][36][37]). Always-on containers on Cloud Run or Azure Container Apps cost roughly $45/month for compute alone at the listed rates [41][42]. Tunisian law makes **every transfer of personal data abroad** subject to INPDP authorisation (Art. 52), on top of an adequacy test (Art. 51) [46]. That covers farm managers' names, phone numbers and WhatsApp messages. It applies whichever foreign host is chosen, and also to LLM and tracing SaaS that receive conversation content.
- **Observability.** LangSmith, Langfuse and Phoenix all accept OpenTelemetry traces and support offline datasets/experiments plus online evaluators [49][50][55][56][57]. They differ in licensing and hosting. Langfuse is MIT (except `ee/`) and self-hostable, but its stack is heavy: Postgres, ClickHouse, Redis and S3, with 4 cores and 16 GiB recommended [52][53][54]. Phoenix is free to self-host on SQLite or Postgres under Elastic License 2.0 [57][58][59]. LangSmith is SaaS-first, with self-hosting on Enterprise only [48]. The OpenTelemetry GenAI conventions are still at **Development** status [62].

## Findings

### 1. API layer

#### 1.1 Comparison

| Criterion | FastAPI | Litestar | Django Ninja | Node / Express 5 | Serverless (AWS Lambda + API Gateway) |
|---|---|---|---|---|---|
| Async | Yes (ASGI, Starlette) [1] | Yes (ASGI) [5] | Yes, async views [8] | Yes; rejected promises reach error middleware since v5 [11] | Per-invocation; max 30 min per call [12] |
| Validation | Pydantic [1] | Pydantic, attrs, dataclasses, TypedDict, msgspec [5] | Pydantic [8] | Not in core; middleware modules [10] | Whatever the function code uses |
| OpenAPI | Generated; Swagger UI and ReDoc [1] | Generated; Swagger, ReDoc, Stoplight, RapiDoc [5] | Generated [8] | Not in core [10] | Not generated from code (not investigated further) |
| WebSockets | Yes; in-memory broadcast is single-process only [3] | Yes, plus a `channels` pub/sub plugin (memory, Redis, Postgres backends) [7] | Through Django Channels [9] | Not in core [10] | API Gateway WebSocket API: 2 h max connection, 10 min idle timeout, 32 KB frames, 128 KB messages [13] |
| SSE | Native since 0.135.0, with 15 s keep-alive pings and `Last-Event-ID` resume [2] | `ServerSentEvent` response class [6] | Not mentioned on the project home page [8] | Not in core [10] | Lambda response streaming up to 200 MB [12]; HTTP API integration timeout limits not verified here |
| Governance | MIT; one listed maintainer; funded mainly by the author's company (FastAPI Cloud) [4] | Community-driven, core team of 5 maintainers [5] | Not investigated | Express Technical Committee [11] | Vendor-managed |

#### 1.2 Arguments

**FastAPI**
- *For:* it is the default Python API framework and very widely used, so hiring, examples and LLM-SDK integration examples are plentiful. Pydantic models give one schema source for request validation, OpenAPI and SSE payload serialisation [1][2]. Native SSE suits one-way "live events" to the dashboard and the twin, with built-in keep-alive and resume [2]. It is in the same language as the likely agent stack (see the separate LLM/agent framework research).
- *Against:* pub/sub fan-out across processes is not built in. The docs' own broadcast example "will only work with a single process" and they point to `encode/broadcaster` [3], so a multi-worker or multi-instance deployment needs Redis or Postgres pub/sub wiring. Bus factor: PyPI lists one maintainer [4].

**Litestar**
- *For:* it has the most complete built-in "live events" story. `ChannelsPlugin` fans events out across processes over Redis Pub/Sub, Redis Streams (with history) or Postgres (asyncpg/psycopg). It can auto-generate WebSocket handlers per channel, with backpressure controls [7]. It supports several validation libraries, including msgspec [5]. Its multi-maintainer governance [5] spreads the bus-factor risk.
- *Against:* it has a smaller ecosystem and is less recognised by interviewers and employers than FastAPI (not quantified here).

**Django Ninja**
- *For:* it pairs a FastAPI-style typed API with the Django ORM and admin [8]. The admin would give a back-office for farms, cages and alerts at no extra cost.
- *Against:* WebSockets require adding Django Channels [9], a second programming model. The ORM is less natural for hypertable-style time-series queries (not benchmarked here).

**Node / Express**
- *For:* the dashboard and twin are web front-ends, so a JavaScript backend allows one language end to end. Express 5 fixed async error handling [11].
- *Against:* Express is "minimalist" by design: validation, OpenAPI and WebSockets all come from extra packages [10]. The agent and data-science side of the system is most likely Python, so a Node API would mean two backend runtimes.

**Serverless functions**
- *For:* scale to zero; no server to patch.
- *Against:* this system is always on. It has scheduled ingestion, detection and long-running agent investigations. Lambda allows up to 30 minutes per invocation [12], so long investigations need care. API Gateway WebSocket connections are capped at 2 hours and drop after 10 idle minutes [13], so a twin left open overnight would have to reconnect. Fan-out goes through the `@connections` API rather than in-process.

### 2. Storage

#### 2.1 What has to be stored

| Data | Shape | Notes |
|---|---|---|
| Readings | Append-only time series: (time, source, cage/place, parameter, value) | Volume scales with cages × parameters × sampling rate. For illustration, 10 cages × 6 parameters × 1/min ≈ 86,400 rows/day ≈ 31.5 M rows/year (assumption, not a requirement). |
| Anomalies, investigations, evidence, verdicts, alerts | Relational, linked records with JSON-like evidence payloads | Low volume, rich relations. Needs transactions and joins (verdict → evidence → readings). |
| Farm, cage, farm manager | Small reference data | Contains personal data (manager name, phone number); see §3.4. |
| Satellite tiles / rasters | Binary files, MB-scale | Write-once, read by the twin and specialists. |

#### 2.2 Comparison

| Criterion | PostgreSQL + TimescaleDB | Plain PostgreSQL | DynamoDB | InfluxDB 3 Core |
|---|---|---|---|---|
| Time partitioning | Automatic, by time into chunks [14] | Declarative partitioning; partitions created manually or scripted [22] | Partition key + sort key design; no time-series features | Columnar Parquet storage [27] |
| Rollups | Continuous aggregates, refreshed incrementally [16] (TSL) | Materialized views, recomputed in full on refresh [16] | Application code | Not investigated |
| Retention / compression | `add_retention_policy`, columnstore policies (TSL) [15] | `DROP`/`DETACH PARTITION`, which is cheap [22] | Time to Live (TTL) [25] | Object-storage based; historical querying listed as an Enterprise capability [27] |
| Relational data (verdicts, evidence) | Same database | Same database | Possible, but single-table design; 400 KB item limit; 1 MB per Query page [25] | Not designed for it; a second database would be needed |
| Live-event signalling | `LISTEN/NOTIFY` (8000-byte payload, delivered on commit) [24] | Same [24] | DynamoDB Streams [25] | Not investigated |
| Licence | Apache-2 core; compression, continuous aggregates, retention and jobs under TSL [15] | PostgreSQL licence | Proprietary service | MIT or Apache-2 [28] |
| Managed availability | Tiger Cloud from $30/month (30-day trial) [17]; Azure: Apache-2 edition only [18]; Render: "Community features are not available" [20]; RDS: not in extension list [19]; Fly MPG: not listed [21] | Every provider | AWS only | InfluxData cloud (not priced here) |
| Indicative cost | Self-hosted free; Tiger Cloud from $30/month [17] | From $4–15/month managed (Fly $4 [21], Render $6 [34], Lightsail $15 [40]) | On-demand $0.625 per million writes, $0.125 per million reads, $0.25/GB-month, first 25 GB free (us-east-1) [26] | Self-hosted free |

#### 2.3 Arguments

**PostgreSQL + TimescaleDB**
- *For:* one database for readings and for the investigation/verdict graph, so joins such as "verdict → evidence → the readings it rests on" are plain SQL. Hypertables partition automatically [14]. Continuous aggregates keep hourly or daily summaries current incrementally, which suits dashboards and specialists asking "what did oxygen do over the last 6 h" [16].
- *Against:* the features that make it worth adding (columnstore compression, continuous aggregates, retention and job policies) are TSL-only [15]. The TSL forbids offering TimescaleDB Community as a service but allows running it on your own infrastructure [15]. So in practice you either self-host Postgres (a VM, or a container with a volume) or pay for Tiger Cloud. The cheap managed Postgres offerings researched here do not provide the TSL features [18][19][20][21].

**Plain PostgreSQL**
- *For:* available everywhere and on every managed tier. Native declarative partitioning makes dropping old data a cheap `DROP`/`DETACH` [22]. BRIN indexes target very large tables whose column values follow physical order, which is the append-only time pattern [23]. `LISTEN/NOTIFY` can drive the live-event stream without a separate broker (payload under 8000 bytes, delivered on commit) [24]. At MVP volumes (tens of millions of rows a year, by the illustration above) it is likely sufficient (not benchmarked). Migrating to TimescaleDB later is incremental, because it is an extension of the same engine.
- *Against:* partition creation and rollups are your own code [22], or another extension such as `pg_partman`, which RDS lists [19]. No columnar compression.

**DynamoDB**
- *For:* serverless, with no instance to size; pay per request [26]. Natural if the whole system lives in AWS serverless.
- *Against:* it has no time-series rollups and no joins. The 400 KB item limit and 1 MB Query page limit [25] shape how evidence is stored. It is AWS-only, and the relational investigation data fits it poorly.

**InfluxDB 3 Core**
- *For:* purpose-built for real-time ingest. Permissive MIT/Apache-2 licence [28]. Parquet on object storage [27].
- *Against:* Core is aimed at recent data. "Historical query capability" is listed among Enterprise features [27]. It cannot hold the relational investigation data, so a second database (Postgres anyway) would be needed. That means two systems to run, back up and explain.

#### 2.4 Object storage for satellite tiles

| Option | Storage | Requests | Egress | Free tier |
|---|---|---|---|---|
| Amazon S3 Standard, Milan (eu-south-1) | $0.024/GB-month, first 50 TB tier (AWS Price List API, published 2026-11-29) [29] | Not extracted | Charged (rate not extracted) | AWS Free Tier credits (not detailed here) |
| Cloudflare R2 Standard | $0.015/GB-month [30] | $4.50 per million Class A, $0.36 per million Class B [30] | Free [30] | 10 GB-month, 1 M Class A, 10 M Class B per month [30] |
| Railway object storage | $0.015/GB-month, free egress [37] | Not listed | Free [37] | Within plan credit |
| Hetzner / self-hosted (e.g. on the VM disk) | Disk included in VM plan (e.g. 40–80 GB) [32] | — | 20 TB traffic in EU locations [32] | — |

Free egress matters if the dashboard and the twin fetch tiles directly from the bucket.

### 3. Hosting

#### 3.1 Reference deployment used for pricing

The prices below assume an always-on API process, a worker/scheduler process and a PostgreSQL database. Data volume is small at MVP scale. This is an illustrative shape, not a decision.

#### 3.2 Comparison

| Provider | Nearest / EU regions (from sources) | Compute list price | Managed Postgres | Scheduler / background jobs | Indicative monthly total for the reference deployment |
|---|---|---|---|---|---|
| **Hetzner Cloud** | Falkenstein, Nuremberg (DE), Helsinki (FI) [31][32] | CPX02 1 vCPU/1 GB/20 GB: €5.49 (HEL1) – €6.49 (DE); CPX12 2 vCPU/2 GB: €9.99–€11.99; CPX22 2 vCPU/4 GB/80 GB: €16.99–€19.99; 20 TB traffic in EU; IPv4 €0.50/month [32][33] | None (self-managed on the VM) | Your own (cron, systemd, a scheduler process) | ≈ €17–20.5 for one CPX22 running everything, TimescaleDB TSL included (self-hosted is allowed [15]) |
| **Render** | "Global regions" not listed on pricing page [34] | 0.5 CPU/512 MB $7; 1 CPU/2 GB $25; workers use the same table; free tier sleeps after 15 min idle and is "not for production" [34][35] | Free (expires after 30 days [35]); $6 (256 MB); $19 (1 GB) [34]; TimescaleDB without Community features [20] | Cron jobs billed per minute, from $0.00016/min [34] | ≈ $20 (2 × $7 + $6) to $33 (2 × $7 + $19), on the $0 Hobby workspace [34] |
| **Fly.io** | Regions vary; prices shown for iad/ewr, others may differ [36] | shared-cpu-1x 256 MB $2.19; 512 MB $3.69; 1 GB $6.70; volumes $0.15/GB; dedicated IPv4 $2 [36] | Developer $4 (shared, 256 MB); Basic $38 [21] | Not researched | ≈ $11–15 (2 × 512 MB machines + Developer MPG), region-dependent [21][36] |
| **Railway** | Amsterdam, plus US and Singapore [38] | Usage-based: ≈ $20/vCPU-month, ≈ $10/GB-RAM-month, volumes ≈ $0.15/GB; egress $0.05/GB [37] | Runs as a service on volumes (priced as above) | Cron: minimum 5 min apart, UTC, job must exit [39] | Hobby $5 includes $5 usage [37]; the real total depends on measured usage |
| **AWS** | Milan (eu-south-1) used for S3 above [29] | Lightsail: $5 (0.5 GB), $7 (1 GB), $12 (2 GB), $1.50–$2 less if IPv6-only [40]; Lambda limits in §1 [12] | Lightsail DB $15 (1 GB) [40]; RDS has no TimescaleDB [19] | EventBridge / cron on instance (not priced here) | ≈ $22 (Lightsail $7 + DB $15) [40], or $12 self-hosting Postgres on a 2 GB instance |
| **Google Cloud** | Milan (europe-west8), Turin (europe-west12) listed [41] | Cloud Run instance-based: $0.000018/vCPU-s, $0.000002/GiB-s; free 240k vCPU-s and 450k GiB-s per month (default region rates shown on the page) [41] | Cloud SQL not priced here | Cloud Scheduler / Cloud Run jobs (not priced here) | Compute only, 1 vCPU + 0.5 GiB always on ≈ $44 after free tier (calculated from [41]), plus database |
| **Azure** | Italy North [42] | Container Apps consumption, Italy North: vCPU $0.000034/s active, $0.000004/s idle; memory $0.000004/GiB-s; free 180k vCPU-s, 360k GiB-s, 2 M requests [42][43] | Flexible Server has TimescaleDB Apache-2 edition only [18]; price not researched | Container Apps jobs (billed at active rate) [43] | Compute only, 0.5 vCPU + 1 GiB always active ≈ $47 after free grants (calculated from [42]); much less if replicas sit idle [43] |

How the hyperscaler figures were calculated: a 30-day month is 2,592,000 s. Cloud Run: 1 vCPU × 2,592,000 × $0.000018 = $46.66, plus 0.5 GiB × 2,592,000 × $0.000002 = $2.59, minus the free tier ($4.32 + $0.90) ≈ $44.0. Azure: 0.5 × 2,592,000 × $0.000034 = $44.06, plus 1 × 2,592,000 × $0.000004 = $10.37, minus the free grants ($6.12 + $1.44) ≈ $46.9.

#### 3.3 Arguments

**Single VM (Hetzner, or a Lightsail instance)**
- *For:* lowest cost for always-on work, with a capped monthly price [32]. You control Postgres, so TimescaleDB Community with all TSL features is allowed [15]. A scheduler, worker and API can share one box with Docker Compose. Generous EU traffic [32].
- *Against:* you own patching, backups, TLS, monitoring and recovery. Single point of failure. Hetzner's EU locations are in Germany and Finland [31], not Tunisia. On the day of access, the Regular Performance plan page showed its create buttons as "currently unavailable" [32], so availability may vary.

**PaaS (Render, Fly.io, Railway)**
- *For:* git-push deploys, managed TLS and managed Postgres with backups. Background workers and cron are first-class: Render has cron billed per minute [34], and Railway has cron with a 5-minute minimum [39]. Low fixed cost at MVP scale [34][36][37].
- *Against:* the managed Postgres offerings lack the TimescaleDB TSL features [20][21]. Free tiers sleep or expire, so they are unsuitable for an alerting system [35]. Railway's usage-based bill is harder to predict [37]. Region choice is narrower (Railway: Amsterdam is the EU option [38]).

**Hyperscaler containers (Cloud Run, Azure Container Apps, AWS)**
- *For:* most recognisable on a CV. Mature IAM, secrets, logging and managed schedulers. Milan regions are the closest to Tunisia among the sources consulted [29][41][42]. Can scale to zero for the dashboard (no charge at zero replicas on Azure [43]), while keeping one warm instance for ingestion and detection.
- *Against:* always-on compute costs several times more than a VM at this size (≈ $44–47 compute-only, §3.2). Managed Postgres with TimescaleDB TSL features is not offered on RDS or Azure [18][19]. More moving parts to learn and to explain. The Azure Retail Prices API also lists an "Environment Management Hour" meter at $0.10/hour, effective 2026-11-01 [42]. The billing documentation (last updated March 2026) only describes management charges for Dedicated profiles, private endpoints and planned maintenance [43]. Whether the new meter applies to a consumption-only environment was **not verified**.

**Background jobs and schedulers (cross-cutting)**
- An in-process scheduler such as APScheduler cannot safely share a job store across several worker processes. Its FAQ answers "You can't" and recommends running the scheduler in one dedicated process [44]. So the scheduler should be its own process whatever the host.
- Celery's stable brokers are RabbitMQ, Redis and SQS [45]. Adopting it means adding a broker, which a Postgres-only design avoids.
- Postgres-native scheduling (`pg_cron`) exists on Azure Flexible Server [18] and in the RDS extension list [19], but not on Render [20].
- Platform cron is available on Render [34] and Railway [39], and on Azure as Container Apps jobs [43].

#### 3.4 Tunisian personal-data law and hosting abroad

Sources: the text of Loi organique n° 2004-63 du 27 juillet 2004, as published by the Institut National de la Statistique [46]. The INPDP website (`www.inpdp.nat.tn`) could not be reached on the access date (DNS resolution failure), so INPDP procedures and forms were **not verified**.

What the law says, paraphrased from [46]:

- **Scope.** Personal data is any information that identifies a natural person directly or indirectly (Art. 4). The law covers automated and manual processing by natural and legal persons (Art. 2).
- **Prior declaration.** Every processing operation needs a prior declaration to the INPDP. Silence for one month counts as acceptance (Art. 7).
- **Controller and processor conditions.** The controller, or the legal representative of a legal-person controller, and their agents must be of Tunisian nationality, resident in Tunisia, and without a criminal record. The same conditions apply to the processor (*sous-traitant*) and its agents (Art. 22). How this applies to a foreign cloud provider acting as a processor is a question for legal counsel or the INPDP. It is flagged here, not resolved.
- **Security.** The controller must take the necessary precautions against unauthorised access, alteration and disclosure (Art. 18). These include access control, after-the-fact audit of who entered which data and when, protection in transit, and secured backups (Art. 19).
- **Transfers abroad.**
  - Art. 50: transfer is prohibited in all cases where it could harm public security or Tunisia's vital interests.
  - Art. 51: transfer is allowed only if the destination country ensures an *adequate* level of protection. Adequacy is judged on the nature of the data, the purposes, the duration of processing, the destination country and the security precautions taken.
  - Art. 52: INPDP **authorisation is mandatory in all cases** for a transfer abroad. The INPDP must rule within one month.
- **Penalties.**
  - Transferring personal data abroad without INPDP authorisation: one year's imprisonment and a 5,000-dinar fine (Art. 90).
  - Breaching Art. 50: two to five years and 5,000–50,000 dinars (Art. 86).
- **International context.** The Tunisian Parliament ratified Council of Europe Convention 108 and its Additional Protocol (ETS 181) on 16 May 2017 [47]. Access Now is a secondary source. The Council of Europe treaty pages returned HTTP 403 to automated access, so the entry-into-force date and the status of the modernised Convention 108+ were **not verified** against the primary source.

What this means for the data in this system:

| Data | Personal data under Art. 4? | Effect of foreign hosting |
|---|---|---|
| Readings from cage sensors and public sources | Not on their face; they describe water at a place, not a person | No transfer issue on their own |
| Investigations, evidence, verdicts | Generally no, unless they embed manager identity or messages | Depends on content |
| Farm manager name, WhatsApp number | Yes | Hosting abroad is a transfer: Art. 51 adequacy plus Art. 52 authorisation |
| WhatsApp messages and Liaison conversations | Yes | Same, and the same applies to any LLM API or tracing SaaS that receives them (§4) |

None of the hosting providers' region lists consulted includes a Tunisian location [31][38][41]. So **every option in §3.2 is "hosting abroad"** for personal data. The legal question does not separate the providers from one another. It separates designs: how much personal data leaves Tunisia, and where it goes.

### 4. Observability and evaluation

#### 4.1 Comparison

| Criterion | LangSmith | Langfuse | Arize Phoenix | Plain OpenTelemetry (collector + generic backend) |
|---|---|---|---|---|
| Licence | Proprietary SaaS | MIT, except `ee/` folders [54] | Elastic License 2.0: no offering as a hosted/managed service to third parties [57][60] | Apache-2 specs and SDKs (not re-verified here) |
| Self-hosting | Enterprise plan only [48] | Free OSS; web + worker + Postgres + ClickHouse + Redis/Valkey + S3 [52]; compose guide recommends ≥ 4 cores, 16 GiB, 100 GiB and says it is not for production [53] | Free, "no feature limitations" [58]; SQLite by default or PostgreSQL [59] | Yes |
| Cloud pricing | Developer $0 (5k base traces/month, 1 seat); Plus $39/seat/month (10k traces); base retention 14 days, extended 180 days [48] | Hobby free (50k units, 30 days); Core $29 (100k, 90 days); Pro $199 (3 years); overage $8 per 100k [51] | Not researched | — |
| Data regions (cloud) | US or EU [48] | US, EU or Japan [51] | — | — |
| OpenTelemetry ingest | Yes, OTLP at `<api>/otel` [49] | Yes, OTLP/HTTP at `/api/public/otel`; Python SDK is built on OTel [55] | Built on OpenTelemetry, OpenInference instrumentation [57] | Native |
| Offline evaluation | Datasets → experiments; human, code, LLM-as-judge, pairwise evaluators [50] | Datasets and experiments via UI/SDK/OTel; can fail CI on regression [56] | Versioned datasets, experiments, LLM-based evals [57] | Not provided |
| Online evaluation | Online evaluators on production traces, with sampling and alerting [50] | LLM-as-a-judge on live traces, annotation queues, score analytics [56] | Evals on traces (detail not researched) | Not provided |
| Ownership | LangChain | Part of ClickHouse since January 2026 [54] | Arize AI | Vendor-neutral |

**OpenTelemetry GenAI semantic conventions.** These have moved to a dedicated repository [61][63]. The agent-span document defines `create_agent`, `invoke_agent` and `plan` operations, and is marked **Status: Development** [62]. Instrumenting with OTel keeps the trace data portable between the backends above, but attribute names may still change.

#### 4.2 Arguments

**LangSmith**
- *For:* the most polished workflow from offline experiment to online evaluator [50]. Accepts OTel, so it is not tied to LangChain code [49]. EU data region available [48].
- *Against:* SaaS-only below Enterprise [48], so traces containing farm-manager messages leave Tunisia (§3.4). Per-seat pricing [48]. Short default retention (14 days for base traces) [48].

**Langfuse**
- *For:* open source (MIT core) and self-hostable [54]. The cloud tier has an EU region and a free Hobby plan [51]. OTel-native SDK and endpoint [55]. Full evaluation loop: datasets, experiments in CI, LLM-as-a-judge, annotation queues [56].
- *Against:* self-hosting means running ClickHouse, Redis and S3 alongside Postgres [52]. The recommended VM (4 cores, 16 GiB) [53] is larger than the whole reference application deployment in §3.2. The cloud tier is again a transfer abroad. Ownership changed in January 2026 [54], so the long-term roadmap is less certain.

**Arize Phoenix**
- *For:* free and feature-complete to self-host [58]. Runs on SQLite or Postgres [59], so it can share the project's Postgres and stay small. Built on OTel/OpenInference [57]. Includes datasets, experiments and evals [57].
- *Against:* ELv2 is source-available, not open source. It forbids offering Phoenix to third parties as a managed service [60]. That is irrelevant to internal use, but worth stating in an interview. Online-evaluation depth was not researched as closely as for the other two.

**Plain OpenTelemetry to a generic backend**
- *For:* vendor-neutral. The same pipeline can carry API and infrastructure traces.
- *Against:* no datasets, experiments or LLM-judge workflow. The GenAI conventions are still at Development status [62].

## Implications for this project

These are inputs to the decision in #14, not the decision itself.

1. **Language alignment drives the API choice.** If the agent framework chosen in #13 is Python, the real choice is between FastAPI and Litestar. Express would add a second backend runtime, and serverless fits badly with the long-lived streams to the dashboard and twin [12][13]. FastAPI's advantage is familiarity and native SSE [2]. Litestar's advantage is built-in multi-process pub/sub [7]. If FastAPI is chosen, the decision should name the fan-out mechanism, for example Postgres `LISTEN/NOTIFY` [24] or Redis, because the docs' in-memory pattern is single-process only [3].
2. **SSE versus WebSocket is a separate decision from the framework.** The dashboard and twin mostly *receive* events. SSE covers that and has resume built in [2]. WebSockets are only needed if the twin must send interactive messages back on the same channel.
3. **Storage choice and hosting choice are coupled.** Wanting TimescaleDB's compression, continuous aggregates and retention policies [15][16] means self-hosting Postgres (a VM) or paying Tiger Cloud (from $30/month [17]). Wanting cheap managed Postgres means plain PostgreSQL or Apache-2 TimescaleDB [18][20], with partitioning and rollups in your own code [22]. At the illustrative MVP volume (≈ 31.5 M readings a year), plain PostgreSQL is a defensible start. That is not benchmarked, and should be checked against the signal list from #12.
4. **One database or two.** Postgres-family options keep readings and the verdict/evidence graph in one transactional store. DynamoDB or InfluxDB would need a second store for the relational data [25][27].
5. **Satellite tiles go to object storage.** If the browser fetches tiles directly, free-egress storage (R2 [30], Railway [37]) avoids per-GB egress charges.
6. **Always-on is the cost driver.** The scheduler, ingestion and detection never sleep. Free or sleeping tiers are out [35]. VM or PaaS pricing (≈ €17–$35/month) beats always-on serverless containers (≈ $44–47/month compute-only) at this scale [32][34][41][42]. The scheduler should run as a single dedicated process [44].
7. **Tunisian law is a design constraint, not a provider filter.** No option researched hosts in Tunisia, so storing managers' names, numbers and messages abroad needs an INPDP declaration (Art. 7) and transfer authorisation (Art. 52), with an adequacy assessment (Art. 51) [46]. The same applies to the LLM provider and any SaaS tracing tool that receives conversation text. Options to weigh in #14:
   - minimise and pseudonymise personal data in traces;
   - keep the manager directory separate from the time-series store;
   - prefer self-hosted tracing (Phoenix or Langfuse) if traces include messages;
   - for an MVP on simulated data with no real managers, record the constraint and defer the authorisation.

   Art. 22's nationality and residence conditions for processors should be raised with counsel before any real deployment.
8. **Observability choice follows from points 7 and 3.** Self-hosting cost differs by an order of magnitude between Phoenix (SQLite/Postgres [59]) and Langfuse (ClickHouse stack, 16 GiB recommended [53]). LangSmith is the SaaS-only option below Enterprise [48]. Instrumenting with OpenTelemetry keeps a later switch possible [49][55][57], with the caveat that the GenAI conventions are still at Development status [62].

### Not verified

- INPDP website (`www.inpdp.nat.tn`): DNS resolution failed on the access date, so current procedures, forms and any adequacy lists were not checked.
- Council of Europe treaty pages for Convention 108/108+ returned HTTP 403. Tunisia's ratification is cited from a secondary source [47].
- Cloud Run rates for Milan specifically. The figures in §3.2 are the default region rates shown on the pricing page [41].
- Whether Azure's "Environment Management Hour" meter [42] applies to consumption-only environments.
- Hetzner plan availability (the page showed "currently unavailable" on create buttons) [32].
- S3 request and egress prices for Milan were not extracted from the price list [29].
- TimescaleDB availability on Lightsail managed databases and on Cloud SQL.
- No benchmarks were run. Performance statements are the vendors' own or are not made.

## Sources

1. FastAPI — Features. https://fastapi.tiangolo.com/features/
2. FastAPI — Server-Sent Events (SSE). https://fastapi.tiangolo.com/tutorial/server-sent-events/
3. FastAPI — WebSockets. https://fastapi.tiangolo.com/advanced/websockets/
4. PyPI — fastapi (version, licence, maintainers). https://pypi.org/project/fastapi/
5. Litestar — documentation home. https://docs.litestar.dev/latest/
6. Litestar — Responses (Server-Sent Events). https://docs.litestar.dev/latest/usage/responses.html
7. Litestar — Channels. https://docs.litestar.dev/latest/usage/channels.html
8. Django Ninja — home. https://django-ninja.dev/
9. Django Channels — Introduction. https://channels.readthedocs.io/en/latest/introduction.html
10. Express — home. https://expressjs.com/
11. Express — "Introducing Express v5" (2024-10-15). https://expressjs.com/en/blog/2024-10-15-v5-release
12. AWS Lambda — Quotas. https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
13. Amazon API Gateway — Quotas for WebSocket APIs. https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-execution-service-websocket-limits-table.html
14. Tiger Data — Hypertables. https://www.tigerdata.com/docs/use-timescale/latest/hypertables
15. Tiger Data — TimescaleDB editions. https://www.tigerdata.com/docs/about/latest/timescaledb-editions
16. Tiger Data — About continuous aggregates. https://www.tigerdata.com/docs/use-timescale/latest/continuous-aggregates/about-continuous-aggregates
17. Tiger Data — Pricing. https://www.tigerdata.com/pricing
18. Microsoft Learn — Extension considerations, Azure Database for PostgreSQL flexible server. https://learn.microsoft.com/en-us/azure/postgresql/extensions/concepts-extensions-considerations
19. AWS — Extension versions for Amazon RDS for PostgreSQL. https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html
20. Render — Supported PostgreSQL extensions. https://render.com/docs/postgresql-extensions
21. Fly.io — Managed Postgres. https://docs.fly.io/mpg/
22. PostgreSQL 19 — Table partitioning. https://www.postgresql.org/docs/current/ddl-partitioning.html
23. PostgreSQL 19 — BRIN indexes. https://www.postgresql.org/docs/current/brin.html
24. PostgreSQL 19 — NOTIFY. https://www.postgresql.org/docs/current/sql-notify.html
25. Amazon DynamoDB — Constraints. https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html
26. Amazon DynamoDB — On-demand pricing. https://aws.amazon.com/dynamodb/pricing/on-demand/
27. InfluxData — InfluxDB 3 Core documentation. https://docs.influxdata.com/influxdb3/core/
28. InfluxData — influxdb repository (licence). https://github.com/influxdata/influxdb
29. AWS Price List API — Amazon S3, eu-south-1 (publication date 2026-11-29). https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/eu-south-1/index.json
30. Cloudflare — R2 pricing. https://developers.cloudflare.com/r2/pricing/
31. Hetzner — Cloud. https://www.hetzner.com/cloud/
32. Hetzner — Regular Performance cloud servers. https://www.hetzner.com/cloud/regular-performance
33. Hetzner Docs — Servers overview (Primary IP price). https://docs.hetzner.com/cloud/servers/overview/
34. Render — Pricing. https://render.com/pricing
35. Render — Deploy for free. https://render.com/docs/free
36. Fly.io — Pricing. https://docs.fly.io/about/pricing
37. Railway — Pricing. https://railway.com/pricing
38. Railway — Deployment regions. https://docs.railway.com/reference/deployment-regions
39. Railway — Cron jobs. https://docs.railway.com/reference/cron-jobs
40. Amazon Lightsail — Pricing. https://aws.amazon.com/lightsail/pricing/
41. Google Cloud — Cloud Run pricing. https://cloud.google.com/run/pricing
42. Azure Retail Prices API — Azure Container Apps, Italy North. https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Azure%20Container%20Apps%27%20and%20armRegionName%20eq%20%27italynorth%27
43. Microsoft Learn — Billing in Azure Container Apps. https://learn.microsoft.com/en-us/azure/container-apps/billing
44. APScheduler 3.x — Frequently Asked Questions. https://apscheduler.readthedocs.io/en/3.x/faq.html
45. Celery — Backends and brokers. https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/index.html
46. Loi organique n° 2004-63 du 27 juillet 2004 portant sur la protection des données à caractère personnel (French text, Institut National de la Statistique). https://www.ins.tn/sites/default/files/2020-04/Loi%2063-2004%20Fr.pdf
47. Access Now — "Tunisia ratifies Convention 108" (2017-05-17; secondary source). https://www.accessnow.org/tunisia-ratifies-convention-108-affirms-commitment-protection-personal-data/
48. LangChain — LangSmith pricing. https://www.langchain.com/pricing
49. LangSmith — Trace with OpenTelemetry. https://docs.langchain.com/langsmith/trace-with-opentelemetry
50. LangSmith — Evaluation. https://docs.langchain.com/langsmith/evaluation
51. Langfuse — Pricing. https://langfuse.com/pricing
52. Langfuse — Self-hosting. https://langfuse.com/self-hosting
53. Langfuse — Docker Compose deployment. https://langfuse.com/self-hosting/deployment/docker-compose
54. Langfuse — repository README (licence, ownership). https://github.com/langfuse/langfuse
55. Langfuse — OpenTelemetry: get started. https://langfuse.com/docs/opentelemetry/get-started
56. Langfuse — Evaluation overview. https://langfuse.com/docs/evaluation/overview
57. Arize Phoenix — repository README. https://github.com/Arize-ai/phoenix
58. Arize Phoenix — Self-hosting. https://arize.com/docs/phoenix/self-hosting
59. Arize Phoenix — Self-hosting configuration. https://arize.com/docs/phoenix/self-hosting/configuration
60. Elastic — Elastic License 2.0. https://www.elastic.co/licensing/elastic-license
61. OpenTelemetry — Semantic conventions for generative AI systems. https://opentelemetry.io/docs/specs/semconv/gen-ai/
62. OpenTelemetry — GenAI agent and framework spans (status: Development). https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md
63. OpenTelemetry — semantic-conventions-genai repository. https://github.com/open-telemetry/semantic-conventions-genai
