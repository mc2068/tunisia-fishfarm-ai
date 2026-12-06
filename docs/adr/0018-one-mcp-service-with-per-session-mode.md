# 0018. One MCP service hosts the three data servers, with the mode chosen per session

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

[ADR 0004](0004-mcp-for-public-data-with-replay-mode.md) defines three read-only MCP servers: `copernicus-marine`, `open-meteo` and `official-notices`.

- Each has a **live** mode and a **scenario-replay** mode with identical tool schemas.
- The application is the MCP client, and the transport is Streamable HTTP.
- ADR 0004 left open whether the servers run inside the API process or are deployed separately.

[ADR 0017](0017-scenario-runs-are-isolated-from-live.md) adds a constraint: live operation and **Scenario runs** happen at the same time on the same deployment. So the mode cannot be one global setting per server. It has to follow the run each investigation belongs to. ADR 0004 also requires that the mode be "set by configuration when the investigation starts, never by the agent".

The backend is one small VM ([ADR 0015](0015-one-vm-with-docker-compose.md)).

## Options considered

1. **One `mcp` service hosting all three servers.**
   - A separate container serves the three servers over Streamable HTTP, each on its own path.
   - When a specialist opens an MCP session, the application's client passes the run in a session header. The live run selects live mode; a scenario run selects replay of that scenario's bundle.
   - The model never sees the header or the mode.
2. **Mounted inside the worker process.** One less container, and calls stay in memory. But a crash, hang or memory leak in a data server, for example while parsing a large NetCDF file, takes the investigation runner down with it. The protocol boundary of ADR 0004 becomes notional, and the servers cannot be used by another MCP host.
3. **Three containers, one per server.** The cleanest isolation, but three times the memory, configuration and deployment on a small VM, for no measured gain.
4. **stdio subprocesses started by the client.** Common for desktop MCP hosts. But it means a process per session or per worker, and it gives up the Streamable HTTP transport chosen in ADR 0004.
5. **Two deployments per server, one live and one replay.** Mode is fixed per process. But it cannot hold every scenario's bundle at once without a per-session choice anyway, and it doubles the services.

## Decision

**Option 1.**

- **One `mcp` container** runs the three servers in one process, each on its own path, over Streamable HTTP on the internal Compose network only. It is not exposed publicly.
- **The mode is per session.** The application's MCP client opens each session with the run id.
  - The server resolves it to **live**, or to **replay** of the scenario bundle in R2 ([ADR 0014](0014-binary-files-in-cloudflare-r2.md)), cached locally by checksum.
  - A session's mode never changes. A replay session cannot call a live API, and a test asserts this.
- **Same image in both profiles.** Live mode reads the providers' credentials, such as the Copernicus Marine login, from the environment.
- **Plain tools stay in-process,** as ADR 0004 decided. These are cage readings, farm history and the deterministic calculations.

## Consequences

- The data servers fail, restart and scale apart from the worker and the API, and can be tested and used by other MCP hosts on their own.
- Scenario runs and live operation can call the same server at the same moment with different data, which is what [#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) and ADR 0017 need.
- The run header is a trusted input from the application, so the service accepts connections only from the internal network.
- One more container, about a hundred megabytes of memory on a 12 GB VM.

## In brief

The three data servers share one container, apart from the worker, so a bad satellite file can't crash an investigation. They don't each get a container either, which would waste a small VM. Because live monitoring and scenario runs happen together, the application tells the server, per session, which run it is for. Live runs get live APIs, scenario runs get their frozen bundle, and the agent can't tell or choose.
