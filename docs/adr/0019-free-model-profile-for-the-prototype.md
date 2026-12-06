# 0019. The prototype runs on a free model profile

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

[ADR 0006](0006-provisional-llm-provider-per-role.md) picks the paid providers, provisionally: OpenAI's GPT-6.2 Sol and GPT-6 Luna through the Responses API, with Claude as the fallback pair and the judge. [ADR 0007](0007-provider-fallback-and-fallback-verdict.md) chains the primary, a second vendor, then a guardrails-only **Fallback verdict**. All model calls go through a project-owned model-client interface and the pseudonymisation boundary of [ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md).

The owner's framing for this ticket is that the code is written for the paid target, while the public prototype must cost nothing ([ADR 0015](0015-one-vm-with-docker-compose.md)). Model calls are the one running cost that free hosting cannot remove. An investigation is about 120K input and 12K output tokens over about 15 calls.

The free model APIs, checked on 2026-12-06 ([free-tiers-hosting-and-models.md §4](../research/free-tiers-hosting-and-models.md)):

- **GitHub Models** was retired on 2026-07-30.
- **Mistral and Anthropic** have no free API.
- **OpenAI** offers free tokens only in exchange for sharing data, after a purchase.
- **Gemini's free tier** has generous limits and Flash models. But its data "is used to improve our products", human reviewers may read prompts and outputs, and schema enforcement drops some keywords.
- **Groq's free `gpt-oss-120b`** has strict, constrained tool calling and a contractual ban on training. It also has an OpenAI-compatible Responses endpoint. But its published limits are about 200K tokens a day and 8K tokens a minute, which is one or two investigations a day.

## Options considered

1. **Gemini Flash primary, Groq `gpt-oss-120b` fallback.** Gemini carries the volume. Groq is a second vendor, so the fallback chain of ADR 0007 is exercised for real at zero cost. Groq is reached through the OpenAI implementation of the model-client interface by changing the base URL. Gemini needs one more implementation.
2. **Groq only.** Almost no extra code, strict tools and no training. But the daily and per-minute limits cannot carry live operation, and one supervisor call can exceed the per-minute cap. There is no second vendor, so the fallback chain is untested.
3. **Gemini only.** One extra implementation and enough volume. But there is no free second vendor, so the fallback chain is untested, and every prompt is open to training and human review.
4. **No live models in the prototype.** Fully free and deterministic: the prototype only plays back runs recorded during development. But nothing is investigated live, and the "watches the bay at night" claim becomes a video.
5. **Pay a small capped amount for the target providers now.** This is the honest target, but the owner ruled out any running cost for the prototype.

## Decision

**Option 1: a free model profile, used only by the prototype.**

| Role | Target (ADR 0006/0007) | Prototype profile |
|---|---|---|
| Supervisor | GPT-6.2 Sol | Gemini Flash (free tier) |
| LLM specialists | GPT-6 Luna | Gemini Flash-Lite or Flash (free tier) |
| Liaison | GPT-6.2 Sol | Gemini Flash (free tier) |
| Fallback pair | Claude Sonnet 5.5 / Haiku 5.5 | Groq `gpt-oss-120b` (free tier) |
| Then | Fallback verdict | Fallback verdict |
| Judge (evaluation) | Claude Sonnet 5.5 | Not run on the free profile; milestone evaluations use the target providers ([#38](https://github.com/mc2068/tunisia-fishfarm-ai/issues/38)) |

- **Configuration, not code.** The profile is chosen by configuration. Nothing outside the model-client interface names Gemini or Groq.
- **Same boundary.** Pseudonymisation applies unchanged to both profiles. Whatever leaves the system is the same in both.
- **Why training on prompts is accepted here, and only here:**
  - the prototype holds simulated cages, public ocean data and the owner's own test messages;
  - visitors cannot type into the system, because they only get playback ([ADR 0017](0017-scenario-runs-are-isolated-from-live.md));
  - the free profile must never be used with a real farm manager's messages.
- **Quotas are guarded in code.** A daily call budget per vendor is enforced before calling. When it is spent, the next vendor in the chain is used, then the fallback verdict, so a quota runs out the same way an outage does.
- **This ADR does not change the target.** ADR 0006 stays *Proposed* until the bake-off, and the bake-off and milestone evaluations run on the target providers.

## Consequences

- The prototype runs live investigations, and exercises the full fallback chain, at zero cost.
- The model-client interface gains a third implementation (Gemini) and a base-URL option for OpenAI-compatible endpoints (Groq). Both must keep strict structured output; responses that do not validate are retried, then fall through the chain.
- Quality on the free profile is lower and unmeasured, so prototype verdicts are a demonstration, not evidence for the bake-off. The twin labels the active profile.
- The free tiers' limits and terms change often. The research file must be re-checked before relying on them.
- A rule to enforce: the free profile and a real farm manager's data never meet. Moving to a real deployment means switching to the target profile first.

## In brief

The code targets paid OpenAI with a Claude fallback. To show it live for free, the prototype swaps in a free profile by configuration: Gemini Flash as the primary, and Groq's free `gpt-oss` as the second vendor, so the fallback chain still works. Gemini's free tier may train on prompts, which is acceptable only because the prototype holds simulated data and the owner's own test messages, and visitors can't type anything.
