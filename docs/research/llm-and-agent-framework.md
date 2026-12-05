# LLM provider and agent framework

Research for [#6](https://github.com/mc2068/tunisia-fishfarm-ai/issues/6). Input to the decision ticket [#13](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13).

All facts were checked against the cited pages on **2026-12-05**. Prices are list prices in USD per million tokens (MTok), standard tier, unless stated otherwise. Model line-ups and prices in this field change every few months, so re-check the pricing pages before any figure is reused in an ADR.

## Question

Which LLM provider and which agent framework best fit an investigation agent made of a supervisor and parallel specialists — and why?

Scope (from the ticket):

- **Providers:** OpenAI, Anthropic, Mistral, and open-weight models (served locally or hosted). Compare tool-calling reliability, structured output, parallel tool calls, context length, latency, price per investigation, French and Arabic quality, data-retention and privacy terms, availability from Tunisia.
- **Frameworks:** LangGraph, LangChain agents, deepagents, OpenAI Agents SDK, Claude Agent SDK, PydanticAI, CrewAI, and plain hand-written loops. Compare control over state and branching, parallel sub-agents, persistence and human-in-the-loop, streaming, observability hooks, maturity and lock-in.
- The role of the Model Context Protocol (MCP) for exposing data sources as tools.

## Summary

- **The three hosted providers are close on the features an investigation needs.** OpenAI, Anthropic and Mistral all offer function calling, parallel tool calls, JSON-schema structured output and context windows of 256K–1M tokens. OpenAI and Anthropic both document schema-guaranteed ("strict") tool arguments; Mistral's function-calling page does not. All three default to *not* training on paid API data and keep API logs for about 30 days, with zero-data-retention (ZDR) available on approval.
- **Price differs more than capability.** For an assumed investigation of ~120K input and ~12K output tokens, a single mid-tier model costs about **$0.36** on Claude Sonnet 5.5 or GPT-6.2 Sol and about **$0.11** on Mistral Large 4; small models (Claude Haiku 5.5, GPT-6 Luna, Mistral Small 4) cost **$0.02–0.03**. A mid-tier supervisor with small-model specialists lands around **$0.05–0.15**. Cost is unlikely to be the deciding factor at MVP scale.
- **Availability from Tunisia** is explicit for OpenAI and Anthropic (both list Tunisia). Mistral publishes no country list; its commercial terms exclude only comprehensively sanctioned countries, which do not include Tunisia.
- **Open-weight models are competitive on agent benchmarks** — Qwen3.5-397B-A17B (Apache 2.0) leads the public τ²-bench board — but self-hosting a model of that size is a GPU project in its own right. Open weights matter here mainly as a **portability hedge**, reachable through hosted APIs (Mistral, Together AI and others).
- **Frameworks split into two groups.** *Orchestration frameworks* (LangGraph, PydanticAI, a hand-written loop) let the code own the investigation's control flow, state, persistence and parallelism. *Agent harnesses* (Claude Agent SDK, deepagents, CrewAI crews, LangChain `create_agent`) give a model a loop and let it decide when to delegate; the OpenAI Agents SDK supports both styles. An investigation has a fixed shape (plan → parallel specialists → weigh → verdict), which favours the first group for the supervisor, while a harness can still fit the open-ended liaison chat.
- **Serious contenders.** Providers: Anthropic and OpenAI (closest on features and price), with Mistral as the EU-based, open-weight-friendly lower-cost option. Frameworks: **LangGraph** and **PydanticAI**, with a **hand-written loop** as the baseline any choice must beat; the **OpenAI Agents SDK** is a contender only if OpenAI is the provider.
- **MCP** is now a vendor-neutral standard (Linux Foundation's Agentic AI Foundation; spec revision 2026-07-28) supported by every framework reviewed. It is a good fit for exposing the public data sources (forecast, satellite, weather) as reusable tool servers; it is not required for in-process tools.

## Findings

### 1. What the workload asks of the model and framework

From [`CONTEXT.md`](../../CONTEXT.md): an **anomaly** opens an **investigation**; a supervisor dispatches several **specialists** in parallel; each returns **evidence**; the supervisor records exactly one **verdict** (benign / monitor / warn with a confidence); the **liaison** talks to the farm manager in French and Tunisian Darja. The system informs and never acts on the farm.

This translates into concrete requirements:

| Requirement | Why it matters here |
|---|---|
| Reliable tool calling with schema-valid arguments | Specialists query data sources through tools; a malformed call wastes a turn or a whole investigation. |
| Parallel tool calls / parallel sub-agents | Specialists are independent and should run concurrently; wall-clock time is set by the slowest one. |
| Structured output | Evidence and the verdict are records with fixed fields (level, confidence, sources), not free text. |
| Deterministic outer control flow | "Every investigation ends in exactly one verdict" is an invariant the code should guarantee, not a hope about model behaviour. |
| Persistence | Investigations, evidence and verdicts must be stored and replayable; the liaison explains past verdicts from their evidence. |
| Human-in-the-loop (light) | Tools are read-only, so approval gates are not central; the human touchpoint is the liaison conversation. |
| Observability | Each investigation should be traceable end-to-end (inputs, tool calls, tokens, cost), and the 3D twin visualises investigations running. |
| French and Arabic (Darja) | The liaison speaks to farm managers; Darja itself is researched in [#5](https://github.com/mc2068/tunisia-fishfarm-ai/issues/5). |

### 2. LLM providers

#### 2.1 Current line-ups and prices

**Anthropic** — current models as of 2026-12-05 [8][9]. All have a 1M-token context window and 128K max output [9].

| Model (API ID) | Input | Cache hit | Output | Positioning [9] |
|---|---|---|---|---|
| Claude Fable 5.2 (`claude-fable-5-2`) | $8 | $0.20 | $40 | Demanding reasoning, long-horizon agentic work |
| Claude Opus 5.5 (`claude-opus-5-5`) | $4 | $0.20 | $20 | Recommended default for most workloads |
| Claude Sonnet 5.5 (`claude-sonnet-5-5`) | $2 | $0.10 | $10 | "Best combination of speed and intelligence" |
| Claude Haiku 5.5 (`claude-haiku-5-5`), prompt ≤100K tokens | $0.10 | $0.01 | $0.50 | High-volume, latency-sensitive tasks such as classification, extraction and routing |
| Claude Haiku 5.5, prompt >100K tokens | $0.50 | $0.05 | $2.50 | — |

Notes: Batch API is 50% off [8]. Claude 4.7 and later use a newer tokenizer that "produces approximately 30% more tokens for the same text" [8], which matters when comparing per-token prices across vendors. US-only inference (`inference_geo: "us"`) costs 1.1× [8].

**OpenAI** — flagship models as of 2026-12-05 [1][2]. All four have a 1.05M-token context window and 128K max output [2].

| Model | Input | Cached input | Output | Positioning [2] |
|---|---|---|---|---|
| `gpt-6.2-astra` | $8.00 | $0.40 | $40.00 | Most capable, hardest projects |
| `gpt-6.2-sol` | $2.00 | $0.10 | $10.00 | "Go-to model for everyday work … powering agents at scale" |
| `gpt-6.1-terra` | $1.00 | $0.05 | $5.00 | Fast, efficient; visual reasoning, computer use, writing |
| `gpt-6-luna` | $0.10 | $0.01 | $0.50 | Most efficient, focused high-volume tasks |

Notes: requests over 272K input tokens pay 2× input and 1.5× output [3][4]; Batch is 50% of standard on GPT-6.2 Sol [3]; regional processing (data residency) adds 10% for models released on or after 2026-03-05 [1]. GPT-6.2 Sol writes to the prompt cache at $2.50/MTok (above its $2 input price) [3].

**Mistral** — current models as of 2026-12-05 [16][17][18][19].

| Model (API name) | Input | Cached input | Output | Context | Weights |
|---|---|---|---|---|---|
| Mistral Large 4 (`mistral-large-4-0`) | $0.70 | $0.07 | $2.10 | 1M | Open, Mistral Ecosystem Open Weight License [17] |
| Mistral Small 4 (`mistral-small-4-0-26-03`, alias `mistral-small-latest`) | $0.15 | not listed | $0.60 | 256K | Open, Apache 2.0 [18] |

Notes: Mistral Large 4 is a mixture-of-experts model with about 1,050B total / 52B active parameters; Small 4 has 119B total / 6.5B active [17][18]. Batch processing is 50% off [16]. The public pricing page shows a different, lower figure for "Mistral Large" ($0.5 / $1.5) without naming the version [16]; this document uses the model-card price [17]. Regional (EU or US) endpoints add 10% [23].

#### 2.2 Tool calling, structured output and parallel calls

| Capability | Anthropic | OpenAI | Mistral |
|---|---|---|---|
| Function / tool calling | Yes; client tools and Anthropic-run server tools [10] | Yes [5] | Yes [20] |
| Parallel tool calls | Yes; can be disabled with `disable_parallel_tool_use` [10] | Yes; `parallel_tool_calls: false` limits to zero or one call [5] | Yes; `parallel_tool_calls` defaults to model choice, `false` forces single calls [20] |
| Schema-guaranteed tool arguments | `strict: true` on tool definitions, via constrained decoding [10][11] | Strict mode; OpenAI "recommend[s] always enabling strict mode" [5] | Not documented on the function-calling page [20] |
| Structured (JSON-schema) final output | Yes, `output_config.format`, constrained decoding [11] | Yes, structured outputs supported on GPT-6.2 Sol and GPT-6 Luna [3][4] | Yes, listed on Large 4 and Small 4 cards [17][18] |
| Forcing a tool | `tool_choice` auto / any / tool / none [8][10] | `auto`, `required`, named function, `allowed_tools`, `none` [5] | `auto`, `any`, `none` [20] |
| Schema limitations | No recursive schemas, `oneOf` or `not`; `additionalProperties: false` required; some numeric/string constraints stripped and validated only by the SDK [11] | `additionalProperties: false` and all fields `required` (optional = nullable); subset of JSON Schema [5] | — |
| Native MCP client | MCP connector in the Messages API [10] | MCP among Responses API tools [3] | Not verified |

Caveats found in the docs:
- OpenAI: on GPT-6 Luna, function calling in **Chat Completions** works only with `reasoning_effort: none`; the Responses API supports it generally [4]. Built-in (hosted) tools cannot be part of a parallel function-call batch [5].
- Anthropic: Claude Sonnet may infer a missing required parameter instead of asking for it, whereas Opus is "much more likely" to ask [10].

#### 2.3 Benchmarks for tool use

No single, current, independent benchmark covers all of the latest models from all three vendors. What exists:

- **BFCL V4** (Berkeley Function-Calling Leaderboard) scores single, multiple, parallel and multi-turn function calls plus agentic tasks (web search, memory, format sensitivity), with agentic tasks weighted 40% [30]. Its leaderboard was last updated **2026-04-12** [29], so it predates the GPT-6.x, Claude 5.5 and Mistral Large 4 generation and cannot rank them.
- **τ²-bench / τ³** (Sierra) simulates customer-service agents following a policy with tools across airline, retail, telecom and other domains [32]. Its public board shows **Qwen3.5-397B-A17B 87.9%, Gemini 3.0 Pro 85.4%, Claude Opus 4.5 85.3%** pass^1 on τ²-bench (text) [31]. Version 2.0 scores are not comparable with the 1.x board [32].
- **Model cards** report vendor-run scores, e.g. Qwen3.5-397B-A17B reports TAU2-Bench 86.7 and BFCL-V4 72.9 [25]. Vendor-run numbers are useful but not independent.

Implication: public benchmarks are not sufficient to choose between the current frontier models for this workload. A small project-specific evaluation (§ Implications) is the defensible way to compare tool-calling reliability.

#### 2.4 Latency and general capability

Independent measurements from Artificial Analysis (data averaged over the preceding days; figures depend on the reasoning-effort setting) [33][34][35]:

| Model (effort) | Output speed | Time to first answer token | AA Intelligence Index |
|---|---|---|---|
| Claude Sonnet 5.5 (medium) | 135 tok/s | 4.4 s | 31 |
| Claude Sonnet 5.5 (high) | 137 tok/s | 9.1 s | 41 |
| GPT-6.2 Sol (medium) | 52 tok/s | 4.6 s | 52 |
| GPT-6.2 Sol (high) | 51 tok/s | 17.6 s | 55 |
| Mistral Large 4 (medium) | 91 tok/s | 27.9 s | 23 |
| Mistral Large 4 (high) | 94 tok/s | 64.3 s | 26 |

Two observations matter for design:
- **Reasoning effort dominates latency.** GPT-6.2 Sol goes from 4.6 s to 131 s to first answer token between medium and max effort; Claude Sonnet 5.5 from 4.4 s to 236 s [33][34]. Effort is a per-call knob on OpenAI and Anthropic models [2][9], so supervisor and specialists can use different settings.
- The Intelligence Index is a general composite (knowledge work, coding, science), not a tool-calling score, and it moves a lot with effort. It is a coarse signal only.

An investigation triggered at night has minutes, not milliseconds, of budget, so latency is a secondary criterion for the supervisor; it matters more for the liaison's chat replies.

#### 2.5 French and Arabic

- **Anthropic** publishes per-language results on Global-MMLU as a percentage of each model's English score: French 99.3% / 98.7% / 97.7% and Arabic 99.3% / 98.3% / 96.6% for Opus 5.5 / Sonnet 5.5 / Haiku 5.5 [12]. The page warns the table compares languages within a model, not models with each other [12].
- **Mistral** states Large 4 is "natively fluent in 160+ languages" [17]; no per-language table was found.
- **Qwen3.5** claims support for 201 languages and dialects [25]; Arabic and French are not called out individually.
- **OpenAI**: no per-language results for the current GPT-6.x models were found on OpenAI's model pages (see § Could not verify).

Modern Standard Arabic and French are well covered by all frontier vendors. **Tunisian Darja** is a dialect, mixes Arabic script, Latin-script "Arabizi" and French, and is not covered by any of these tables; it is the subject of [#5](https://github.com/mc2068/tunisia-fishfarm-ai/issues/5) and should be part of the evaluation set.

#### 2.6 Data retention and privacy

| Term | Anthropic | OpenAI | Mistral |
|---|---|---|---|
| Training on API data by default | No — "By default, we will not use your inputs or outputs from our commercial products" [14] | No — API data "is not used to train or improve OpenAI models" unless you opt in [6] | No, except opt-in products and Labs/Preview models, which may be used for training [24] |
| Default retention of API inputs/outputs | Deleted within 30 days [13] | Abuse-monitoring logs up to 30 days; Responses API application state 30 days by default [6] | Not stated on the pages reviewed (see § Could not verify) |
| Exceptions | Usage-policy flags: up to 2 years (inputs/outputs), 7 years (classifier scores) [13] | Longer if required by law [6] | — |
| Zero data retention | By agreement [13] | On approval; forces `store: false`; Chat Completions and Responses eligible [6] | On approval, pay-as-you-go, stateless endpoints only; not Agents, Batch, Files [21][22] |
| Regional processing | First-party API global by default, US-only at 1.1×; regional endpoints on Bedrock and Google Cloud at +10% [8] | Regional processing endpoints at +10% [1] | EU or US endpoints at +10%; control plane stays global; only function calling supported among tools [23] |

Additional points:
- **OpenAI Agents SDK tracing** is on by default and exports traces to OpenAI; it "is unavailable for organizations that use OpenAI's APIs under a Zero Data Retention (ZDR) policy" [49]. This is a framework-level data flow to account for.
- **CrewAI** collects anonymous usage telemetry by default; it is disabled with `OTEL_SDK_DISABLED=true` [58].
- What data actually reaches the LLM is a design choice: sensor readings and public ocean data are not personal data; the farm manager's messages and identity are. Keeping phone numbers and names out of prompts reduces the privacy surface regardless of provider.

#### 2.7 Availability from Tunisia

| Provider | Status | Source |
|---|---|---|
| OpenAI | Tunisia is on the supported countries list | [7] |
| Anthropic | Tunisia is on the list of "Countries and regions where we currently offer access to our products and services" | [15] |
| Mistral | No public country list found. Commercial terms prohibit use from countries under comprehensive EU, US or Singapore sanctions (examples: Cuba, Iran, North Korea, Syria, certain Ukrainian regions), which does not include Tunisia | [24] |
| Open weights | No provider restriction when self-hosted; a hosted API inherits that host's terms | [25][28] |

Payment (international card in USD for OpenAI/Anthropic) is a practical consideration that was not researched here.

#### 2.8 Open-weight models: self-hosted or hosted

| Option | What it gives | What it costs |
|---|---|---|
| **Self-hosted with vLLM** | Full data control; OpenAI-compatible server with `auto`, `required`, `none` and named tool choice; per-family tool-call parsers (Mistral, Qwen/Hermes, Llama, DeepSeek, GLM, gpt-oss, …) [26] | GPU hardware and operations. vLLM itself warns: "You are guaranteed a validly-parsable function call - not a high-quality one," smaller Llama models "frequently fail to emit tool calls in the correct format," and parallel-call support depends on the model and parser [26]. |
| **Local with Ollama** | Simple local development; tool calling, parallel tool calls and streaming with tools [27] | Suited to small models on a laptop; not a production serving stack. |
| **Hosted open-weight API** | Same weights, no GPUs; e.g. on Together AI: gpt-oss-120B $0.15 / $0.60, Qwen3.8 Flash $0.15 / $0.47, DeepSeek V4.1 Flash $0.30 / $1.20, GLM-5.3 $1.40 / $4.40 [28]. Mistral serves its own open-weight Large 4 and Small 4 [17][18]. | The host's retention and region terms apply instead of the model maker's. |

Model notes:
- **Qwen3.5-397B-A17B**: Apache 2.0, 397B total / 17B active parameters, 262,144-token native context (extensible to ~1M), recommended serving on SGLang, vLLM or KTransformers [25]. At 16-bit precision the weights alone are roughly 800 GB (397B × 2 bytes), i.e. a multi-GPU server.
- **Mistral Small 4**: Apache 2.0, 119B total / 6.5B active [18] — the most self-hostable of the capable open models reviewed, but still beyond a single consumer GPU at full precision.
- **Mistral Large 4** ships under the Mistral Ecosystem Open Weight License [17], which Artificial Analysis summarises as "commercial use allowed with restrictions" [35]; read the licence before relying on it.

#### 2.9 Price per investigation (worked estimate)

The token budget of an investigation is not yet known — it depends on which specialists exist ([#12](https://github.com/mc2068/tunisia-fishfarm-ai/issues/12)). The estimate below uses an **assumed** workload to show orders of magnitude:

- Supervisor: planning and weighing turns, **40K input / 6K output** tokens.
- Four specialists together: **80K input / 6K output** tokens (each a few tool-calling turns over data summaries).
- Total **120K input / 12K output**; no prompt caching; reasoning tokens counted as output; standard tier.

| Configuration | Cost per investigation | Per 1,000 investigations |
|---|---|---|
| Claude Fable 5.2 or GPT-6.2 Astra (all agents) | $1.44 | $1,440 |
| Claude Opus 5.5 (all agents) | $0.72 | $720 |
| Claude Sonnet 5.5 or GPT-6.2 Sol (all agents) | $0.36 | $360 |
| GPT-6.1 Terra (all agents) | $0.18 | $180 |
| Mistral Large 4 (all agents) | $0.11 | $109 |
| Claude Haiku 5.5 or GPT-6 Luna (all agents) | $0.018 | $18 |
| Mistral Small 4 (all agents) | $0.025 | $25 |
| **Tiered:** Sonnet 5.5 supervisor + Haiku 5.5 specialists | $0.15 | $151 |
| **Tiered:** GPT-6.2 Sol supervisor + GPT-6 Luna specialists | $0.15 | $151 |
| **Tiered:** Mistral Large 4 supervisor + Mistral Small 4 specialists | $0.056 | $56 |
| Hosted open weights: gpt-oss-120B on Together AI | $0.025 | $25 |

Computed from list prices in [1][8][16][17][18][28]. Caveats: tokenizers differ (Anthropic's newer tokenizer yields ~30% more tokens for the same text [8]); prompt caching would cut the repeated system-prompt and tool-schema portion to 1–10% of input price [1][8][17]; and keeping each request under the long-context thresholds (100K on Haiku 5.5, 272K on OpenAI) avoids higher rates [3][8].

At, say, five investigations per farm per day (~150 per month), even the all-Sonnet / all-Sol configuration is about $54 per farm per month. Cost becomes decisive only if investigations are frequent or very large.

#### 2.10 Arguments for and against each provider

**Anthropic (Claude Sonnet 5.5 / Haiku 5.5, Opus 5.5 for hard cases)**
- For: strict tool use and JSON outputs through constrained decoding [11]; parallel tool calls [10]; 1M context on every current model [9]; published French and Arabic results [12]; Tunisia supported [15]; no training on API data by default, 30-day deletion [13][14]; native MCP connector [10]; long retirement commitments (not before September–November 2027 for current models) [9].
- Against: newer tokenizer inflates token counts by ~30% versus older tokenizers [8]; schema limitations (no `oneOf`, recursive schemas) [11]; the first-party API offers only global or US-only inference; region-pinned endpoints exist through Amazon Bedrock and Google Cloud at a 10% premium [8]; general-composite index scores at medium effort trail GPT-6.2 Sol at the same list price [33][34], though this is not a tool-use measure.

**OpenAI (GPT-6.2 Sol / GPT-6.1 Terra / GPT-6 Luna)**
- For: strict function calling, parallel calls and `allowed_tools` [5]; 1.05M context [2]; Tunisia supported [7]; no training on API data by default [6]; Responses API with MCP and hosted tools [3]; strong general-composite scores per dollar [33]; regional processing available [1].
- Against: Chat Completions has caveats on the small model (function calling only at `reasoning_effort: none` on GPT-6 Luna) [4], pushing toward the OpenAI-specific Responses API; long-context surcharge above 272K [3]; slower output speed than Sonnet 5.5 in independent tests [33][34]; Agents SDK tracing sends data to OpenAI by default [49].

**Mistral (Large 4 / Small 4)**
- For: lowest price among the three (about a third of Sonnet 5.5 / GPT-6.2 Sol for the assumed workload) [17]; open weights for both models, Small 4 under Apache 2.0 [17][18], so the same model can later be self-hosted; EU endpoint available [23]; EU-headquartered vendor.
- Against: no documented strict/guaranteed-schema mode for tool arguments [20]; much longer time to first token and lower general-composite scores than the US frontier models in independent tests [35]; default retention period not stated on the pages reviewed; EU endpoint supports function calling but not other tools or stateful features [23]; no Tunisia-specific availability statement.

**Open-weight models (Qwen3.5, Mistral Small 4, gpt-oss, DeepSeek, GLM)**
- For: no vendor lock-in; top-tier τ²-bench results for the largest Qwen model [31]; permissive licences on several models [18][25]; can run fully on infrastructure the project controls.
- Against: self-hosting capable models needs multi-GPU servers (see § 2.8); tool-call quality depends on model, parser and serving stack [26]; hosted access reintroduces a third party's terms; licences vary per model and must be checked one by one.

### 3. Agent frameworks

#### 3.1 Comparison

Repository data from the GitHub API on 2026-12-05 [59]. "Model-driven" parallelism means the LLM decides whether and how many sub-agents to start; "code-driven" means the application decides.

| Framework (latest release) | Control over state and branching | Parallel sub-agents | Persistence | Human-in-the-loop | Streaming | Observability hooks | Model support / lock-in | Maturity |
|---|---|---|---|---|---|---|---|---|
| **LangGraph** (1.2.25, MIT, ~45.9K★) | Explicit graph of nodes, edges, typed shared state; reducers merge parallel writes; `Command` routes and updates in one step [38] | Code-driven: fan-out edges run in one super-step; `Send` for dynamic map-reduce [38] | Checkpointers: in-memory, SQLite, Postgres (recommended for production) [37] | `interrupt()` pauses indefinitely, resume with `Command(resume=...)`; needs a checkpointer [39] | Yes [36] | LangSmith; OpenTelemetry export to any backend [36][42] | Any provider; does not require LangChain [36] | 1.x, widely used |
| **LangChain agents** (`create_agent`; langchain-core 1.9.1, MIT, ~150K★) | Prebuilt tool loop customised through middleware [41] | Model-driven via subagents-as-tools [41] | Via LangGraph checkpointer (built on LangGraph) [40] | `HumanInTheLoopMiddleware` [41] | Yes (LangGraph) | LangSmith / OTel [42] | Any provider via `"provider:model"` strings [41] | 1.x |
| **deepagents** (0.7.44, MIT, ~31.8K★) | Opinionated harness on `create_agent`: planning, files, summarisation [43] | Model-driven sub-agents with isolated context [43] | Via LangGraph | Approve / edit / reject tool calls [43] | Yes (LangGraph) | LangSmith [43] | Any tool-calling model [43] | Pre-1.0 |
| **OpenAI Agents SDK** (0.26.2, MIT, ~31.1K★) | Run loop with handoffs, agents-as-tools, guardrails [44][45] | Either: agents-as-tools (model-driven) or `asyncio.gather` (code-driven) [45] | Sessions for history; durable execution via Temporal, Restate, DBOS, Dapr, Airflow integrations [47] | `needs_approval`; `RunState` serialisable to resume later [48] | Yes [44] | Built-in tracing (default export to OpenAI); custom processors; Langfuse, Logfire, LangSmith, Phoenix, Braintrust and others [49] | OpenAI-first; others via Chat Completions or LiteLLM/Any-LLM adapters, with feature gaps [46] | Pre-1.0 |
| **Claude Agent SDK** (Python 0.2.190, MIT package; use governed by Anthropic Commercial Terms) | The Claude Code agent loop as a library; built-in file/shell/web tools, hooks, permissions [50] | Model-driven: Claude decides when and how many subagents; caps on depth (default 3), concurrency (≥20) and budget [51] | Sessions; resume and fork [50][51] | Permission modes and approval rules [50] | Async message stream [52] | Hooks [50] | Claude models only (Anthropic API, Bedrock, Claude Platform on AWS, Google Cloud, Microsoft Foundry) [52]; runs a bundled Claude Code binary [50][52] | Pre-1.0 package |
| **PydanticAI** (2.79.0, MIT, ~21.5K★) | Typed agents with dependency injection; Pydantic Graph for typed control flow [53] | Code-driven (delegation, programmatic hand-off, graphs) or model-driven via agent-as-tool; usage tracked across delegates [54] | Durable execution on ten engines including Temporal, DBOS, Prefect [53] | Built-in tool approval [53] | `run_stream`, `run_stream_events`, `iter` [55] | OpenTelemetry-native; Logfire suggested [53] | "Virtually every model and provider" [53] | 2.x |
| **CrewAI** (1.15.50, MIT, ~61.5K★) | Flows (`@start`, `@listen`, `@router`, `and_`/`or_`) with typed state; Crews of role-based agents [56][57] | Multiple `@start` methods may run in parallel; hierarchical process uses a manager LLM to delegate [56][57] | `@persist`, SQLite by default, resume by state ID [56] | `@human_feedback` [56] | Not verified | Anonymous telemetry on by default; AMP commercial suite for observability [58] | Multiple providers; OpenAI by default [58] | 1.x |
| **Hand-written loop** (provider SDK + `asyncio`) | Complete; plain code | Code-driven (`asyncio.gather` over specialist calls) | Whatever the project builds (e.g. Postgres tables for investigations, evidence, verdicts) | Built as needed | Provider SDK streaming | Manual spans (e.g. OpenTelemetry) | Tied to one provider SDK unless an adapter layer is written | n/a |

#### 3.2 Arguments for and against each framework

**LangGraph**
- For: the investigation maps directly onto a graph — `plan` → fan-out to specialist nodes in one super-step (or `Send` for a dynamic set) → `weigh` → `verdict` — with reducers to collect evidence from parallel branches [38]. Checkpointing to Postgres gives replayable, resumable investigations [37]. `interrupt()` supports pausing indefinitely if a human step is added later [39]. Model-agnostic and usable without the rest of LangChain [36]. OpenTelemetry export avoids tying observability to LangSmith [42].
- Against: graph, state-reducer and super-step concepts add a learning curve and boilerplate for a small graph; part of the ecosystem's documentation and tooling steers toward LangSmith, a commercial product; the LangChain family has several overlapping layers (LangGraph, `create_agent`, deepagents) that need to be explained in an interview.

**LangChain agents (`create_agent`)**
- For: fastest route to a working tool-using agent on any provider, with middleware for summarisation and human approval [41]; runs on LangGraph, so it can be embedded as a node [40].
- Against: a prebuilt loop hides control flow the investigation needs to own (exactly one verdict, fixed phases); multi-agent delegation is model-driven by default [41].

**deepagents**
- For: batteries-included harness — planning, files, sub-agents with isolated context, context summarisation [43] — and model-agnostic.
- Against: built for long-horizon, open-ended tasks [43], which an investigation is not; the filesystem and planning machinery adds tokens and moving parts; pre-1.0.

**OpenAI Agents SDK**
- For: small set of primitives [44]; supports both code-driven parallelism and agents-as-tools [45]; strong human-in-the-loop story with serialisable `RunState` [48]; integrations with durable-execution engines [47]; broad tracing integrations [49].
- Against: OpenAI-first — non-OpenAI providers go through Chat Completions or third-party adapters, with Responses-only features rejected and uneven structured-output support [46]; tracing goes to OpenAI by default and is unavailable under ZDR [49]; pre-1.0.

**Claude Agent SDK**
- For: production-grade harness from Claude Code — subagents with context isolation and concurrent execution, hooks, permissions, sessions, MCP [50][51]; explicit caps on subagent depth, concurrency and spend [51].
- Against: Claude-only [52]; the model decides when to delegate [51], which conflicts with a fixed investigation shape; built around file, shell and web tools for coding-style agents [50][52] and runs a bundled CLI binary as a subprocess [50][52], a heavy runtime for a backend service; use governed by Anthropic's Commercial Terms [50].

**PydanticAI**
- For: type-safe, validated outputs map naturally to evidence and verdict records [53]; dependency injection makes specialists testable with fakes [53]; code-driven multi-agent patterns from simple delegation to graphs [54]; OpenTelemetry-native [53]; durable execution on Temporal, DBOS, Prefect and others [53]; model-agnostic [53].
- Against: smaller community than LangGraph [59]; the major version has moved quickly (2.x), so APIs and docs churn; its graph layer is less commonly used than LangGraph's, so fewer examples exist for complex graphs.

**CrewAI**
- For: Flows offer event-driven control with typed state and persistence [56]; role-based crews are quick to prototype [64].
- Against: the crew abstraction (roles, goals, backstories, manager LLM) adds prompt surface that the investigation does not need [57]; parallelism for listeners is not documented [56]; telemetry is on by default [58]; enterprise observability is tied to a commercial suite [58].

**Hand-written loop**
- For: Anthropic's own guidance is to start with LLM APIs directly because "many patterns can be implemented in a few lines of code," and frameworks can obscure prompts and responses [63]. The investigation is the "orchestrator-workers" plus "parallelization" pattern from that guide [63], which is a few dozen lines with `asyncio.gather`. No framework lock-in; every line is explainable.
- Against: persistence, retries, resumability, streaming, tracing and human-in-the-loop all have to be built and tested; switching providers needs an adapter layer; the code grows as the liaison and new specialists are added.

### 4. The Model Context Protocol (MCP)

- **What it is.** An open JSON-RPC protocol between hosts (LLM applications), clients and servers; servers offer **tools**, **resources** and **prompts**; clients may offer **elicitation** [60]. The current revision is **2026-07-28**, which moves to stateless, self-contained requests with per-request capability negotiation [60]. Standard transports are **stdio** and **Streamable HTTP** [61].
- **Governance.** Anthropic donated MCP to the Agentic AI Foundation, a directed fund under the Linux Foundation, co-founded by Anthropic, Block and OpenAI; the maintainer-led model continues [62].
- **Support.** Every framework reviewed connects to MCP servers: LangChain agents through `MCPAdapter` (`langchain[mcp]`, beta, stdio and Streamable HTTP) [65], OpenAI Agents SDK natively [44], Claude Agent SDK natively [50], PydanticAI natively [53]; the Claude Messages API and the OpenAI Responses API can call remote MCP servers directly [3][10].
- **Security.** The spec states that tools represent arbitrary code execution, tool descriptions should be treated as untrusted unless the server is trusted, and hosts must obtain user consent before invoking tools [60].

Role in this project:
- **Good fit:** wrapping each public data source (ocean forecast, satellite, weather) as an MCP server gives a clean boundary, reuse across specialists and the liaison, testability in isolation, and independence from the framework choice. A read-only server matches the "never acts on the farm" rule.
- **Not required:** tools that live in the same process (e.g. querying the project's own database of readings) can be plain function tools; adding a network hop for them buys little.
- **Cost:** each MCP server is another process to deploy and monitor ([#7](https://github.com/mc2068/tunisia-fishfarm-ai/issues/7)).

## Implications for this project

1. **Serious provider contenders:** Anthropic (Sonnet 5.5 supervisor, Haiku 5.5 specialists) and OpenAI (GPT-6.2 Sol supervisor, GPT-6 Luna or GPT-6.1 Terra specialists) are at identical list prices for the mid and small tiers and both document strict tool calling and parallel calls. Mistral (Large 4 / Small 4) is the serious lower-cost, EU-based, open-weight-compatible alternative, at the cost of no documented strict mode and slower first tokens. Self-hosted open weights are not a serious MVP option given the hardware they need; hosted open weights are a fallback.
2. **Serious framework contenders:** LangGraph and PydanticAI both let the code own the investigation's shape while staying model-agnostic. A hand-written loop is the baseline to beat — the ADR should be able to say what the framework adds over it. The OpenAI Agents SDK is reasonable only if OpenAI is chosen. The Claude Agent SDK, deepagents and CrewAI crews optimise for model-driven delegation, which conflicts with the "exactly one verdict" invariant.
3. **Decouple the provider from the framework.** Choosing a model-agnostic framework keeps the provider decision reversible and allows tiering (a stronger model for the supervisor, a cheaper one for specialists) or mixing vendors.
4. **The supervisor and the liaison may want different structures.** The investigation is a fixed workflow; the liaison is an open-ended conversation that can start a fresh check. A workflow framework for the first and a simple tool-using agent for the second is a legitimate split.
5. **Evaluate before deciding.** Public benchmarks do not rank the current models on this workload (§ 2.3). Before the ADR, a short bake-off is cheap: 20–30 recorded anomaly scenarios with expected verdicts, run against two or three provider/model pairs, measuring tool-call validity, verdict agreement, latency and cost; plus a set of French and Darja liaison exchanges from [#5](https://github.com/mc2068/tunisia-fishfarm-ai/issues/5).
6. **Privacy by design.** Whatever the provider, keep personal identifiers out of prompts, prefer ZDR if approved, and check framework-level data flows (OpenAI Agents SDK tracing, CrewAI telemetry) [49][58].
7. **Observability alignment with [#7](https://github.com/mc2068/tunisia-fishfarm-ai/issues/7) / [#14](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14).** LangGraph and PydanticAI both emit OpenTelemetry [42][53], so the tracing backend can be chosen independently of the framework.

### Could not verify

- OpenAI per-language (French, Arabic) results for GPT-6.x models: not found on OpenAI's model pages.
- Mistral's default retention period for API inputs and outputs: the docs and terms pages reviewed describe ZDR but not the default period; the help-centre article that previously stated it returned 404.
- Whether Mistral offers a strict / guaranteed-schema mode for tool arguments: not documented on the function-calling page.
- A current independent tool-calling benchmark covering GPT-6.x, Claude 5.5 and Mistral Large 4 together: none found.
- CrewAI streaming support: not covered on the pages reviewed.

## Sources

All pages opened on 2026-12-05.

1. OpenAI — API pricing. https://developers.openai.com/api/docs/pricing
2. OpenAI — Models. https://developers.openai.com/api/docs/models
3. OpenAI — GPT-6.2 Sol model page. https://developers.openai.com/api/docs/models/gpt-6.2-sol
4. OpenAI — GPT-6 Luna model page. https://developers.openai.com/api/docs/models/gpt-6-luna
5. OpenAI — Function calling guide. https://developers.openai.com/api/docs/guides/function-calling
6. OpenAI — Data controls in the OpenAI platform. https://developers.openai.com/api/docs/guides/your-data
7. OpenAI — Supported countries and territories. https://developers.openai.com/api/docs/supported-countries
8. Anthropic — Pricing. https://platform.claude.com/docs/en/about-claude/pricing
9. Anthropic — Models overview. https://platform.claude.com/docs/en/about-claude/models/overview
10. Anthropic — Tool use with Claude. https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
11. Anthropic — Structured outputs. https://platform.claude.com/docs/en/build-with-claude/structured-outputs
12. Anthropic — Multilingual support. https://platform.claude.com/docs/en/build-with-claude/multilingual-support
13. Anthropic Privacy Center — How long do you store my organization's data? https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data
14. Anthropic Privacy Center — Is my data used for model training? https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training
15. Anthropic — Supported Regions Policy. https://www.anthropic.com/supported-countries
16. Mistral AI — Pricing. https://mistral.ai/pricing
17. Mistral AI — Mistral Large 4 model card. https://docs.mistral.ai/models/mistral-large-4-0
18. Mistral AI — Mistral Small 4 model card. https://docs.mistral.ai/models/mistral-small-4-0-26-03
19. Mistral AI — Models overview. https://docs.mistral.ai/models
20. Mistral AI — Function calling. https://docs.mistral.ai/capabilities/function_calling
21. Mistral AI — Privacy and data controls. https://docs.mistral.ai/admin/monitor-comply/privacy-data-controls
22. Mistral AI — Zero data retention. https://docs.mistral.ai/admin/monitor-comply/zero-data-retention
23. Mistral AI — Regional inference. https://docs.mistral.ai/inference/regional-inference.md
24. Mistral AI — Commercial Terms of Service. https://legal.mistral.ai/terms/commercial-terms-of-service
25. Qwen — Qwen3.5-397B-A17B model card (Hugging Face). https://huggingface.co/Qwen/Qwen3.5-397B-A17B
26. vLLM — Tool calling. https://docs.vllm.ai/en/latest/features/tool_calling.html
27. Ollama — Tool calling. https://docs.ollama.com/capabilities/tool-calling
28. Together AI — Pricing. https://www.together.ai/pricing
29. UC Berkeley — Berkeley Function-Calling Leaderboard. https://gorilla.cs.berkeley.edu/leaderboard.html
30. UC Berkeley — BFCL V4 blog post. https://gorilla.cs.berkeley.edu/blogs/15_bfcl_v4_web_search.html
31. Sierra — τ-bench leaderboard. https://taubench.com
32. Sierra — tau2-bench README. https://raw.githubusercontent.com/sierra-research/tau2-bench/main/README.md
33. Artificial Analysis — GPT-6.2 Sol. https://artificialanalysis.ai/models/gpt-6-2-sol
34. Artificial Analysis — Claude Sonnet 5.5. https://artificialanalysis.ai/models/claude-sonnet-5-5
35. Artificial Analysis — Mistral Large 4. https://artificialanalysis.ai/models/mistral-large-4
36. LangChain — LangGraph overview. https://docs.langchain.com/oss/python/langgraph/overview
37. LangChain — LangGraph persistence. https://docs.langchain.com/oss/python/langgraph/persistence
38. LangChain — LangGraph Graph API. https://docs.langchain.com/oss/python/langgraph/graph-api
39. LangChain — LangGraph interrupts. https://docs.langchain.com/oss/python/langgraph/interrupts
40. LangChain — LangChain overview. https://docs.langchain.com/oss/python/langchain/overview
41. LangChain — Agents (`create_agent`). https://docs.langchain.com/oss/python/langchain/agents
42. LangChain — Trace with OpenTelemetry (LangSmith). https://docs.langchain.com/langsmith/trace-with-opentelemetry
43. LangChain — deepagents repository. https://github.com/langchain-ai/deepagents
44. OpenAI — Agents SDK (Python) overview. https://openai.github.io/openai-agents-python/
45. OpenAI — Agents SDK: orchestrating multiple agents. https://openai.github.io/openai-agents-python/multi_agent/
46. OpenAI — Agents SDK: models. https://openai.github.io/openai-agents-python/models/
47. OpenAI — Agents SDK: running agents. https://openai.github.io/openai-agents-python/running_agents/
48. OpenAI — Agents SDK: human-in-the-loop. https://openai.github.io/openai-agents-python/human_in_the_loop/
49. OpenAI — Agents SDK: tracing. https://openai.github.io/openai-agents-python/tracing/
50. Anthropic — Claude Agent SDK overview. https://code.claude.com/docs/en/agent-sdk/overview
51. Anthropic — Claude Agent SDK: subagents. https://code.claude.com/docs/en/agent-sdk/subagents.md
52. Anthropic — Claude Agent SDK: quickstart. https://code.claude.com/docs/en/agent-sdk/quickstart.md
53. Pydantic — Pydantic AI overview. https://pydantic.dev/docs/ai/overview/
54. Pydantic — Pydantic AI: multi-agent patterns. https://pydantic.dev/docs/ai/guides/multi-agent-applications/
55. Pydantic — Pydantic AI: agents (run methods and streaming). https://pydantic.dev/docs/ai/core-concepts/agent/
56. CrewAI — Flows. https://docs.crewai.com/en/concepts/flows
57. CrewAI — Processes. https://docs.crewai.com/en/concepts/processes
58. CrewAI — repository README. https://github.com/crewAIInc/crewAI
59. GitHub API, repository metadata and latest releases, retrieved 2026-12-05: https://github.com/langchain-ai/langgraph, https://github.com/langchain-ai/langchain, https://github.com/langchain-ai/deepagents, https://github.com/openai/openai-agents-python, https://github.com/anthropics/claude-agent-sdk-python, https://github.com/pydantic/pydantic-ai, https://github.com/crewAIInc/crewAI
60. Model Context Protocol — Specification (latest, revision 2026-07-28). https://modelcontextprotocol.io/specification/latest
61. Model Context Protocol — Transports (2026-07-28). https://modelcontextprotocol.io/specification/2026-07-28/basic/transports
62. Model Context Protocol blog — MCP joins the Agentic AI Foundation (2025-12-09). https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/
63. Anthropic — Building effective agents. https://www.anthropic.com/engineering/building-effective-agents
64. CrewAI — Introduction (Flows and Crews). https://docs.crewai.com/en/introduction
65. LangChain — Model Context Protocol (MCP). https://docs.langchain.com/oss/python/langchain/mcp
