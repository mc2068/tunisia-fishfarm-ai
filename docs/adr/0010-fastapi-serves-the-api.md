# 0010. FastAPI serves the API

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

The agents and the API are a Python service, separate from the Next.js frontend (map notes; [ADR 0008](0008-langgraph-investigation-orchestration.md) runs investigations in LangGraph). The API has to:

- serve the dashboard and the digital twin: verdicts, evidence, readings and curves;
- stream live events to both ([ADR 0011](0011-live-events-over-sse-from-an-events-table.md));
- accept a few commands, such as starting a fresh check or playing back a scenario run;
- receive WhatsApp webhooks for the liaison ([ADR 0009](0009-intent-routed-liaison.md));
- validate everything against typed schemas, because Evidence and Verdict are strict contracts ([ADR 0003](0003-specialists-share-one-evidence-contract.md)).

The research compared five options ([serving-storage-hosting.md §1](../research/serving-storage-hosting.md)). The project prefers FDE-curriculum tools only when a comparison is close.

## Options considered

1. **FastAPI.**
   - For:
     - Pydantic models are the single schema for request validation, the generated OpenAPI document and the payload of each streamed event;
     - native Server-Sent Events since 0.135.0, with keep-alive pings and `Last-Event-ID` resume;
     - the most widely used Python API framework, with plentiful examples alongside LangGraph and the model SDKs.
   - Against:
     - the docs' broadcast example works in a single process only, so fan-out across processes is our own code;
     - PyPI lists one maintainer.
2. **Litestar.**
   - For:
     - a built-in `channels` pub/sub layer with Redis and Postgres backends, so fan-out across processes comes ready-made;
     - more validation backends, including msgspec;
     - a team of maintainers.
   - Against: a smaller ecosystem, and less recognised by reviewers and employers.
   - **Close to FastAPI.** Its one real advantage, fan-out, is about fifty lines over Postgres `LISTEN/NOTIFY` ([ADR 0011](0011-live-events-over-sse-from-an-events-table.md)).
3. **Django Ninja.** It brings a free admin site, but WebSockets and long-lived streams need Django Channels, a second programming model. The ORM also fits hypertable queries less naturally.
4. **Node / Express.** One language with the frontend, but a second backend runtime next to a Python agent stack. Validation, OpenAPI and streaming all come from extra packages.
5. **Serverless functions.** They scale to zero, but this system is always on. API Gateway WebSockets close after 10 idle minutes and 2 hours at most, so a twin left open overnight would drop. Investigations can run for 5 minutes.

## Decision

**FastAPI.** FastAPI and Litestar are tied on what this system needs: async, typed validation, OpenAPI and native SSE. FastAPI wins the tie on the FDE-curriculum preference and its larger ecosystem. Litestar's ready-made fan-out does not tip the balance, because the fan-out is small, explicit code over the database we already have.

- **One API process** serves REST, the SSE streams and the WhatsApp webhook. It never runs investigations; it hands them to the worker ([ADR 0016](0016-worker-runs-schedules-and-a-postgres-queue.md)).
- **The Pydantic models are the contract** for Evidence, Verdict and the event payloads. The frontend's TypeScript types are generated from the OpenAPI document.
- **Same code in both profiles.** The free prototype and the paid target run the same container ([ADR 0015](0015-one-vm-with-docker-compose.md)).

## Consequences

- One schema language runs from the agent's structured output to the browser's types, so a contract change is caught at build time.
- Cross-process fan-out is the project's own code and must be tested: an event recorded by the worker must reach every connected browser.
- Authentication, rate limiting and versioning are not decided here. They stay under *Not yet specified* on the map.

## In brief

FastAPI and Litestar were equally capable. FastAPI won on the curriculum preference and its ecosystem, and Litestar's built-in pub/sub was not worth the trade, because Postgres already gives us the fan-out in a few lines. Django, Express and serverless each lost on a concrete need: streaming, a single runtime, and always-on work.
