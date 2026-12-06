# 0011. Live events reach browsers over SSE, from an events table

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

The dashboard and the **Digital twin** (see [`CONTEXT.md`](../../CONTEXT.md)) show the bay as it changes: new readings, anomalies, investigations starting and ending, verdicts and alerts. Two facts shape how those events travel:

- **Almost all traffic goes one way, from server to browser.** The browser sends only a few commands, such as "start a fresh check" or "play back scenario run X".
- **Different processes record and serve events.** The worker records a verdict ([ADR 0016](0016-worker-runs-schedules-and-a-postgres-queue.md)), but the API process holds the browsers' connections ([ADR 0010](0010-fastapi-serves-the-api.md)).

A twin left open all night must survive dropped connections without missing a verdict.

## Options considered

**Transport to the browser**

1. **Server-Sent Events (SSE), with commands as ordinary POST requests.**
   - SSE is one long HTTP response that the server keeps writing to.
   - The browser's `EventSource` reconnects by itself and sends the last event id it saw (`Last-Event-ID`). FastAPI supports this natively.
   - It passes through ordinary proxies and CDNs as plain HTTP.
2. **WebSocket.** A two-way channel. Nothing here needs two-way traffic. Reconnection, resume and missed-event replay would be our own code. Proxies need upgrade handling.
3. **Polling.** Simplest, but it adds up to the polling interval of delay and constant load. The twin would move in jumps.

**Fan-out from the worker to the API**

4. **An append-only `events` table plus `LISTEN/NOTIFY`.** The worker writes the event row in the same transaction as the verdict. The commit fires a `NOTIFY` carrying only the row id. The API, which listens, reads the row and writes it to every open stream.
5. **Redis pub/sub.** A common pattern and fast, but one more service to run on a small VM. Plain pub/sub loses events for a disconnected listener, unless Redis Streams are used.
6. **In-memory broadcast.** Works only inside a single process. The FastAPI docs say so themselves.
7. **The API polls the events table.** No extra mechanism, but up to a second of delay and a query every second, forever.

## Decision

Options 1 and 4: **SSE to the browser, fed by an events table and `LISTEN/NOTIFY`.**

- **One event, one row.** Each event is a row in `events` with a monotonically increasing id, its run (live or a scenario run; [ADR 0017](0017-scenario-runs-are-isolated-from-live.md)), a type and a Pydantic-validated payload.
- **Same transaction as the change.** An event exists only if the verdict, alert or reading it announces was committed, and vice versa.
- **NOTIFY carries the id only,** well under Postgres's 8,000-byte payload limit. The row is the truth.
- **The SSE event id is the row id.** A reconnecting browser sends `Last-Event-ID`, and the API replays every later row for that run before switching to live. Old events are pruned by a retention policy.
- **Commands are POST requests** on ordinary endpoints. They are validated and recorded like any other change.
- **The browser connects to the API directly,** never through the frontend host, whose functions cut streams after 300 s ([ADR 0015](0015-one-vm-with-docker-compose.md)).

## Consequences

- No event is lost when a browser disconnects or the API restarts. Gaps are replayed from the table.
- No broker to run. The fan-out is about fifty lines and one listening connection. It needs a direct Postgres connection, not a transaction pooler, which is why a pooled managed Postgres would not do.
- The events table doubles as an audit trail of what the twin showed. Playback of a recorded scenario run is a read of the same rows at their original pace ([ADR 0017](0017-scenario-runs-are-isolated-from-live.md)).
- If the twin ever needs fast two-way control, a WebSocket can be added beside the stream without changing the events table.

## In brief

The browser mostly listens, so SSE, which reconnects and resumes on its own, fits better than a WebSocket. Every event is a database row written with the change it announces. Postgres `NOTIFY` wakes the API, and the row id doubles as the SSE id, so a twin that reconnects at dawn catches up on the night's verdicts without a message broker.
