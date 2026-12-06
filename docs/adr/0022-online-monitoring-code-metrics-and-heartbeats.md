# 0022. Online monitoring: code metrics and heartbeats

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

The system's worst failure is a silent one. Some examples:

- the scheduler stops at 01:00, no reading is checked, and an oxygen crash at 03:00 is never investigated;
- an expired Copernicus login turns every satellite specialist into *no data*;
- both model vendors are down, and every verdict becomes a **Fallback verdict** ([ADR 0007](0007-provider-fallback-and-fallback-verdict.md)).

None of these raises an error that a person would see.

[ADR 0020](0020-langsmith-tracing-with-masked-message-text.md) traces investigations. ADR 0007 already names the fallback-verdict rate as an operational metric to watch. The prototype runs on one VM at no cost ([ADR 0015](0015-one-vm-with-docker-compose.md)), so the monitor cannot live only on that VM: if the VM dies, so does any monitor running on it.

Free facts ([free-tiers-hosting-and-models.md §3](../research/free-tiers-hosting-and-models.md)):

- Healthchecks.io offers 20 free heartbeat checks.
- UptimeRobot's free plan has no heartbeat checks.
- LangSmith offers online evaluators and alerts, but an online LLM judge spends model calls continuously.

## Options considered

1. **Code metrics plus external heartbeats.** Code computes health metrics from the domain tables and traces. Each scheduled job pings an external dead-man's switch, which alerts when a ping is late. No online LLM judge in the prototype.
2. **The same, plus a sampled online LLM judge from day one.** It judges a sample of live verdicts and explanations. That gives a richer quality signal, but it uses free-tier quota that live investigations need.
3. **Traces only, inspected by hand.** Nothing alerts anyone if ingestion or the scheduler stops.

## Decision

**Option 1 in both profiles. The sampled online judge is added only in the paid target.**

- **Heartbeats (Healthchecks.io).** There is one check per periodic job ([ADR 0016](0016-worker-runs-schedules-and-a-postgres-queue.md)):
  - the minute simulator tick;
  - anomaly evaluation;
  - Open-Meteo hourly;
  - Copernicus daily;
  - the 07:00 digest;
  - the escalation sweep;
  - the nightly backup;
  - an API liveness probe.

  A late or failed ping alerts the owner by email and a push channel. The checks run outside the VM, so a dead VM is reported too.
- **Health metrics,** computed by the worker into a metrics table, shown on an operations panel of the dashboard and checked against thresholds that alert through the same channel:
  - fallback-verdict rate, and provider fallbacks per vendor ([ADR 0007](0007-provider-fallback-and-fallback-verdict.md));
  - specialist outcomes: *failed* and *no data* per specialist and per source;
  - investigation duration against the 5-minute budget, and re-dispatch rate;
  - citation-check failures in code;
  - the liaison's *ambiguous*-intent rate and unresolved pseudonym ids ([ADR 0009](0009-intent-routed-liaison.md), [ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md));
  - model calls, tokens and cost per investigation, and free-quota use per vendor ([ADR 0019](0019-free-model-profile-for-the-prototype.md));
  - data freshness per public feed: age of the newest reading.
- **Only the live run counts.** Scenario runs ([ADR 0017](0017-scenario-runs-are-isolated-from-live.md)) are reported separately and never trigger operational alerts.
- **Paid target:** a LangSmith online evaluator judges a small sample of live verdicts and explanations with the #29 rubric, using a model from another family. LangSmith alerts are added on error rate, latency and cost.

## Consequences

- A stopped scheduler, an expired credential or a dead VM is noticed within minutes, not discovered the next morning.
- Quality drift in live verdicts is not measured continuously in the prototype. It is caught by the on-demand scenario suite ([ADR 0021](0021-where-offline-evaluation-runs.md)) instead.
- Thresholds start as configuration guesses and are tuned on real runs. The fallback-verdict rate threshold is the first to tune.
- Alerts reach the owner, not a farm manager. Operational alerts and farm **Alerts** are different things and never share a channel.

## In brief

The danger is a system that stops quietly at night. So every scheduled job pings an external heartbeat that complains when a ping is missing, even if the whole VM is gone. Code-computed metrics, such as fallback verdicts, failing specialists, stale feeds and cost, show whether the agent is healthy. A continuous LLM judge of live verdicts is a paid-target feature; the free prototype relies on the scenario suite for quality.
