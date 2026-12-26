# Privacy

Lead Signals is a set of instructions (skills) for Claude Code plus a connection to Apify's hosted MCP server. It has no servers of its own.

- **Your Apify token** is stored by Claude Code in its credential store and sent only to Apify (`mcp.apify.com`) to run the data tools on your account.
- **What you look up** (company job boards, store domains, filters) is sent to Apify to run those tools. The tools fetch public job-board APIs and public storefront pages. Results are stored in your own Apify account under Apify's terms, until your plan's retention period ends or you delete them.
- **Contact details**: store results can include email addresses that a store publishes on its own site. If you ask for a CSV, it is saved on your machine.
- **LOST END FOUND LTD**, which publishes the tools, sees only the aggregate usage statistics Apify gives every tool author (such as numbers of runs and users). Apify doesn't give tool authors your inputs or results.
- **Drafted emails** stay on your machine. The plugin never sends email.

Questions: open an issue at https://github.com/lost-end-found/lead-signals/issues.
