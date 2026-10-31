# B2B Leads Finder for Cursor, Claude Code and Grok Bot

<img src="assets/logo.png" width="64" height="64" alt="b2bsearch logo">

A B2B lead finder and prospect list builder for your agent. Describe your ideal customer
profile (titles, seniority, country, city, industry, company size, company domains,
keywords) and the agent builds lead lists with emails for cold email, B2B leads with
phone numbers for cold calling lists, or reruns a saved people search you paste as a
URL. Every lead generation run starts with a free count, states the cost before each
paid step, and later top-ups never repeat people. Leads are paid per row through your
Apify account; people without an email or number are skipped free.

## Tools

| Tool | What it does | Price per 1,000 (Free plan to Business) |
|---|---|---|
| `b2bsearch--b2b-leads-finder` | leads with a live email on every row, labelled work or personal; also takes a pasted Apollo people-search URL (`apolloUrl`) | $3 to $1.50 per lead |
| `b2bsearch--b2b-leads-with-phones` | leads with a verified mobile number and a live email on every row | $3 to $1.50 per lead, plus $5 to $3 per number |
| `b2bsearch--people-database-search` | free counts and market breakdowns for the same filters; people rows without contacts | counts free; rows $0.95 to $0.76 |
| `b2bsearch--sales-navigator-search` | people from a pasted Sales Navigator lead-search URL, with a free count | $0.95 to $0.76 per row; $2 to $1.40 from 8 Nov 2026 |
| `call-actor` | other b2bsearch Actors by id: `b2bsearch/domain-to-decision-makers` (ranked decision makers at a list of domains, with email where on record), `b2bsearch/linkedin-to-phone` (mobile numbers for leads you already have) | $3.20 per person found; $12 to $9 per number found |
| `fetch-actor-details` | an Actor's input schema and README | free |

Six skills teach the agent the method ([skills/](skills/)):

- `leads-playbook`: the router; count, sample, full list, cost before each paid step.
- `leads-with-emails`: email lead lists and account-based lists.
- `leads-with-phones`: calling lists, and numbers for a shortlist only.
- `import-saved-search`: run a pasted Apollo or Sales Navigator search URL.
- `weekly-top-up`: reruns without repeats, pushed to your sheet or CRM.
- `ready-made-tasks`: tested inputs for six common lead lists (below).

<!-- recipes:start -->
## Commands and ready-made tasks

Type `/` in Cursor or Claude Code (Claude Code shows them with the plugin prefix, such as
`/b2b-leads-finder:b2b-count`). Each command runs the free count or preview first, says the
most the run can cost, waits for your yes and then runs with a spend cap.

| Command | What it does |
|---|---|
| `/b2b-count` | Count a B2B segment for free before buying a single row. |
| `/leads` | Build a B2B lead list where every row has a live email, from your ideal customer profile (titles, seniority, country, company size, industry, domains) or a pasted Apollo search URL. |
| `/call-list` | Build a cold calling list with verified mobile numbers. |

The `ready-made-tasks` skill holds 6 tested inputs, each a public Apify task page:

- [1. Sales leaders at mid-size US companies](https://apify.com/b2bsearch/b2b-leads-finder/examples/us-sales-leaders-with-emails)
- [2. Small business owners](https://apify.com/b2bsearch/b2b-leads-finder/examples/small-business-owners-us-with-emails)
- [3. Managing directors in Germany](https://apify.com/b2bsearch/b2b-leads-finder/examples/geschaeftsfuehrer-germany-with-emails)
- [4. HR and talent leaders, or procurement managers](https://apify.com/b2bsearch/b2b-leads-finder/examples/hr-and-talent-leaders-with-work-emails)
- [5. Rerun a search built in Apollo](https://apify.com/b2bsearch/b2b-leads-finder/examples/apollo-search-url-to-leads)
- [6. People you can call, not just email](https://apify.com/b2bsearch/b2b-leads-with-phones/examples/us-sales-leaders-mobile-numbers)

Generated from [recipes/tasks.json](https://github.com/b2bsearch/b2bsearch-plugin/blob/main/recipes/tasks.json).
<!-- recipes:end -->

## Install

### Cursor

One click, the MCP server only:

[![Add B2B Leads Finder to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=b2b-leads-finder&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20vP3Rvb2xzPWNhbGwtYWN0b3IsZmV0Y2gtYWN0b3ItZGV0YWlscyxiMmJzZWFyY2gvYjJiLWxlYWRzLWZpbmRlcixiMmJzZWFyY2gvYjJiLWxlYWRzLXdpdGgtcGhvbmVzLGIyYnNlYXJjaC9wZW9wbGUtZGF0YWJhc2Utc2VhcmNoLGIyYnNlYXJjaC9zYWxlcy1uYXZpZ2F0b3Itc2VhcmNoJmNsaWVudD1iMmItbGVhZHMtZmluZGVyIn0=)

With the skills: add this repository as a plugin (**Dashboard → Plugins & MCPs → Add
Marketplace → Import from Repo**), or copy the folder to
`~/.cursor/plugins/local/b2b-leads-finder` and reload the window. Connect the
`b2b-leads-finder` MCP server when Cursor asks; the browser opens the Apify sign-in.

### Claude Code

```bash
claude plugin marketplace add b2bsearch/b2b-leads-finder
claude plugin install b2b-leads-finder@b2b-leads-finder
```

Run `/mcp` to sign in to the `b2b-leads-finder` server.

### Grok Bot

Connect the official Apify plugin in **Settings → Plugins** and sign in with Apify. Then
ask for these Actors by id: `b2bsearch/b2b-leads-finder`,
`b2bsearch/b2b-leads-with-phones`, `b2bsearch/people-database-search`,
`b2bsearch/sales-navigator-search`. To give the bot the method, paste the body of
[`skills/leads-playbook/SKILL.md`](skills/leads-playbook/SKILL.md) into its instructions.

### Any MCP client

Apify's hosted MCP server with these tools pre-selected:

```
https://mcp.apify.com/?tools=call-actor,fetch-actor-details,b2bsearch/b2b-leads-finder,b2bsearch/b2b-leads-with-phones,b2bsearch/people-database-search,b2bsearch/sales-navigator-search&client=b2b-leads-finder
```

Streamable HTTP, OAuth sign-in; an `Authorization: Bearer <apify token>` header works
where OAuth is not available.

## Try it

- "How many VPs of sales work at US software companies with 50 to 500 employees?" (free)
- "Pull 200 of them with emails, work addresses only, at most two per company."
- "Build a cold calling list: 100 founders of US e-commerce companies under 50 people, with mobile numbers."
- "Here is my saved search, get me 300 leads from it: https://app.apollo.io/#/people?..."
- "Count this Sales Navigator search, then pull 100 people from it: <URL>"
- "Who are the founders and C-level at these 40 domains, with emails?"
- "I shortlisted 30 of those leads. Get mobile numbers for them only."
- "Every Monday, add 50 new heads of marketing in the UK to my sheet, no repeats."

## Pricing and the Free plan

You pay per row delivered, by Apify plan; counts and market breakdowns are free, and
people skipped for having no email or number cost nothing. A small start fee applies per
run.

| Event, per 1,000 | Free | Starter | Scale | Business and up |
|---|---|---|---|---|
| Lead with an email (`b2b-leads-finder`, `b2b-leads-with-phones`) | $3 | $2.50 | $2 | $1.50 |
| Mobile number on a lead (`b2b-leads-with-phones`) | $5 | $4 | $3.50 | $3 |
| Person row (`people-database-search`) | $0.95 | $0.95 | $0.855 | $0.76 |
| Number found (`b2bsearch/linkedin-to-phone`) | $12 | $11 | $10 | $9 |
| Decision maker (`domain-to-decision-makers`) | $3.20 | $3.20 | $3.20 | $3.20 |

`sales-navigator-search` charges the person-row prices above until 8 November 2026,
then $2 per 1,000 rows on Free and Starter, $1.80 on Scale and $1.40 on Business and up;
richer tiers cost more. The leads finder's `includePhones` switch is free until
mid-November 2026, then priced like the mobile number row. The tool description's price
applies if it differs from this table.

On the Free Apify plan each Actor gives an account 500 rows a month (found rows and
misses alike); `b2b-leads-finder`, `b2b-leads-with-phones`, `people-database-search` and
`sales-navigator-search` return up to 25 rows per run when started through the API
(which includes an agent, MCP, schedules and integrations) and up to 100 from the Apify
Console; counts stay free; any paid Apify plan lifts the limits.

## Disclosure

Maintained by the author of the b2bsearch Actors on Apify; no referral parameters.
Rows come from the b2bsearch database of publicly available professional data; nothing
is collected from another site at run time, and emails are on record, not verified at
run time. For B2B outbound only: you send the emails and make the calls, so you are
responsible for a lawful basis and for GDPR, CAN-SPAM and call rules where you work.
Apify terms apply to the account you connect:
[General terms](https://docs.apify.com/legal/general-terms-and-conditions) ·
[Privacy policy](https://docs.apify.com/legal/privacy-policy).

## More b2bsearch plugins

Same data and the same Apify account, split by job:

- [Full ICP Search](https://github.com/b2bsearch/full-icp-search): size an ideal customer profile for free, then people, leads, decision makers, companies and job postings
- [Contact Finder](https://github.com/b2bsearch/contact-finder): emails and phone numbers for people you already have, reverse email lookup, bulk enrichment
- [Hiring Signals](https://github.com/b2bsearch/hiring-signals): who is hiring for a role, postings that mention a technology, decision makers at hiring companies
- [Account Signals](https://github.com/b2bsearch/account-signals): new hires and job changes at target accounts, champion tracking, lookalike companies

All of them install from one Claude Code marketplace: `claude plugin marketplace add b2bsearch/b2bsearch-plugin`.

## License

MIT. Issues and requests: the GitHub issue tracker of this repository. Actors and
pricing: [apify.com/b2bsearch](https://apify.com/b2bsearch).
