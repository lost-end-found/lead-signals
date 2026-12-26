<p align="center">
  <img src="assets/banner.png" alt="Lead Signals: a Claude Code plugin for prospecting from live buying signals" width="100%">
</p>

<p align="center">
  <a href="#install"><img alt="Claude Code plugin" src="assets/badge-plugin.svg"></a>
  <a href="LICENSE"><img alt="MIT licence" src="assets/badge-licence.svg"></a>
  <a href="https://apify.com/lost_end_found/careers-jobs-feed"><img alt="Jobs data on Apify" src="assets/badge-data.svg"></a>
  <img alt="Version 0.1.2" src="assets/badge-version.svg">
</p>

<p align="center"><b>Stop guessing who to email. Ask Claude who is ready to buy, and why.</b></p>

Lead Signals adds three prospecting skills to Claude Code. They read live, public signals, such as the roles a company is hiring for or the apps a Shopify store runs. Then they turn those signals into a ranked account list and short emails that open with a real reason to talk.

- 🎯 **hiring-signals**: find companies hiring the people who buy what you sell, ranked by how strong the signal is.
- 🛍️ **shopify-leads**: check a list of domains, keep the real Shopify stores, and score them against your offer.
- ✉️ **outreach-drafts**: write first-touch emails built on one true fact each. Drafts only: nothing is ever sent for you.

## See it work

<p align="center">
  <img src="assets/demo-hiring-signals.png" alt="Claude Code ranking companies that are hiring UK sales reps, with a why-now line for each" width="100%">
</p>

<sub>Example built from public job-board data on 15 December 2026. The companies shown aren't affiliated with this project.</sub>

## Install

In Claude Code:

```text
/plugin marketplace add lost-end-found/lead-signals
/plugin install lead-signals@lead-signals
```

When you enable the plugin, Claude Code asks for an **Apify API token**. You'll find it in the [Apify console](https://console.apify.com/settings/integrations) under Settings > API & Integrations. Claude Code keeps it in its credential store. A free Apify account is enough to start, because it includes monthly credit.

## What you can ask

| Ask Claude | Skill | What you get |
| :- | :- | :- |
| "Which of these 80 SaaS companies are hiring SDRs in London? Rank them for our sales onboarding tool." | `hiring-signals` | A ranked table with matching roles, newest posting, a "why now" line and job links. Optionally saved as CSV. |
| "Watch these competitors' job boards every week and tell me what's new." | `hiring-signals` | Only the roles that appeared since the last run, so you can spot new teams and markets. |
| "Here are 300 store domains. Which are Shopify stores in the UK with 50+ products and no reviews app?" | `shopify-leads` | Shopify stores only, scored 0 to 100 with a reason, plus country, catalogue size, price range, apps, theme and public contact. |
| "Write a first email to the top 10, opening with what we found." | `outreach-drafts` | Drafts of up to 90 words, each built on one signal from the data, with a simple opt-out line. |

### What each skill produces

**hiring-signals**: one row per company, strongest first.

| Field | Example |
| :- | :- |
| Matching roles | 3 open roles, with titles and links |
| Newest posting | 11 Dec |
| Signal | strong / first hire / weak |
| Why now | "Opened 3 London AE seats on the same day, including enterprise and French-speaking roles." |

**shopify-leads**: one row per real Shopify store. Sites that aren't on Shopify are listed separately and cost nothing.

| Field | Example |
| :- | :- |
| Store, domain, country, currency | Allbirds, allbirds.com, US, USD |
| Catalogue | published products, price range, top product types, last update |
| Stack | theme and detected apps |
| Contact | public business email, phone and socials, where published |
| Fit | score from 0 to 100, with a one-line reason built from your own rules |

**outreach-drafts**: one short email per account. For example:

> **Subject:** your new London AEs
>
> Hi there, I saw you opened three Account Executive roles in London on the same day. Ramping that many reps at once usually means weeks before anyone books a first meeting. We help new reps get there faster with [your proof]. Worth a 15-minute look before they start?
>
> Not relevant? Just say and I won't follow up.

## Where the data comes from

The skills call two tools on Apify through [Apify's hosted MCP server](https://docs.apify.com/platform/integrations/mcp). Both read only public data:

| Tool | Reads | Price on your Apify account |
| :- | :- | :- |
| [Careers Page Jobs Feed](https://apify.com/lost_end_found/careers-jobs-feed) | Public job-board APIs of Greenhouse, Lever, Ashby, Workable and SmartRecruiters | $4 per 1,000 jobs |
| [Shopify Store Leads](https://apify.com/lost_end_found/shopify-store-leads) | Public storefront pages of the domains you give it | $3 per 1,000 Shopify stores; other sites are free |

The plugin itself is free. You can also use either tool on its own from Apify, its API, or a schedule.

## Good conduct, built in

- No scraping of LinkedIn or other sites that forbid it, and no profiling of individuals.
- Nothing is claimed about a company that the data doesn't show.
- Emails are drafted, never sent. Follow the rules where you sell (for example GDPR and PECR in the UK and EU, or CAN-SPAM in the US), and honour opt-outs.

See [PRIVACY.md](plugins/lead-signals/PRIVACY.md) for what goes where.

## Roadmap

- More job boards: Personio, Teamtailor and Recruitee
- Company discovery by industry and location
- CRM-ready exports for HubSpot and Pipedrive

Ideas and bugs are welcome in [Issues](https://github.com/lost-end-found/lead-signals/issues).

## Licence

[MIT](LICENSE). Made by [LOST END FOUND LTD](https://apify.com/lost_end_found).
