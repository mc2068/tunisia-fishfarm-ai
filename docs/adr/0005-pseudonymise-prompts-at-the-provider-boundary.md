# 0005. Pseudonymise prompts at the provider boundary

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose the LLM provider and agent framework](https://github.com/mc2068/tunisia-fishfarm-ai/issues/13)

## Context

Every hosted provider under consideration processes requests outside Tunisia: OpenAI, Anthropic and Mistral, and hosted open-weight APIs. Tunisia's Loi organique 2004-63 restricts transfers of personal data abroad ([#7](https://github.com/mc2068/tunisia-fishfarm-ai/issues/7)). What a real deployment would need for compliance (INPDP authorisation, the art. 22 residency requirement) is already listed under *Not yet specified* on the map.

What reaches a model:

- **Not personal data:** sensor readings, public ocean and weather data, official notices, evidence and verdicts.
- **Personal data:** the farm manager's and the backup contact's names and phone numbers, and the text of their WhatsApp messages to the liaison.

The provider terms reviewed on 2026-12-05 ([llm-and-agent-framework.md §2.6](../research/llm-and-agent-framework.md)) say:

- None of the three providers trains on API data by default.
- Logs are kept for about 30 days.
- Zero data retention (ZDR) is available on approval.
- The OpenAI Responses API stores application state for 30 days unless `store: false` is set.
- Regional endpoints (EU or US) do not keep data in Tunisia.

## Options considered

1. **No boundary in the MVP.** The MVP runs on scenario and demo data, so nothing real crosses the border. But the rule would then be designed later, under pressure, and every prompt template would assume real identities.
2. **Keep the liaison in Tunisia or self-hosted.** Run open weights on infrastructure the project controls. This is the only option that keeps message text in the country. But capable models need multi-GPU servers (§2.8), which is a project of its own for a solo MVP.
3. **Regional endpoints.** EU or US processing at about 10 % extra. This changes where the data goes abroad, not whether it does.
4. **Pseudonymise at the boundary.** A single module through which every model call passes replaces known identifiers with opaque ids before the prompt is sent, and restores them in the reply. Message text still crosses the border.

## Decision

Option 4.

- **Replaced before any prompt:** names of people, phone numbers and farm names. They become opaque, stable ids, such as `person:3f9a` and `farm:b21c`.
- **Phone numbers never reach a model.** They are only used by the messaging layer.
- **What still crosses the border:** cage and bay coordinates, readings and evidence, which are not personal, and the text of the farm manager's messages.
- **Known names are scrubbed from message text** using the farm's contact list. Other free text in a message is sent as written.
- **No provider-side state.** Requests set `store: false` (or the provider's equivalent). Conversation and investigation state live in the project database.
- **ZDR is requested** from the primary provider and the fallback provider ([ADR 0007](0007-provider-fallback-and-fallback-verdict.md)). It is used where it is granted.
- **The same boundary applies to traces.** The tracing backend chosen in [#14](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14) receives prompts only in pseudonymised form, or runs where the law allows the raw form.

## Consequences

- Privacy is a property of one module, so it can be reviewed and tested. A test can assert that no outgoing request contains a phone number or a contact name from the fixtures.
- Changing provider, or falling back to the second vendor, does not change what leaves the system.
- This is **not** compliance. Message text is still personal data processed abroad. The map's *Not yet specified* entry on Loi 2004-63 remains open for any real deployment.
- Pseudonymisation is applied to the conversation before it is sent. A reply must be de-pseudonymised before it is sent to the farm manager, and any id that cannot be resolved is a bug to log, never text to send.
- Free text can still name a third party the contact list does not know. This residual risk is accepted for the MVP.

## In brief

Keeping personal data in Tunisia would mean self-hosting a large model, which is out of proportion for this MVP. So data leaving the country is minimised by design instead. No name or phone number reaches any provider, nothing is stored on the provider's side, and zero retention is requested. The ADR says plainly that this reduces exposure but is not legal compliance, which stays an open question for a real deployment.
