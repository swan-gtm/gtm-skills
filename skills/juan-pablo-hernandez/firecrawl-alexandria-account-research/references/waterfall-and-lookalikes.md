# Waterfall Enrichment and Company Lookalikes

Read this reference during Step 2 (lookalike discovery) and Step 4 (search-first contact discovery and work email waterfall). Every provider and capability below is live in [Firecrawl Alexandria](https://alexandria.firecrawl.dev/categories/company).

## Credit and spend guardrails

- Check the listed Firecrawl credit price of every capability before calling it on a batch.
- Ask the operator for a hard Firecrawl credit cap whenever enriching more than 10 accounts or 20 contacts.
- Never run a second provider on a field that already passed validation in an earlier step.
- If a terms-gated provider (such as Apollo or FullEnrich) returns a terms-acceptance notice, share the approval link with an org admin and continue with enabled providers.

## Company enrichment and lookalike order

### 1. Firmographic enrichment (one call per seed domain)

1. **Primary:** Apollo (`companies/enrich`) or Prospeo (`companies/enrich`) for industry, headcount, HQ, revenue band, funding rounds, and technologies.
2. **Fallback on gaps:** Findymail (`companies/enrich` + `companies/technologies`), PredictLeads (`companies/enrich` + `companies/technology-detections`), or FullEnrich (`companies/lookup`).
3. **Live validation:** Run Firecrawl `/scrape` on the company's homepage and pricing page to confirm current product positioning, enterprise tier availability, and hiring focus.

### 2. Company lookalike expansion

Start with 3 to 5 closed-won customer domains that share one clear segment (do not mix SMB and enterprise seeds in one run):

1. Query Findymail (`companies/similar`) or PredictLeads (`companies/similar`) with country and headcount filters.
2. Deduplicate returned domains against the CRM, existing customers, and prior outreach exclusions.
3. Keep lookalikes that appear across two or more seed accounts first, then sort by similarity score.
4. Run every surviving lookalike through the ICP rubric in `references/account-brief-rubric.md` before looking up contacts.

## Search-first contact discovery

Never guess names or call email lookup blindly. Build the shortlist first:

1. **Preview search:** Query Apollo (`people/search`) first because previews let you filter by current title, seniority, and employer before spending Firecrawl credits on reveals.
2. **Additional coverage:** When an account yields fewer than 2 matching roles, run Prospeo (`people/search`) or FullEnrich (`people/search`) with broadened title synonyms (for example, "Head of", "Director", and "VP").
3. **Pre-reveal filter:** Drop anyone whose employer does not match the target domain, whose role is clearly past-tense, or who sits outside the buying committee.

## Cost-ordered work email waterfall

Run one step at a time and pass only unresolved contacts to the next step:

| Step | Provider and capability | Input | Stop condition |
|---|---|---|---|
| 1 | Apollo (`people/match`) or Findymail (`people/email-find`) | Person ID or full name + company domain | Deliverable work email on target domain |
| 2 | Prospeo (`people/email-find`) | Full name + company website or profile URL | Deliverable work email on target domain |
| 3 | FullEnrich (`contacts/work-email`) | Full name + employer domain or profile URL | Deliverable work email on target domain (Tier A priority contacts) |

### Email acceptance filter

Accept an email only when all four checks pass:

1. **Domain match:** The email domain matches the target account's canonical domain (or an active corporate alias confirmed on the company's site). Flag any mismatch as `employer_mismatch` and discard it.
2. **Personal business inbox:** Reject generic role addresses (`info@`, `sales@`, `support@`, `hello@`, `admin@`) and free-mail domains (`gmail.com`, `yahoo.com`, `outlook.com`).
3. **Current employment:** Confirm the person still holds the matched role at the target company.
4. **Provenance logged:** Store `email_provider` and `enriched_date` on the contact row. If all steps miss, mark `unconfirmed` rather than guessing patterns.
