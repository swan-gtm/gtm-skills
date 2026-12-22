# Worked Example and Edge Case

Use this reference to calibrate length, specificity, and conflict handling before delivering a brief to a rep.

## Worked case: Pre-call brief (Tier A account)

**Scenario:** An AE selling an API observability platform has a discovery call with Northstar Freight Systems (`northstarfreight.example`, fictional example account). Target ICP: B2B logistics software or freight platforms, 100 to 500 employees, US/EU, running microservices or GraphQL APIs.

### Step-by-step trace

1. **CRM check:** No existing customer record, no open opportunity, not on exclusion list.
2. **Firmographics (`apollo` `companies/enrich`):** Logistics software, 240 employees, Chicago IL, Series B ($28M), detected stack includes Kubernetes and GraphQL.
3. **Live web signals (Firecrawl `/search` + `/scrape`):**
   - Pricing page added an Enterprise API SLA tier with dedicated webhook throughput limits.
   - Engineering careers page lists 4 open backend roles mentioning high-throughput shipment tracking APIs.
   - Changelog announced a new carrier EDI integration hub.
4. **ICP score:** Headcount 25/25 + Industry 25/25 + Stack 20/20 + Signals 20/20 + Region 10/10 = **100/100 (Tier A)**.
5. **Buying committee (search first, then waterfall):**
   - `apollo` `people/search` returned 6 engineering/platform leaders; filtered to 3 current decision-makers.
   - Step 1 email lookup resolved 2 of 3 on `northstarfreight.example`.
   - Step 2 (`prospeo` `people/email-find`) ran on the 1 remaining miss and resolved the third email. Zero contacts paid for twice.

### Finished pre-call brief

```markdown
# Pre-Call Brief: Northstar Freight Systems (northstarfreight.example)

- **Fit score:** 100/100 (Tier A)
- **Snapshot:** Freight and logistics SaaS | 240 employees | Chicago, IL | Series B ($28M) (Source: Apollo via Firecrawl Alexandria)
- **Stack signals:** Kubernetes, GraphQL, webhook APIs (Source: live docs and careers page)

## Live web signals
1. **Packaging shift:** Pricing page now advertises an Enterprise tier with API uptime SLAs and higher webhook limits (northstarfreight.example/pricing).
2. **Engineering build-out:** Four open senior backend roles focus on shipment tracking APIs and event pipelines (northstarfreight.example/careers).
3. **Product expansion:** Changelog announced a carrier EDI integration hub for third-party logistics partners (northstarfreight.example/changelog).

## Buying committee
| Name | Title | Role | Work Email | Provenance |
|---|---|---|---|---|
| Elena Vance | VP of Engineering | Economic buyer | elena.vance@northstarfreight.example | Apollo |
| Marcus Bell | Head of Platform Engineering | Champion | marcus.bell@northstarfreight.example | Apollo |
| Priya Nair | Staff Backend Engineer | Technical evaluator | priya.nair@northstarfreight.example | Prospeo |

## Discovery questions tied to signals
1. With the Enterprise API SLA tier live, how does your team currently isolate latency spikes across carrier webhooks before customers notice?
2. As you scale the new carrier EDI hub, which integration failures create the highest on-call load for the platform team?
3. Who owns API reliability sign-off during enterprise customer security and SLA reviews?

## Open unknowns
- Current observability vendor and contract renewal window.
- Whether platform engineering or product engineering holds budget for API monitoring.
```

## Edge case: Database conflicts with the live website

**What goes wrong:** A firmographic provider lists an account as "B2B SaaS, 180 employees, self-serve pricing" based on an old crawl, while a live Firecrawl `/scrape` of the homepage and pricing page shows the company pivoted to a managed enterprise consulting service with no self-serve product and 45 listed team members.

**How to handle it:**
1. Record both observations under `## Data conflicts` with source and date.
2. Re-score the account using the live website's business model (Industry drops from 25 to 0; total score drops below 55 -> **Disqualify**).
3. Stop before running contact enrichment. Save the rep from a wasted call and save Firecrawl credits on a disqualified account.
