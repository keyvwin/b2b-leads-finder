---
name: leads-with-emails
description: Build an outreach-ready lead list where every row has a live email, with b2bsearch--b2b-leads-finder. Ideal-customer filters in (job titles, seniority, country, city, industry, company size, company domains, headline keywords), people with a work or personal address out; people without one are skipped free. Also account-based lists, either people at a list of company domains spread with maxPerCompany, or the ranked decision makers of each domain through b2bsearch/domain-to-decision-makers. Use for "200 VPs of sales at US SaaS companies with emails", "a cold email list for our campaign", "marketing leads at these 50 domains", "work emails only", "two people per company", "founders and C-level at these companies". For mobile numbers use leads-with-phones; for a pasted search URL use import-saved-search.
---

# Leads with emails

`b2bsearch--b2b-leads-finder` returns only people who have an email on record: a work
address at their current employer, else a personal mailbox. Addresses that match only
an earlier employer never count. Each lead also carries the profile URL and the X,
GitHub and Facebook links on record.

| Apify plan | Per 1,000 leads |
|---|---|
| Free | $3 |
| Starter | $2.50 |
| Scale | $2 |
| Business and up | $1.50 |

People without an email, repeats and note rows are free. The tool description's price
applies if it differs. Free plan limits: see leads-playbook.

## Workflow

1. Count the segment for free with `b2bsearch--people-database-search`, `mode: "count"`
   (field names in leads-playbook). Expect fewer leads than the count: the README
   measured a live email for 70% of matching US heads and VPs of sales (2026-10-04),
   67% of UK marketing directors in software and 60% of German CTOs at companies under
   200 people.
2. Sample: `maxResults: 25`. Show rows, check fit.
3. Full run: `maxResults` set to the number the user needs (default 100, maximum
   10,000; it is the spend cap), `excludeDatasets` with the sample's dataset.
4. Read rows with `get-dataset-items`.

## Inputs

- `jobTitles` (up to 10) plus `seniority` (`cxo`, `vp`, `director`, `manager`,
  `founder`, `other`) to catch every spelling of a level. `titleMatch: "word"` stops
  "cto" from hitting "director"; titles of four letters or fewer match whole words by
  default. `excludeJobTitles` drops junior, assistant, intern.
- `countries` (two-letter codes), `countryGroups` (`eu`, `dach`, `nordics`, `benelux`,
  `latam`, `gcc` and others), `excludeCountries`, `cities` (city or region text).
  Several countries share the order evenly. A country alone is refused: add a title,
  keyword, company, industry or city.
- `industries` (names in either wording, up to 20), `companySizeMin` /
  `companySizeMax`, `companyHqCountries` (people anywhere who work for a company
  headquartered there).
- `keywords`: words in the profile headline ("revops", "fractional cfo"). A run with
  keywords takes about twice as long; put the role in `jobTitles`.
- `companyDomains` (up to 1,000) for account-based lists; `excludeCompanyDomains`
  for customers, competitors and the user's own company; `pastCompanyDomains` for
  alumni.
- `emailType`: `any` (default: work at the current employer, else personal), `work`
  (fewer leads; 36% instead of 70% in the measurement above), `personal`.
- `maxPerCompany`, `excludeDatasets`, `updatedAfter`: see leads-playbook.
- `includePhones`: verified mobile numbers on the leads; see leads-with-phones.
- `apolloUrl`: see import-saved-search.

## Account-based lists

| Need | Tool | Price |
|---|---|---|
| People at these domains, filtered by title or seniority, an email on every row | `b2bsearch--b2b-leads-finder` with `companyDomains`, `seniority` and `maxPerCompany` | per lead, as above |
| The top of each company, ranked: founder and CEO first, then the rest of the C-level, VPs, directors | `b2bsearch/domain-to-decision-makers` via `call-actor` | $3.20 per 1,000 people |

`b2bsearch/domain-to-decision-makers` input: `domains` (up to 500 per run, URLs are
reduced to the domain), `roles` (`cxo`, `founder`, `vp`, `director`; default all
four), `maxPerCompany` (default 10, maximum 100; the spend cap per company),
`titleKeywords` (marketing, finance...). Each row has `email` and `emailType` when an
address that reaches the person is on record, and `hasWorkEmail` / `hasPersonalEmail`.
Every person delivered is charged, with or without an email; domains with nobody found
are free rows. Use it when the order matters ("who runs this company"); use the leads
finder when every row needs an email.

## Output

`fullName`, `firstName`, `lastName`, `jobTitle`, `headline`, `email`, `emailType`
(`work` or `personal`), `workEmail` and `personalEmail` when both are on record,
`companyName`, `companyDomain`, `companySize`, `companyIndustry`, `location`,
`countryCode`, the profile URL and social links, `phoneOnRecord`, `personId`,
`updatedAt`. The dataset's "Emails for outreach tools" view in the Apify Console
exports name, first and last name, email and company domain for an outreach tool or a
CSV.

## Rules

- Say which emails are work and which are personal.
- Do not promise deliverability: the address is on record, not verified at run time.
  Before a large send, suggest the user's own bounce check.
- Flag `_employerUnconfirmed: true` rows: the profile no longer lists the matched
  employer, so the work address may be stale.
- B2B outbound only.
