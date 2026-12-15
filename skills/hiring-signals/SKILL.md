---
name: hiring-signals
description: Build a list of target accounts from companies that are hiring right now. Use when the user wants prospects, leads or target accounts based on hiring, job openings, team growth or "who is hiring X", or wants to watch competitors' or customers' open roles.
---

# Hiring signals: find companies hiring the people you sell to

A company that is hiring for a role is usually about to buy what that role needs. A new Head of Data needs a data stack; five new SDRs need a sales tool; a first DevOps hire needs monitoring. This skill turns open roles into a ranked account list with a reason to reach out now.

## 1. Pin down the brief

Ask only for what is missing, in one short message:

- **What they sell**, in one line, and which role or team buys it (for example "QA tooling, bought by engineering managers").
- **Roles that signal need**: job-title keywords to match (for example `QA`, `test automation`, `SDET`). Suggest 3 to 6 if the user hasn't.
- **Where**: countries or cities, and whether remote roles count.
- **Which companies to scan.** Either a list the user already has (names, domains or careers-page URLs), or a segment you build together (for example "Series A-C fintechs in London"). If you build it, write the list down and show it before running anything.

## 2. Find each company's job board

The data tool reads public job boards on Greenhouse, Lever, Ashby, Workable and SmartRecruiters. It accepts a board URL or `provider:slug`:

- `https://boards.greenhouse.io/<slug>` or `greenhouse:<slug>`
- `https://jobs.lever.co/<slug>` or `lever:<slug>`
- `https://jobs.ashbyhq.com/<slug>` or `ashby:<slug>`
- `https://apply.workable.com/<slug>` or `workable:<slug>`
- `https://jobs.smartrecruiters.com/<slug>` or `smartrecruiters:<slug>`

When you only have a company name or domain, open the company's careers page and follow its job links to find the board. The slug is usually the company name in lower case without spaces. If you can't find a board for a company, list it under "Not checked" rather than guessing many slugs.

## 3. Pull the jobs

Use the `lost_end_found--careers-jobs-feed` tool from the `lead-signals-data` server. Input:

```json
{
  "companies": ["greenhouse:monzo", "https://jobs.lever.co/palantir"],
  "keywords": ["QA", "test automation"],
  "countries": ["GB"],
  "postedWithinDays": 30,
  "includeDescription": false
}
```

Leave `includeDescription` off unless you need to read the jobs themselves; it is slower. If the tool's results come back as a dataset id, read them with `get-dataset-items`.

If the MCP server isn't available, the same tool runs over the Apify API with the user's token in `APIFY_TOKEN`:

```bash
curl -s -X POST "https://api.apify.com/v2/acts/lost_end_found~careers-jobs-feed/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d @input.json > jobs.json
```

Never print, log or write the token to a file.

Cost: the user pays $4 per 1,000 jobs returned on their own Apify account. Tighten keywords and countries before scanning hundreds of companies, and tell the user the rough job count before a large run.

## 4. Turn jobs into account signals

Group the jobs by company and work out, for each:

- **Matching roles**: how many open roles match, with titles and links.
- **Signal strength**: several matching roles, a first-of-its-kind role ("first", "founding", "Head of", "build the team"), or a role posted in the last 14 days are strong. One old, generic role is weak.
- **Team growth**: departments with the most openings overall, from the same data.
- **Why now**: one sentence that a salesperson could say out loud, built only from the job data. For example: "Hiring 3 QA engineers in London this month, including their first QA lead."

Do not invent facts the data doesn't show (funding, revenue, tech stack). If you add context from the company's website, say where it came from.

## 5. Deliver

Give a ranked table (strongest signal first): company, matching roles, newest posting date, why now, top job link. Then offer to:

- save it as CSV in the working directory (`hiring-signals-YYYY-MM-DD.csv`),
- draft first-touch emails with the `outreach-drafts` skill,
- re-run it weekly with `"onlyNewSinceLastRun": true` so only new openings come back. Use the same company list each time, because the tool keeps state per run setup.

## Ground rules

- Use public job-board data only. Don't scrape LinkedIn or sites that forbid it.
- Job postings describe companies, not people. Don't try to identify or profile the individuals behind a posting.
