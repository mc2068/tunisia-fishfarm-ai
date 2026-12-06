# 0015. One VM with Docker Compose: free prototype on Oracle, paid target on any VM, frontend on Vercel

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

The owner set the framing for every stack choice in this ticket:

- **Target.** The code is written as if every service were paid.
- **Free prototype.** A public deployment runs the same code on free tiers, so the project can be shown at no cost. Moving to paid services is a configuration change, made only if someone takes the project further.

The backend never sleeps:

- simulated readings arrive every minute;
- public data is fetched hourly and daily;
- anomaly rules run on each batch;
- investigations take up to 5 minutes;
- a *warn* at 03:00 must escalate on time ([#11](https://github.com/mc2068/tunisia-fishfarm-ai/issues/11)).

So any host that sleeps, pauses or expires cannot run the prototype.

The backend's processes are:

- the API ([ADR 0010](0010-fastapi-serves-the-api.md));
- the worker ([ADR 0016](0016-worker-runs-schedules-and-a-postgres-queue.md));
- the MCP service ([ADR 0018](0018-one-mcp-service-with-per-session-mode.md));
- PostgreSQL with TimescaleDB, self-hosted ([ADR 0012](0012-postgres-with-timescaledb-as-the-single-database.md));
- a TLS-terminating reverse proxy.

The frontend is Next.js with React Three Fiber.

The facts are in [serving-storage-hosting.md §3](../research/serving-storage-hosting.md) for paid options and [free-tiers-hosting-and-models.md](../research/free-tiers-hosting-and-models.md) for free ones. No option has a Tunisian region. That separates designs, not providers ([ADR 0013](0013-personal-data-in-a-separate-contact-directory.md)).

## Options considered

**Backend**

1. **One VM running Docker Compose.**
   - Prototype: Oracle Cloud Always Free, Ampere A1 with 2 OCPU, 12 GB RAM and 200 GB disk, in an EU home region close to Tunisia (Milan or Marseille).
   - Target: the same Compose file on a paid VM, for example Hetzner CPX22 at about €17–20 a month.
   - For:
     - the only free option that stays on;
     - self-hosting is what makes the TimescaleDB licence free;
     - one file describes the whole backend;
     - the target differs only in where it runs.
   - Against:
     - we own patching, TLS, backups and recovery, and the VM is a single point of failure;
     - Oracle may reclaim an Always Free instance that stays under 20 % CPU, network and memory for 7 days;
     - free A1 capacity is sometimes unavailable in a region;
     - sign-up needs a card.
2. **A free PaaS with free managed Postgres** (Render, Koyeb or Railway, plus Neon or Supabase). Git-push deploys and managed TLS. But every free service sleeps after 5–60 minutes, so nothing would watch the bay at night. Render's free Postgres is deleted after 30 days. Neon scales to zero and cannot carry `LISTEN` through its pooler.
3. **A hyperscaler's free offer.** The best-known names on a CV, but the AWS free plan closes the account after 6 months or when its credits run out. Google's free e2-micro is US-only with 1 GB RAM. Always-on containers on Cloud Run or Azure Container Apps cost about $45 a month for compute alone in the paid target.
4. **Local only, with a recorded video.** Free and simple, but there is no live link to share and nothing runs at night.

**Frontend**

5. **Vercel Hobby.** Free for personal and non-commercial projects, which a portfolio prototype is. A global CDN for the heavy 3D assets and git-push previews. Its functions stop streams after 300 s, so live events must not pass through it.
6. **The same VM.** One origin and no cross-origin setup, but it uses the VM's memory and has no CDN for 3D assets.

## Decision

**Options 1 and 5.**

- **Compose services:** `proxy` (Caddy, automatic TLS), `api`, `worker`, `mcp`, and `db` (PostgreSQL with TimescaleDB). They share one Compose file, with environment variables per profile.
- **Prototype profile:**
  - an Oracle Always Free A1 VM in an EU home region near Tunisia;
  - the account upgraded to Pay-As-You-Go with a $1 budget alert, so Always Free resources stay free. Oracle points to this upgrade for capacity, and it may also lower reclamation risk (not verified);
  - the free tiers of R2, LangSmith, Healthchecks.io and the model APIs ([ADR 0019](0019-free-model-profile-for-the-prototype.md)).
- **Target profile:** the same Compose file on a paid VM sized from measured load, with the paid tiers of the same services and the paid providers of [ADR 0006](0006-provisional-llm-provider-per-role.md).
- **Frontend:** Next.js on Vercel (Hobby for the prototype, Pro for the target). The browser opens its SSE stream directly to the API's public hostname, with CORS limited to the frontend's origins ([ADR 0011](0011-live-events-over-sse-from-an-events-table.md)).
- **Backups and recovery:**
  - a nightly `pg_dump` from the worker to R2 ([ADR 0014](0014-binary-files-in-cloudflare-r2.md)), with rotation;
  - a written restore runbook: new VM, Compose up, restore the dump.
  - The restore is rehearsed once before the prototype is shared.
- **Not done:** keeping the VM busy artificially to avoid reclamation. That would work against the provider's terms; the backups and the restore runbook are the answer to reclamation.

## Consequences

- The prototype costs nothing, and the target is a configuration change: a bigger VM and paid keys, not a re-architecture.
- Operations are ours: OS updates, Compose upgrades, certificate renewal (automated by Caddy), disk alerts and the restore drill. The heartbeats in [ADR 0022](0022-online-monitoring-code-metrics-and-heartbeats.md) report a dead VM.
- A single VM means one outage stops everything. That is accepted for a prototype. The target can add a second VM or a managed database when a real farm depends on it.
- The data is stored abroad (EU). Only the owner's own contact data is personal in the prototype ([ADR 0013](0013-personal-data-in-a-separate-contact-directory.md)).
- Vercel Hobby forbids commercial use. If the project becomes commercial, the frontend moves to Vercel Pro or onto the VM.

## In brief

An alerting system cannot sleep, and every free platform service does. So the backend is one Docker Compose stack on Oracle's Always Free VM, the only free server that stays on. The same file runs unchanged on any paid VM. The frontend sits on Vercel's free CDN, while live events stream straight from the API. The VM's risks, reclamation and being a single machine, are met with nightly off-site backups and a rehearsed restore.
