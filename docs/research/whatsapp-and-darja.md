# WhatsApp delivery and Tunisian Darja support

Ticket: [#5](https://github.com/mc2068/tunisia-fishfarm-ai/issues/5). Sources were read on 2026-12-05; prices and platform rules change often, so re-check them before relying on figures.

## 1. Question

How can the system reach Tunisian farm managers on WhatsApp, and how well can current language models understand and write Tunisian Darja?

## 2. Summary

- **Integration path.** Use Meta's WhatsApp Cloud API directly, both for development and production. Development can start on the test business phone number that Meta generates during setup, with no business verification. Production needs a business portfolio, a dedicated phone number that is not already on WhatsApp, approved French utility templates for alerts sent outside the 24-hour customer service window, recorded opt-in from each farm manager, and a webhook that checks the `X-Hub-Signature-256` HMAC. Twilio adds a $0.005 fee per message in each direction and still requires Meta business verification before production, so it brings little for this project. Its sandbox is a usable fallback for quick demos.
- **Cost for Tunisia.** Tunisia is billed at Meta's "Rest of Africa" rate: $0.004 per delivered utility template and $0.0225 per marketing template (USD list rates from 1 October 2026). Inbound messages are not charged, and each number gets 1,000 free service messages a month. Expected cost at pilot scale is negligible.
- **Fallback channel.** The Telegram Bot API is free and quick to set up, but a bot cannot message a farm manager until the manager has started the chat.
- **Darja.** Frontier proprietary models can usually *understand* Darja, including Arabizi and French code-switching, well enough to work out what a reply means. They are much less reliable at *writing* real Tunisian Arabic, and LLM judges overrate how Tunisian their output is. Open models of 7 to 13B parameters lag far behind. Recommendation: send verdicts in French, read Darja replies with a frontier model, and confirm intent through fixed choices before acting.

## 3. Findings

### 3.1 WhatsApp Cloud API (Meta)

**Development setup.**
- Getting started needs a Meta developer account, an app created with the "Connect with customers through WhatsApp" use case, and a business portfolio. API Setup then provides a test "From" number and the `hello_world` template [[1]](#sources).
- The temporary access token used for the first send "expires quickly and is not suitable for development purposes". Meta recommends a system user with a permanent token instead [[1]](#sources).
- When the Get Started steps are completed, "a test business phone number is generated and registered for you automatically" [[2]](#sources).
- Business verification is not a prerequisite for setup. The platform requires a business portfolio, and verification "factors into improved functionality" such as higher limits [[3]](#sources).

**Production phone number.**
- The number must have a country and area code, must be able to receive SMS or voice calls for verification, and "Numbers already in use with WhatsApp cannot be registered unless they are deleted first" [[2]](#sources).
- New business portfolios can register at most two phone numbers. The cap rises to 20 after business verification, or once the portfolio reaches a messaging limit of 2,000 [[2]](#sources).
- A display name must be provided at registration. It is verified automatically when the number reaches a higher messaging limit [[4]](#sources).

**Messaging limits.**
- "Newly created business portfolios have a messaging limit of 250." The limit counts messages sent outside a customer service window [[5]](#sources).
- There are three ways to reach 2,000: business verification, partner verification, or sending 2,000 delivered high-quality template messages outside service windows within 30 days. Higher limits then scale automatically with quality and usage [[5]](#sources).

**Customer service window and templates.**
- "When a WhatsApp user messages you or calls you, a 24-hour timer called a customer service window starts." The timer resets on each new user message. Non-template (service) messages can only be sent while the window is open [[6]](#sources).
- "Template messages are the only type of message that can be sent to WhatsApp users outside of a customer service window" [[7]](#sources).
- Templates are reviewed automatically, and "Review can take up to 24 hours". Only `APPROVED` templates can be sent [[7]](#sources).
- Meta does not translate template text, so each language is a separate template that counts toward the template limit [[7]](#sources).
- Template languages include French (`fr`) and several Arabic locales (`ar_EG`, `ar_AE`, `ar_LB`, `ar_MA`, `ar_QA`). The supported-languages list has no Tunisian Arabic locale [[8]](#sources).
- A template qualifies as **utility** if it is non-promotional and either "specific to or requested by the user" or "essential or critical to the user (for example, to ensure user safety)". Mixed promotional content is classed as marketing [[9]](#sources).
- Meta can move a template from utility to marketing, normally with one day's notice. The template stays approved and is billed at the new category, a `template_category_update` webhook reports the change, and the business has 60 days to appeal [[9]](#sources).
- A send outside the window without a template fails with error `131047`: "More than 24 hours have passed since the recipient last replied" [[10]](#sources).

**Interactive replies.**
- Interactive reply-button messages offer "up to three predefined replies", with button labels of at most 20 characters. A tap sends a messages webhook that includes the tapped button's ID [[11]](#sources).
- Templates can carry up to 10 quick-reply buttons [[12]](#sources).

**Opt-in.**
- "Businesses are required to obtain opt-in before messaging people on WhatsApp." The opt-in must clearly name the business. The collection method (website, SMS, IVR, in person or on paper) is left to the business [[13]](#sources).

**Webhooks.**
- Meta verifies the endpoint with a GET request carrying `hub.mode=subscribe`, `hub.challenge` and `hub.verify_token`. The endpoint must answer 200 with the `hub.challenge` value [[14]](#sources).
- Each POST carries `X-Hub-Signature-256: sha256=<hash>`, an HMAC-SHA256 of the request body keyed with the app secret [[14]](#sources).
- The endpoint needs a valid TLS certificate, and "Self-signed certificates are not supported". Mutual TLS is optional [[14]](#sources).
- Payloads can be up to 3 MB. Failed deliveries are retried for up to 7 days, so duplicate notifications can occur. Some webhooks are not sent while the app is in Dev mode [[15]](#sources).

### 3.2 Pricing for Tunisia (Meta)

- Meta has charged per delivered message since 1 July 2025 and does not charge for user-to-business messages [[6]](#sources).
- Tunisia (+216) is mapped to the "Rest of Africa" pricing region [[6]](#sources).
- From 1 October 2026, service messages are free up to 1,000 per business phone number per month. They are charged from the 1,001st, and utility templates sent inside an open service window are no longer free [[6]](#sources).
- The USD list-rate card linked from the pricing page, effective 1 October 2026, gives these "Rest of Africa" rates per delivered message [[6]](#sources):

  | Marketing | Utility | Authentication | Service (after free tier) |
  |---|---|---|---|
  | $0.0225 | $0.004 | $0.004 | $0.004 |

- The rate changes announced for 1 January 2027 list USD decreases only for India and Indonesia [[6]](#sources).

### 3.3 Twilio as a provider

- **Sandbox.** It uses a shared number (`+14155238886`). Each user joins by sending `join <code>`, and "The Sandbox session expires three days after joining" [[16]](#sources).
- **Sandbox limits.** Business-initiated messages can only use pre-approved templates, the number sends at most one message every three seconds, and the sandbox is "for testing and discovery purposes only" [[16]](#sources).
- **Pricing.** "Twilio's per-message fee for WhatsApp is $0.005, inbound or outbound." Meta's template fees are passed through on top [[17]](#sources).
- **Production.** A production sender needs admin access to a Meta business portfolio and a number not already on WhatsApp. Twilio states that "you must complete business verification on Meta before you can move into production", which can take weeks. A sender whose display name is rejected is capped at 250 business-initiated messages per 24 hours [[18]](#sources).
- **Webhook signing.** Requests are signed in `X-Twilio-Signature`. The default is HMAC-SHA1 with the account auth token, computed over the URL plus the sorted POST parameters. Twilio advises using its SDK validators rather than custom code [[19]](#sources).

### 3.4 Telegram Bot API as a fallback

- "Bots can't start conversations with users. A user must either add them to a group or send them a message first." Bots also "do not need a phone number to set up" [[20]](#sources).
- "By default, bots are able to message their users at no cost." Limits are about one message per second per chat and roughly 30 messages per second for broadcasts [[21]](#sources).
- Updates arrive by long polling (`getUpdates`) or by webhook. Webhooks can use ports 443, 80, 88 or 8443, self-signed certificates are allowed if uploaded, and a `secret_token` is echoed in the `X-Telegram-Bot-Api-Secret-Token` header [[22]](#sources).

### 3.5 LLMs and Tunisian Darja

**What Darja looks like in text.** Tunisian Arabic has no standard writing system. Arabic script and Latin script ("Arabizi" or "Tunizi") are both used, often mixed in one message, and the dialect borrows heavily from French [[23]](#sources). Code-switched Tunisian speech in the TunSwitch corpus is about 13.9% French and 13.3% English words, and "the Tunisian dialect does not have clear spelling conventions" [[28]](#sources).

**Generation (TounsiBench, EMNLP 2025, peer-reviewed).**
- The benchmark has 744 Tunisian instructions, 417 crowdsourced from native speakers and 327 translated. Ten LLMs were each told to answer strictly in Tunisian Arabic [[23]](#sources).
- Models: GPT-4o, GPT-4o-mini, GPT-4, GPT-3.5 Turbo, Llama-3.3-70B, Llama-3.1-8B, Aya-23-8B, Jais-13B-chat, SILMA-9B and Mixtral-8x7B [[23]](#sources).
- The authors conclude that "most of the LLMs that were evaluated struggle with recognizing and properly responding in Tunisian Arabic" [[23]](#sources).
- Human ratings of Tunisian usage, on a 0 to 2 scale [[23]](#sources):

  | Model | Human score (out of 2) |
  |---|---|
  | GPT-4o | 1.80 |
  | GPT-4o-mini | 1.68 |
  | GPT-4 | 1.24 |
  | Llama-3.3-70B | 1.15 |
  | GPT-3.5 | 1.13 |
  | SILMA-9B | 0.96 |
  | Aya-23-8B | 0.79 |
  | Llama-3.1-8B | 0.77 |
  | Mixtral-8x7B | 0.41 |
  | Jais-13B-chat | 0.36 |

- Mixtral-8x7B was flagged 30 times out of 180 for replies that were neither MSA nor Tunisian [[23]](#sources).
- **LLM judges overrate Tunisian output.** GPT-4o as judge scored GPT-4's Tunisian usage 0.36 points above the human score, and Cohen's kappa with human annotators was only 0.18 to 0.31. The judge LLMs ranked models in the same order as the humans but "systematically overestimate their proficiency in the Tunisian dialect" [[23]](#sources).
- The study covers Arabic script only. The authors list Latin-script and mixed-script Tunisian as a limitation [[23]](#sources).

**Understanding of Arabizi (pilot study, arXiv, not peer-reviewed).**
- The dataset is 100 Tunizi social-media comments, annotated by one person, with model versions as of November 2025. The author describes it as a pilot and calls the results "indicative rather than statistically conclusive" [[24]](#sources).

  | Task (metric) | Best results | Weakest results |
  |---|---|---|
  | Tunizi to Arabic script (character error rate, lower is better) | Gemini 2.5 Flash 0.15, Claude Sonnet 4.5 0.19, DeepSeek-R1 0.21 | Mixtral 8x22B 1.29, Qwen 3 3.16 |
  | Translation to English (BERTScore F1) | Gemini 0.91; Claude, GPT-4o Mini and DeepSeek 0.90 | Grok 3, Mixtral, Qwen 0.85 |
  | Sentiment (accuracy) | GPT-4o Mini 0.60, Claude Sonnet 4.5 0.58 | Mixtral 8x22B and Qwen 3 0.44 |

- The strongest models still "occasionally normalize dialectal expressions into Modern Standard Arabic" [[24]](#sources).

**Related dialect evidence.**
- AL-QASIDA (arXiv preprint) evaluated nine LLMs on eight Arabic dialects, including Algerian and Moroccan but not Tunisian. LLMs generated dialect less well than they understood it, mostly because they defaulted to MSA. Few-shot examples improved dialect fidelity [[25]](#sources).
- DialectalArabicMMLU (LREC 2026) does not include Tunisian [[26]](#sources).

**Tunisian datasets and models.**
- TUNIZI: 9,210 Tunisian Arabizi YouTube comments labelled for sentiment, 47% positive and 53% negative [[27]](#sources).
- TunSwitch: code-switched Tunisian–French–English speech for ASR, with about 8 h 15 min of training audio. Best code-switched word error rate was 29.47%, and data and models are publicly released [[28]](#sources).
- TunBERT: a BERT-style Tunisian encoder evaluated on sentiment, dialect identification and reading comprehension. It is a classifier backbone, not a chat model [[29]](#sources).
- Labess-7b-chat (Linagora): an Apache-2.0 Tunisian chat model built on Jais-adapted-7B. Its model card reports no evaluation results [[30]](#sources).

## 4. Implications for this project

**Channel decision.**
1. **Development: Meta Cloud API test number.** Use the test number with a system-user token and the managers' own phones as test recipients. Build the webhook (verification handshake plus `X-Hub-Signature-256` check) from day one, since production uses the same contract. Keep the Twilio sandbox only as a backup for a quick demo; its three-day sessions and shared number rule it out for anything longer.
2. **Production: Meta Cloud API direct.** Twilio would add $0.005 per message each way and still require Meta business verification, so a BSP is not worth it unless managed support is wanted. The 250-unique-user limit is far above a pilot with a handful of farm managers. Business verification can therefore wait until scale or a second number is needed, but it takes weeks, so start it early.
3. **Alerts are templates.** A *warn* verdict at 02:15 will usually fall outside any open service window, so alerts must go out as pre-approved utility templates in French (`fr`). Keep alert templates strictly factual (cage, parameter, verdict, confidence, one link or reply button) so they stay in the utility category under the "essential or critical … user safety" clause. Handle the `template_category_update` webhook in case Meta reclassifies one.
4. **Liaison replies are service messages.** When a manager replies, the 24-hour window opens and the liaison can answer freely. The first 1,000 service messages a month per number are free, then $0.004 each.
5. **Cost is not a constraint.** Even 1,000 utility alerts a month costs about $4 at the Rest of Africa list rate.
6. **Fallback: Telegram.** Design the delivery layer as a thin adapter (send alert, receive reply), so a Telegram bot can replace WhatsApp if Meta onboarding stalls. The onboarding step must then include the manager starting the bot.
7. **Opt-in and record-keeping.** Record each farm manager's opt-in (date, method, wording naming the project) before the first template is sent. A paper or in-person form is acceptable.

**Darja decision.**
1. **Write in French, not Darja.** The best measured model reached 1.80 of 2 for Tunisian usage, most models scored far lower, and automated judges overrate dialect quality. Generated Darja would be an unverified risk in a safety alert. French is also the only template language that fits; Meta has no Tunisian Arabic locale.
2. **Read Darja with a frontier model.** Replies may arrive in Arabic script, Arabizi or mixed with French. Route them to a frontier proprietary model (the Gemini, Claude and GPT families scored best in the pilot study) rather than a small open model, and use few-shot examples of real farm replies.
3. **Confirm before acting.** The liaison should map a free-text reply to a small set of intents (explain this verdict, start a fresh check, acknowledge, other) and echo its reading back in French. Where possible, offer reply buttons, either in the alert template or as an interactive message inside the window, so the main actions never depend on parsing Darja. Ambiguous replies get a clarifying question, not an action.
4. **Build a small Tunisian eval set.** Collect real or role-played farm-manager replies in Arabic script, Arabizi and code-switched French, labelled by a native speaker. Use them to regression-test intent detection. Do not use an LLM as the sole judge of Darja quality.
5. **Voice notes are out of scope for now.** Tunisian code-switched speech recognition is still at roughly 30% word error rate on TunSwitch, so voice replies should get a French text fallback ("please reply in text or with a button") until this is evaluated.

**Not verified.**
- Current Meta pages do not state how many recipient numbers the test business number may message, or whether test messages are free. Confirm this in API Setup.
- The ESPRIT Derja model card returned HTTP 401 and was not reviewed.
- No study was found that measures LLM *generation* of Darja in Arabizi.

## 5. Sources

<a id="sources"></a>

1. Meta, "WhatsApp Cloud API Get Started" — https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started.md
2. Meta, "Business phone numbers" — https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers.md
3. Meta, "About the WhatsApp Business Platform" — https://developers.facebook.com/documentation/business-messaging/whatsapp/about-the-platform
4. Meta, "Display names" — https://developers.facebook.com/documentation/business-messaging/whatsapp/display-names.md
5. Meta, "Messaging limits" — https://developers.facebook.com/documentation/business-messaging/whatsapp/messaging-limits.md
6. Meta, "Pricing on the WhatsApp Business Platform" (including the linked USD list-rate card effective 1 October 2026) — https://developers.facebook.com/docs/whatsapp/pricing
7. Meta, "Templates overview" — https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/overview.md
8. Meta, "Supported languages" — https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/supported-languages
9. Meta, "Template categorization" — https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization.md
10. Meta, "WhatsApp error codes" — https://developers.facebook.com/documentation/business-messaging/whatsapp/support/error-codes
11. Meta, "Interactive reply buttons messages" — https://developers.facebook.com/docs/whatsapp/cloud-api/messages/interactive-reply-buttons-messages/
12. Meta, "Template components" — https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/components.md
13. Meta, "Get opt-in for WhatsApp" — https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in.md
14. Meta, "Create a webhook endpoint" — https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint.md
15. Meta, "Set up webhooks" — https://developers.facebook.com/docs/whatsapp/cloud-api/guides/set-up-webhooks
16. Twilio, "Twilio Sandbox for WhatsApp" — https://www.twilio.com/docs/whatsapp/sandbox
17. Twilio, "WhatsApp pricing" — https://www.twilio.com/en-us/whatsapp/pricing
18. Twilio, "WhatsApp Self Sign-up" — https://www.twilio.com/docs/whatsapp/self-sign-up
19. Twilio, "Webhooks security" — https://www.twilio.com/docs/usage/webhooks/webhooks-security
20. Telegram, "Bots: An introduction for developers" — https://core.telegram.org/bots
21. Telegram, "Bots FAQ" — https://core.telegram.org/bots/faq
22. Telegram, "Telegram Bot API" — https://core.telegram.org/bots/api
23. S. Ben Hassine, A. Arrak, M. Addhoum, S. R. Wilson, "TounsiBench: Benchmarking Large Language Models for Tunisian Arabic", EMNLP 2025 — https://aclanthology.org/2025.emnlp-main.1756/ (PDF: https://aclanthology.org/2025.emnlp-main.1756.pdf)
24. M. Mahdi, "How Well Do LLMs Understand Tunisian Arabic?", arXiv:2511.16683, 2025 — https://arxiv.org/abs/2511.16683
25. N. R. Robinson, S. Abdelmoneim, K. Marchisio, S. Ruder, "AL-QASIDA: Analyzing LLM Quality and Accuracy Systematically in Dialectal Arabic", arXiv:2412.04193 — https://arxiv.org/abs/2412.04193
26. M. H. Altakrori, N. Habash et al., "DialectalArabicMMLU: Benchmarking Dialectal Capabilities in Arabic and Multilingual Language Models", arXiv:2510.27543 (LREC 2026) — https://arxiv.org/abs/2510.27543
27. C. Fourati, A. Messaoudi, H. Haddad, "TUNIZI: a Tunisian Arabizi sentiment analysis Dataset", arXiv:2004.14303 — https://arxiv.org/abs/2004.14303
28. A. A. Ben Abdallah, A. Kabboudi, A. Kanoun, S. Zaiem, "Leveraging Data Collection and Unsupervised Learning for Code-switched Tunisian Arabic Automatic Speech Recognition", arXiv:2309.11327 — https://arxiv.org/abs/2309.11327
29. A. Messaoudi et al., "TunBERT: Pretrained Contextualized Text Representation for Tunisian Dialect", arXiv:2111.13138 — https://arxiv.org/abs/2111.13138
30. Linagora, "Labess-7b-chat" model card — https://huggingface.co/linagora/Labess-7b-chat
