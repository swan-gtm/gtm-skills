# Signals instead of schedules

A scheduled automation that checks a set of companies for a change pays for every run: the agent reads the companies, researches each one, and most runs find nothing. A signal watch fires only when the change happens, charges one credit per matching event, and skips events that fail its criteria for free. Replace the schedule when the change is one of these.

## What a business-event watch covers

| Family | Sub-events |
|---|---|
| Workforce | hiring in a department (sales, marketing, engineering, finance, operations and others), someone joined the company, an executive left, headcount up or down across departments |
| Funding and financials | new funding round, new investment, IPO, valuation change, financial results |
| Growth and expansion | new office, new product, product in development, new client |
| Strategic moves | new partnership, partnership ended, merger or acquisition, spin-off, technology adoption, technology licensing |
| Risk and pressure | lawsuit, outage or breach, bankruptcy, office closing, lost client |
| Market presence | award, event attendance, new competitor |

One watch listens to sub-events of one family. The family is the automation's trigger type: `workforce_changes`, `funding_and_financials`, `growth_and_expansion`, `strategic_moves`, `risk_and_pressure` or `market_presence`. Two families need two watches on the same companies. A watch takes up to 7,500 companies from three sources that combine as a union: explicit domains, a CRM list, or company filters (size, revenue, owner, funnel stage, market, tag). Filters only narrow companies already in Swan; they never discover new ones. Enrollment syncs once a day.

Page changes on a company's site (pricing, careers, product pages) are a website-change watch: daily, one credit per classified change, with the kind of change described in plain words.

## Map the schedule to the watch

| The schedule says | Use |
|---|---|
| "check if they are hiring", "new job posts for", "scan careers pages" | Workforce, the hiring sub-events of the departments named |
| "raised", "funding", "Series", "investment" | Funding and financials |
| "new VP", "appointed", "joined as", "left the company" | Workforce: joined, executive departure |
| "opened an office", "launched", "new customer announced" | Growth and expansion |
| "acquired", "partnership", "adopted {tool}" | Strategic moves |
| "breach", "lawsuit", "layoffs" | Risk and pressure (layoffs are a workforce decrease) |
| "pricing page changed", "new case study on their site" | Website change |
| "who visited our site" | Website visitor trigger. Its settings: named people only, countries, excluded paths, minimum session time, HubSpot exclude lists, daily limit. No size, ICP, target-market or page filter: a stop at the top of the body does that work (references/narrow-or-stop-early.md) |
| "who liked or commented on our posts" | LinkedIn engagement trigger |

Keep the schedule when the source is one a signal does not cover: discovery over companies not yet in Swan, job boards the feed misses, podcasts, community posts, a spreadsheet the team maintains, a CRM report, or a check that needs the team's own data. A discovery schedule that returns 0 qualified companies three runs in a row is paused and gets a different query or source.

## Write the watch

Frontmatter shape (read the live schema under `/agents/automation-schemas/` before writing; field names there win):

```
---
name: Hiring watch on target accounts
enabled: true
trigger:
  type: workforce_changes
  config:
    eventTypes: [hiring_in_sales_department, hiring_in_marketing_department, employee_joined_company]
    companyFilters:
      tagIds: ["<tag id of the target list>"]
    eventCriteria: "A sales or marketing leadership hire, or a sales team of 2 or more roles opening at once. Ignore single junior roles and internships."
defaultCampaignId: "<the campaign this play uses>"
---
```

Write `eventCriteria` about the event only: Swan judges it before the fee and sees only the event and the domain. Company traits go to `companyFilters`; checks on customers, deals and past outreach stay in the body (references/narrow-or-stop-early.md).

The body keeps the old schedule's qualification, the message angle for each sub-event, the stops (customers, open deals, competitors, recent outreach) and the output. Drop the loop over companies and the "check each company" steps: the event arrives with the company.

## Cost comparison to put on the proposal

Schedule: runs per month times credits per run (read one run's credits from its summary). Watch: expected matching events per month times 1 credit, plus the run's intelligence credits only for events that pass the criteria. A watch on 500 companies for hiring typically fires a few times a week; on 5,000 companies, several times a day. Say the estimate and its basis.

## Cut-over
1. Create the watch enabled, on the same companies.
2. Pause the schedule the same day.
3. After the watch's first fired run, delete the schedule (its text is in the backup).
