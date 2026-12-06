# Free tiers for hosting and model APIs

Ticket: [#14](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14) · Researched: 2026-12-06

## Question

The project is written as if every service were paid, but its public prototype must run at zero cost. Which free tiers can host an always-on backend (API, scheduler, worker, PostgreSQL), a Next.js frontend and binary files, and which free model APIs can stand in for the paid providers of [ADR 0006](../adr/0006-provisional-llm-provider-per-role.md)?

This file complements [serving-storage-hosting.md](serving-storage-hosting.md), which compared paid options. Every fact below comes from the provider's own pages, opened on 2026-12-06. Free tiers change often; re-check before relying on a number.

## Summary

- **Only one free host stays on.** Oracle Cloud Always Free gives Ampere A1 capacity of 2 OCPU and 12 GB RAM in total, 200 GB of block storage and 10 TB of egress a month, in the home region only. EU home regions include Milan, Marseille, Paris, Madrid and Frankfurt [1][2][3]. Oracle "may reclaim" an Always Free instance whose CPU (95th percentile), network and memory stay under 20 % for 7 days [1]. A card is normally required at sign-up [2]. Oracle's managed PostgreSQL is not part of Always Free, so Postgres has to run on the VM [4].
- **Every free PaaS sleeps or expires:**
  - Render free web services spin down after 15 minutes without traffic, and its free Postgres expires after 30 days [9].
  - Koyeb's free service scales to zero after 1 hour and has no workers [11][12].
  - Railway's free services sleep after 5–10 minutes [16].
  - The AWS free plan closes the account after 6 months or when its credits run out [6][7].
  - Google's free e2-micro exists only in US regions [5].
- **Free managed Postgres is unsuitable for an always-on worker.**
  - Neon Free scales to zero after 5 minutes, and that cannot be turned off. LISTEN/NOTIFY does not work through its pooler [18][19][26].
  - Supabase Free pauses projects after a week of inactivity [21], and TimescaleDB is deprecated there on Postgres 17 [23].
- **Frontend.** Vercel Hobby is for "personal or non-commercial use" [30]. Its functions, and so any SSE stream they serve, stop after 300 s [31][33]. The browser must therefore stream live events from the backend, not through Vercel.
- **Files.** Cloudflare R2 gives 10 GB-month free with no egress fees [41].
- **Heartbeats.** Healthchecks.io's free plan has 20 checks [50]. UptimeRobot's free plan has no heartbeat checks [52].
- **LangSmith Developer is free:** 1 seat, 5k base traces a month, 14-day retention. EU instances are available on free plans [46][47][49].
- **No free model API runs the full workload.**
  - GitHub Models was retired on 2026-07-30 [57].
  - Mistral and Anthropic have no free API [63][65].
  - Gemini's free tier is generous, but its data "is used to improve our products" and may be read by human reviewers [58][59].
  - Groq's free gpt-oss models offer strict tool calling and are contractually excluded from training, but the published limits are about 200K tokens a day and 8K tokens a minute [60][61][62].

## Findings

### 1. Always-on compute

| Option | Free allowance | Breaks an always-on alerting service because… | Src |
|---|---|---|---|
| Oracle Always Free (A1) | 2 OCPU / 12 GB total, 200 GB block, 10 TB egress, EU home regions | Idle reclamation after 7 days under 20 %; occasional "out of host capacity" in a region; one region only | [1][2][3] |
| Render free | 750 instance-hours, no disk, no workers or cron | Spins down after 15 min; Postgres expires after 30 days | [9][10] |
| Koyeb free | 1 web service, 0.1 vCPU, 512 MB | Scales to zero after 1 h; no workers; card required | [11][12][14] |
| Fly.io | $5/month usage credit with a card | Managed Postgres pauses after 15 min idle; not free without a card | [15] |
| Railway free | $5 credit/month, 3 services | Sleeps after 5–10 min | [16] |
| AWS free plan | $100 credit plus up to $100 earned | Account closes after 6 months or when credits are spent | [6][7] |
| Google Cloud | one e2-micro | US regions only; 1 GB RAM | [5] |

Upgrading an Oracle tenancy to Pay-As-You-Go keeps Always Free resources free and is Oracle's suggested route out of capacity shortages [1]. Whether it also exempts instances from idle reclamation is **not verified**.

### 2. Managed Postgres

| | Neon Free | Supabase Free | Aiven Free |
|---|---|---|---|
| Storage | 1 GB per project [18] | 500 MB [21] | 1 GB [24] |
| Idle behaviour | Scale-to-zero after 5 min, cannot be disabled [19][20] | Paused after 1 week [21][22] | May be powered off, period not stated [25] |
| LISTEN/NOTIFY | Not through the pooler; direct connection only [26] | Not verified | Not verified |
| TimescaleDB | Apache-2 features only, no compression [27] | Deprecated on PG17 [23] | Not verified |

### 3. Frontend, files, schedules and heartbeats

| Item | Fact | Src |
|---|---|---|
| Vercel Hobby | Personal or non-commercial use only; function max duration 300 s, which also bounds SSE; cron at most daily | [30][31][33][35] |
| Netlify free | All sites pause when the 300 monthly credits run out | [38][39] |
| Cloudflare R2 | 10 GB-month, 1M Class A and 10M Class B operations free; no egress fees; EU jurisdiction option | [41][42] |
| GitHub Actions schedules | Every 5 min at most; may be delayed or dropped; disabled after 60 days without repository activity | [44] |
| Healthchecks.io | 20 checks free, cron-expression schedules | [50][51] |
| UptimeRobot free | 50 monitors at 5-min interval; heartbeat monitoring excluded | [52][53] |
| LangSmith Developer | 1 seat, 5k base traces/month (HTTP 429 beyond without a card), 14-day retention; EU instance on all plans | [46][47][49] |
| WhatsApp Cloud API | 1,000 free service messages per number per month; utility messages charged again since 2026-10-01; Tunisia billed at the "Rest of Africa" rate | [56] |

### 4. Free model APIs

| Provider | Free models | Limits | Data use | Strict tools / schema | OpenAI-compatible | Src |
|---|---|---|---|---|---|---|
| GitHub Models | None: retired 2026-07-30 | — | — | — | — | [57] |
| Google Gemini API | Flash and Flash-Lite generations, Gemma; Pro tiers not free | Shown only in AI Studio (**not verified**) | Free tier "used to improve our products"; human reviewers may read inputs and outputs | Output constrained to a schema, but some keywords are dropped; validate values | Chat Completions only, in beta | [58][59][66] |
| Groq | `openai/gpt-oss-120b`, `gpt-oss-20b`, Qwen, Llama | gpt-oss: 30 RPM, 1K RPD, 8K TPM, 200K TPD (published as base limits; whether these are the free plan's is **not verified**) | "Not permitted to use Inputs or Outputs for training"; logs up to 30 days, ZDR available | `strict: true` with constrained decoding on gpt-oss | Yes, including a beta Responses API without `store` | [60][61][62][67] |
| Mistral | No free API usage (HTTP 402 without credits) | — | Free mode may train unless opted out | — | — | [63] |
| OpenRouter | 26 `:free` models, no gpt-oss | 50 requests/day under $10 of credits | Per-provider | Model-dependent | Chat Completions | [64] |
| OpenAI | No general free tier; complimentary tokens only in exchange for data sharing, after a purchase | — | Shared data informs training | Native | Native | [68] |
| Anthropic | "No free tier or self-serve trial" | — | — | — | — | [65] |

## Implications for this project

1. **The prototype backend runs on one Oracle Always Free VM.** It is the only free option that stays awake for a 03:00 oxygen alarm. The VM must be protected against reclamation and loss: nightly backups off the VM, and the Pay-As-You-Go upgrade.
2. **Postgres and TimescaleDB are self-hosted on that VM.** No free managed Postgres offers an always-on connection with TimescaleDB's compression and continuous aggregates. Self-hosting is also what the TimescaleDB licence allows.
3. **The frontend can live on Vercel Hobby, but live events cannot pass through it.** The browser opens its SSE stream directly to the API on the VM.
4. **Binary files go to R2.** The same S3 API works for the prototype and a paid target.
5. **The free model profile needs two vendors to keep the fallback chain of [ADR 0007](../adr/0007-provider-fallback-and-fallback-verdict.md) alive at zero cost.**
   - Gemini has the volume but trains on prompts. That is acceptable only while the prototype holds simulated data and the owner's own test messages.
   - Groq has the privacy terms and strict tools but too little volume to be primary.
6. **Visitors must not spend the free model quota.** A public "play scenario" button has to replay recorded runs rather than start the agent.

## Not verified

- Whether Oracle idle reclamation stops or terminates an instance, and whether Pay-As-You-Go tenancies are exempt.
- Current A1 capacity in the Milan, Marseille, Frankfurt and Madrid regions.
- Gemini free-tier rate limits for the Flash models.
- Whether Groq's published limits table is the free plan or the Developer plan.
- Tunisia as a supported country for Groq.
- How well any free model handles Darja.
- LangSmith alert availability on the Developer plan.
- The exact WhatsApp utility rate for +216.
- Oracle's marketing pages (`oracle.com/cloud/free` and its FAQ) returned HTTP 403, so Oracle facts come from `docs.oracle.com`.

## Sources

1. Oracle — Always Free resources. https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm
2. Oracle — Oracle Cloud Free Tier. https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm
3. Oracle — Regions and availability domains. https://docs.oracle.com/en-us/iaas/Content/General/Concepts/regions.htm
4. Oracle — Migrate PostgreSQL with rclone (Always Free note). https://docs.oracle.com/en/learn/migrate-postgres-with-rclone/index.html
5. Google Cloud — Free cloud features. https://docs.cloud.google.com/free/docs/free-cloud-features
6. AWS — Free Tier. https://aws.amazon.com/free/
7. AWS — Free tier plans. https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
8. AWS — EC2 free tier usage. https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html
9. Render — Deploy for free. https://render.com/docs/free
10. Render — Regions. https://render.com/docs/regions
11. Koyeb — Instances. https://www.koyeb.com/docs/reference/instances
12. Koyeb — Pricing. https://www.koyeb.com/pricing
13. Koyeb — Databases. https://www.koyeb.com/docs/databases
14. Koyeb — Pricing FAQ. https://www.koyeb.com/docs/faqs/pricing
15. Fly.io — Pricing. https://docs.fly.io/about/pricing
16. Railway — Pricing. https://railway.com/pricing
17. Railway — Deployment regions. https://docs.railway.com/reference/deployment-regions
18. Neon — Pricing. https://neon.com/pricing
19. Neon — Plans. https://neon.com/docs/introduction/plans
20. Neon — Scale to zero. https://neon.com/docs/introduction/scale-to-zero
21. Supabase — Pricing. https://supabase.com/pricing
22. Supabase — Upgrading. https://supabase.com/docs/guides/platform/upgrading
23. Supabase — TimescaleDB extension. https://supabase.com/docs/guides/database/extensions/timescaledb
24. Aiven — Pricing. https://aiven.io/pricing
25. Aiven — Free plan. https://aiven.io/docs/platform/concepts/free-plan
26. Neon — Connection pooling. https://neon.com/docs/connect/connection-pooling
27. Neon — Supported extensions. https://neon.com/docs/extensions/pg-extensions
28. Neon — Regions. https://neon.com/docs/introduction/regions
29. Supabase — Regions. https://supabase.com/docs/guides/platform/regions
30. Vercel — Terms of service. https://vercel.com/legal/terms
31. Vercel — Hobby plan. https://vercel.com/docs/plans/hobby
32. Vercel — Fair use guidelines. https://vercel.com/docs/limits/fair-use-guidelines
33. Vercel — Streaming functions. https://vercel.com/docs/functions/streaming-functions
34. Vercel — Limits. https://vercel.com/docs/limits
35. Vercel — Cron jobs usage and pricing. https://vercel.com/docs/cron-jobs/usage-and-pricing
36. Cloudflare — Workers limits. https://developers.cloudflare.com/workers/platform/limits/
37. Cloudflare — Pages limits. https://developers.cloudflare.com/pages/platform/limits/
38. Netlify — Credit-based pricing plans. https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/
39. Netlify — How credits work. https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/
40. Netlify — Functions configuration. https://docs.netlify.com/build/functions/configuration.md
41. Cloudflare — R2 pricing. https://developers.cloudflare.com/r2/pricing/
42. Cloudflare — R2 data location. https://developers.cloudflare.com/r2/reference/data-location/
43. Cloudflare — R2 get started. https://developers.cloudflare.com/r2/get-started
44. GitHub — Events that trigger workflows (schedule). https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
45. GitHub — Actions billing. https://docs.github.com/en/billing/concepts/product-billing/github-actions
46. LangChain — LangSmith pricing. https://www.langchain.com/pricing
47. LangSmith — Usage and billing. https://docs.langchain.com/langsmith/usage-and-billing
48. LangSmith — Alerts. https://docs.langchain.com/langsmith/alerts
49. LangSmith — Regions FAQ. https://docs.langchain.com/langsmith/regions-faq
50. Healthchecks.io — Pricing. https://healthchecks.io/pricing/
51. Healthchecks.io — Configuring checks. https://healthchecks.io/docs/configuring_checks/
52. UptimeRobot — Pricing. https://uptimerobot.com/pricing/
53. UptimeRobot — Pricing (text). https://uptimerobot.com/pricing.md
54. Better Stack — Pricing. https://betterstack.com/pricing
55. Better Stack — Better Stack vs Healthchecks.io. https://betterstack.com/community/comparisons/better-stack-vs-healthchecks-io/
56. Meta — WhatsApp Business Platform pricing. https://developers.facebook.com/docs/whatsapp/pricing
57. GitHub — "GitHub Models is now retired" (2026-07-30). https://github.blog/changelog/2026-07-30-github-models-is-now-retired/
58. Google AI Studio — Gemini API pricing. https://aistudio.google.com/docs/pricing
59. Google AI Studio — Gemini API additional terms. https://aistudio.google.com/docs/terms
60. Groq — Rate limits. https://console.groq.com/docs/rate-limits
61. Groq — Services agreement. https://console.groq.com/docs/legal/services-agreement
62. Groq — Structured outputs. https://console.groq.com/docs/structured-outputs
63. Mistral — AI Studio tiers. https://docs.mistral.ai/deployment/ai-studio/tier
64. OpenRouter — API limits. https://openrouter.ai/docs/api/reference/limits
65. Anthropic — Claude API pricing. https://platform.claude.com/docs/en/about-claude/pricing
66. Google AI Studio — Structured output. https://aistudio.google.com/docs/structured-output
67. Groq — Responses API. https://console.groq.com/docs/responses-api
68. OpenAI — Sharing eligible API inputs and outputs with OpenAI. https://help.openai.com/en/articles/10306912-sharing-eligible-api-inputs-and-outputs-with-openai
