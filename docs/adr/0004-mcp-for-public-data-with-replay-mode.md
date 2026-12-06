# 0004. MCP servers for public data, with a scenario-replay mode

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose the LLM provider and agent framework](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13)

## Context

Specialists and the liaison read data through tools. The data comes from two places:

- **External public sources**, chosen in [#12](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12):
  - Copernicus Marine: physics `006_013`, biogeochemistry `006_014`, SST `010_004`, ocean colour `009_205`;
  - Open-Meteo: marine and weather;
  - official notices, which scenarios inject in the MVP.
- **The project's own data and calculations:**
  - cage readings and farm history in the project database;
  - deterministic calculations: O₂ saturation, rate of change, threshold checks and unit conversion.

Two other requirements apply:

- [#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) requires that **evaluation never calls live APIs**. Every scenario replays frozen public data for a real date. The same scenarios drive the bake-off and the digital twin.
- The Model Context Protocol (MCP) is a vendor-neutral standard under the Linux Foundation (spec revision 2026-07-28). Every framework reviewed supports it, and so do both the OpenAI Responses API and the Claude Messages API ([llm-and-agent-framework.md §4](../research/llm-and-agent-framework.md)). Earth-Agent exposes earth-observation products as MCP tools with typed inputs and outputs ([papers-agentic.md §4.1](../research/papers-agentic.md)).

## Options considered

1. **Everything over MCP**, including the database and the calculations. One uniform mechanism, but every in-process call gains a network hop, a process boundary and serialisation, and the in-process tools gain no reuse from it.
2. **Plain typed Python tools everywhere.** This is the simplest option. But there is no protocol boundary between "the agent" and "where the data comes from". Live and frozen data would be swapped by code branches or test doubles inside the tools. Sharing tools between specialists and the liaison would mean importing Python, and no other MCP host could use them.
3. **Provider-hosted MCP.** The OpenAI Responses API (or Anthropic's MCP connector) would call the servers from the provider's cloud. That needs public endpoints for the servers. It also moves tool traffic out of the application's control and outside the tracing and pseudonymisation boundary ([ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md)). And the tool path becomes specific to one provider, which works against the cross-vendor fallback ([ADR 0007](0007-provider-fallback-and-fallback-verdict.md)).
4. **Hybrid.** Each external public-data family is an MCP server called by the application's own MCP client. The project's own data and the calculations stay plain typed tools in the same process.

## Decision

Option 4. There are three read-only MCP servers:

| Server | Tools cover |
|---|---|
| `copernicus-marine` | Physics, biogeochemistry, SST and heatwave anomaly, ocean colour, for the fixed bay cells |
| `open-meteo` | Marine (waves, swell) and weather (wind, rain, air temperature) |
| `official-notices` | INM storm warnings and ministry bloom and fishing-ban notices for the bay |

- **Two modes, one schema.** Each server runs in **live** mode, calling the public API, or **scenario-replay** mode, serving a scenario's frozen bundle. The tool names and schemas are identical in both modes. The mode is set by configuration when the investigation starts, never by the agent.
- **Typed, narrow tools.** Fixed bay polygons, fixed products and fixed time-window shapes. No tool accepts free-form code or arbitrary queries.
- **The application is the MCP client.** The model sees the tools as ordinary function tools. The provider never reaches the servers.
- **Plain tools stay plain.** Cage readings, farm history and the deterministic calculations are typed in-process functions.
- **Transport is Streamable HTTP.** [#14](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14) decides whether the servers are mounted in the API process or deployed separately.

## Consequences

- Evaluation, the bake-off, the digital twin and live operation run the same agent code against the same tool schemas. Only the server mode differs. A scenario run cannot reach a live API by accident.
- The public-data tools can be tested on their own, and other MCP hosts (for example a desktop client used to explore the data) can use them.
- Changing a tool schema is a protocol change. Both modes must change together, and frozen scenario bundles may need re-recording.
- The servers are written and operated by the project, so their tool descriptions are trusted. The MCP specification's warning about untrusted tool descriptions applies only if a third-party server is ever added.
- Up to three more processes to run, unless #14 mounts them in-process.

## In brief

MCP is used where it buys something: a protocol seam between the agent and the external data, so frozen scenario data can replace the live APIs without the agent noticing. In-process data and calculations stay plain functions, because a network hop there buys nothing. The application, not the model provider, is the MCP client, so tool traffic stays inside our privacy and tracing boundary and works with any vendor.
