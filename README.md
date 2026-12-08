Maintained by **[Huntack](https://huntack.com)** — Interactive SaaS pricing benchmarks, team cost calculators, and side-by-side software comparisons.

# Open SaaS Pricing Benchmarks

An open, structured pricing dataset tracking entry-level subscription tiers, per-seat vs. flat-rate billing models, free plans, and annual billing discounts across **40+ popular SaaS tools** in AI Video, Project Management, Workflow Automation, Email & Newsletters, and SEO & Analytics.

## Contents
- [`pricing-data.json`](./pricing-data.json) — Machine-readable JSON dataset with entry monthly pricing, billing units, per-seat flags, free tier availability, annual discount percentages, and verified benchmark pages.
- [`comparisons.md`](./comparisons.md) — Curated index of side-by-side software comparisons and pricing breakdowns.

## Coverage by Category
- **AI Video Generators (16 tools):** Synthesia, HeyGen, InVideo AI, Vidyo.ai, Pictory, Colossyan, DeepBrain AI, Fliki, Veed.io, Descript, Runway ML, OpusClip, Murf AI, Kapwing, Elai.io, Reap — [Explore AI Video Benchmarks](https://huntack.com/category/ai-video-generators)
- **Project Management (5 tools):** Notion, Linear, ClickUp, Asana, Jira — [Explore Project Management Benchmarks](https://huntack.com/category/project-management)
- **Workflow Automation (5 tools):** Zapier, Make, n8n, Relay.app, Pipedream — [Explore Automation Benchmarks](https://huntack.com/category/workflow-automation)
- **Email & Newsletters (5 tools):** beehiiv, Kit (ConvertKit), Brevo, MailerLite, Substack — [Explore Email Benchmarks](https://huntack.com/category/email-newsletters)
- **SEO & Analytics (5 tools):** Ahrefs, Semrush, Screaming Frog SEO Spider, Plausible Analytics, PostHog — [Explore SEO Benchmarks](https://huntack.com/category/seo-analytics)
- **Design & Productivity (4 tools):** Framer, Canva, Gamma, Raycast

## Free Interactive Pricing Calculators
Use the benchmarks directly inside these free team-sizing and ROI tools on Huntack:
- [SaaS Spend Calculator](https://huntack.com/tools/saas-spend-calculator) — Estimate monthly and annual software costs across teams.
- [SaaS ROI Calculator](https://huntack.com/tools/saas-roi-calculator) — Model software payback period and team efficiency gains.
- [AI Video Cost Calculator](https://huntack.com/tools/ai-video-cost-calculator) — Compare per-minute rendering costs across AI video platforms.
- [Workflow Automation Cost Calculator](https://huntack.com/tools/automation-cost-calculator) — Compare Zapier, Make, n8n, and Pipedream task pricing.
- [Email & Newsletter Pricing Calculator](https://huntack.com/tools/email-pricing-calculator) — Project subscriber-tier costs for Kit, beehiiv, Brevo, and MailerLite.
- [Annual vs. Monthly Savings Calculator](https://huntack.com/tools/annual-vs-monthly-calculator) — Calculate upfront annual discounts vs. monthly cash flow.

## Schema (`pricing-data.json`)
Each record inside `tools` contains:
- `name`: Official product name
- `slug`: Canonical Huntack identifier
- `category`: SaaS software vertical
- `starting_monthly_price_usd`: Entry paid tier normalized to USD/month (`0` for free/usage-first entry)
- `billing_unit`: Billing structure (`per month`, `per seat/mo`, `per seat/yr`, `usage-based`, etc.)
- `per_seat`: Boolean indicating whether pricing scales per user/seat
- `has_free_plan`: Boolean indicating availability of an ongoing free tier or free webmaster/self-hosted edition
- `annual_discount_pct`: Verified annual billing savings percentage (`null` if flat or not advertised)
- `url`: Full breakdown, tier table, and active deals on Huntack

## Explore More
Compare tools side-by-side and track verified pricing updates at **[Huntack.com](https://huntack.com)**.
