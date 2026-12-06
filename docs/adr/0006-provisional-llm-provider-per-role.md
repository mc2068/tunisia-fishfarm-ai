# 0006. LLM provider per role: OpenAI, provisionally

- **Status:** Proposed. To be confirmed or overturned by [Run the supervisor bake-off](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38).
- **Date:** 2026-12-06
- **Decided in:** [Choose the LLM provider and agent framework](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13)

## Context

The system uses models in four roles:

| Role | Needs |
|---|---|
| **Supervisor** | Weighs evidence within the guardrails ([ADR 0001](0001-fixed-dispatch-and-guardrail-bounded-verdicts.md)) and writes a verdict whose every sentence cites evidence. Needs strict structured output and careful reasoning. |
| **LLM specialists** | Four of the six specialists ([ADR 0003](0003-specialists-share-one-evidence-contract.md)). Need short, reliable tool-calling loops and structured Evidence. |
| **Liaison** | Explains verdicts in French and reads Darja, Tunizi and French–Arabic mixes. Chat latency matters. |
| **Judge** | Evaluation only. [#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) requires a model from a different family than the one under test. |

[#29](https://github.com/mc2068/tunisia-fishfarm-ai/issues/29) fixed how this choice is made: a bake-off over recorded scenarios. The decision rule is that a pair must pass every gate; passing pairs are ranked by verdict accuracy and pass^5; then ties break on cost, then latency, then the FDE-curriculum preference.

The bake-off ([#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38)) needs the scenario catalogue ([#36](https://github.com/mc2068/tunisia-fishfarm-ai/issues/36)) and the Darja intent set ([#37](https://github.com/mc2068/tunisia-fishfarm-ai/issues/37)), and neither is written yet. Rather than stall the rest of the design, this ADR applies the same rule to the desk research and records a **provisional** pick. #38 then confirms or overturns it at the first build milestone.

Desk evidence, checked 2026-12-05 ([llm-and-agent-framework.md](../research/llm-and-agent-framework.md)):

| | Claude Sonnet 5.5 / Haiku 5.5 | GPT-6.2 Sol / GPT-6 Luna | Mistral Large 4 / Small 4 |
|---|---|---|---|
| List price, mid tier (in / out per MTok) | $2 / $10 | $2 / $10 | $0.70 / $2.10 |
| List price, small tier | $0.10 / $0.50 | $0.10 / $0.50 | $0.15 / $0.60 |
| Tokenizer | About 30 % more tokens for the same text | — | — |
| Strict, schema-guaranteed tool arguments | Yes | Yes | Not documented |
| AA Intelligence Index, mid tier (medium / high effort) | 31 / 41 | 52 / 55 | 23 / 26 |
| Time to first token, medium effort | 4.4 s | 4.6 s | 27.9 s |
| Output speed | 135 tok/s | 52 tok/s | 91 tok/s |
| Tunisia supported | Listed | Listed | Not excluded; no list published |
| Published French and Arabic results | Yes | Not found | No |

For the assumed workload of about 120K input and 12K output tokens, a tiered investigation costs about $0.15 on either US pair and $0.056 on Mistral (§2.9).

## Options considered

1. **OpenAI: GPT-6.2 Sol supervisor, GPT-6 Luna specialists.**
   - For: highest general-capability score at the same list price as Claude; strict function calling and structured outputs.
   - Against: output is about 2.6 times slower than Sonnet 5.5; GPT-6 Luna supports function calling in Chat Completions only with `reasoning_effort: none`, which pushes the design onto the Responses API; no published French or Arabic scores.
2. **Anthropic: Claude Sonnet 5.5 supervisor, Haiku 5.5 specialists.**
   - For: fastest output; published French and Arabic results (on Global-MMLU, Sonnet scores 98.7 % of its English score in French and 98.3 % in Arabic); strict tool use; long retirement commitments.
   - Against: the general score is lower at the same price, and the tokenizer makes the same text about 30 % more expensive in practice.
3. **Mistral: Large 4 supervisor, Small 4 specialists.**
   - For: about a third of the cost; open weights (Small 4 under Apache 2.0), so the models could later be self-hosted; an EU vendor.
   - Against: no documented strict tool-argument mode, which matters when a malformed call wastes an investigation; the lowest general score; a 28 s time to first token at medium effort.
4. **Self-hosted open weights.**
   - Rejected for the MVP: capable models need multi-GPU servers (§2.8), and vLLM itself guarantees only "a validly-parsable function call - not a high-quality one". They remain a portability hedge.
5. **A different vendor per role from the start**, chosen for diversity. Rejected: it doubles SDKs, contracts and privacy reviews without measured benefit. Mixing is allowed only when a gate forces it (see the liaison below).

## Decision

**Provisionally OpenAI, through the Responses API**, following #29's tie order on the desk evidence:

1. **Accuracy proxy.** GPT-6.2 Sol leads the general capability index (52 against 31 at medium effort). This is not a tool-use measure, which is exactly why the bake-off must confirm the pick.
2. **Cost.** List prices are equal, but Claude's tokenizer costs about 30 % more for the same text.
3. **Latency.** Favours Claude, but ranks after accuracy and cost.
4. **FDE preference** (OpenAI / Responses API) agrees with the pick.

| Role | Provisional model | Notes |
|---|---|---|
| Supervisor | `gpt-6.2-sol` | Strict structured output for the verdict. The reasoning effort is tuned on the development scenarios. |
| LLM specialists | `gpt-6-luna` | Responses API, needed for function calling with reasoning. |
| Liaison | `gpt-6.2-sol` | The same vendor's mid tier by default. It moves to another vendor only if it fails #29's Darja gate (intent accuracy of at least 90 %, zero actions on ambiguous replies). |
| Judge (evaluation only) | `claude-sonnet-5-5` | A different family from the model under test. Fallback-pair runs are judged by GPT-6.2 Sol. |
| Fallback pair | Claude Sonnet 5.5 / Haiku 5.5 | The desk runner-up. See [ADR 0007](0007-provider-fallback-and-fallback-verdict.md). |

All calls set `store: false` and go through the pseudonymisation boundary ([ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md)). They use a thin model-client interface owned by the project, so the roles can be reassigned without touching the investigation graph ([ADR 0008](0008-langgraph-investigation-orchestration.md)).

**How #38 settles it:**

- If the OpenAI pair passes every supervisor-level gate and ranks first, or ties, under the #29 rule, this ADR becomes *Accepted*.
- Otherwise a new ADR supersedes it with the measured winner, and the runner-up that passed becomes the fallback pair.

## Consequences

- The build can start on one SDK and one billing account. Nothing in the agent code names a vendor outside the model-client interface.
- The Responses API is OpenAI-specific. The model-client interface must keep the Anthropic implementation working, because it carries the fallback, and must not leak Responses-only features into the graph.
- GPT-6.2 Sol is slower to stream than Sonnet. That matters for liaison chat more than for investigations, which have minutes of budget. The liaison's latency is measured in #38.
- Without published French or Arabic results for GPT-6.x, the liaison's language quality rests entirely on the Darja intent set and the judged French explanations.
- The figures above are dated 2026-12-05 and change every few months. #38 must re-check prices before it ranks on cost.

## In brief

OpenAI and Anthropic were level on features and list price, so the call was made with the rule the evaluation design had already fixed: accuracy first, then cost, then latency, then curriculum preference. On desk data that gives OpenAI, but the accuracy signal is a general benchmark, not a tool-use one. The pick is therefore *Proposed*, and a written bake-off protocol will confirm or replace it. The code is written against a model interface, so being wrong costs a configuration change.
