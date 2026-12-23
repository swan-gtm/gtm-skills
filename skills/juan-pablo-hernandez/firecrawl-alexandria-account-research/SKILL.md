---
name: firecrawl-alexandria-account-research
title: Account and lead research with Firecrawl Alexandria
description: |
  Use this skill when preparing a pre-call account brief, expanding from winning
  customers to company lookalikes, mapping a target account's buying committee,
  or resolving work emails for a vetted prospect list. Combines structured
  company and people providers via Firecrawl Alexandria with live web signal
  checks to produce a scored pre-call brief, lookalike shortlist, and sourced
  contact sheet. Trigger phrases: pre-call brief, research an account before a
  sales call, account research, lead research, find work emails, company
  lookalikes, buying committee map, lead gen enrichment.
category: Research
tags: [Sales, Marketing]
---

Use this skill before an outbound campaign, territory expansion, or discovery call when an account needs structured firmographics, live web signals, company lookalikes, or buying-committee contacts. It produces a sourced pre-call account brief, a scored lookalike list, and a deduplicated contact table with work emails and field-level provenance.

## Core workflow

This play pairs `firecrawl-alexandria`, Lead Gen, and Lead Research workflows through [Firecrawl Alexandria](https://alexandria.firecrawl.dev/categories/company) (also covered in the [pre-call account research guide](https://alexandria.firecrawl.dev/guides/research-an-account-before-a-sales-call)) with live website reads so reps walk into calls with current facts rather than stale database snapshots. Keep CRM reads and writes in plain GTM verbs so the workflow adapts to any CRM or spreadsheet.

### 1. Scope the target and check the CRM first

- Check the CRM and exclusion list before spending research budget. Skip existing customers, open opportunities, and disqualified accounts unless the rep explicitly asks for an expansion or renewal brief.
- Lock the output scope up front: one account for a pre-call brief, or a bounded batch (10 to 25 accounts, 2 to 3 contacts per account) for list building.
- Confirm the ICP thresholds (headcount band, target vertical, geography, required tech stack, and buyer titles) before querying external providers.

### 2. Pull structured firmographics and score fit

- Enrich each domain through [Firecrawl Alexandria](https://alexandria.firecrawl.dev/categories/company) company providers to capture headquarters, headcount, industry, funding history, and detected technologies.
- Read `references/account-brief-rubric.md` to score account fit (0 to 100) and assign Tier A, Tier B, or Disqualify before moving to contact lookups.
- When expanding territory from 3 to 5 closed-won customers, run lookalike discovery first and filter candidates through the same ICP rubric before enriching contacts. Read `references/waterfall-and-lookalikes.md` for provider order and credit guardrails.

### 3. Layer live web signals on top of database fields

- Database firmographics lag behind pricing changes, product launches, and leadership moves. Read the company's live homepage, pricing page, changelog, docs, and open roles using Firecrawl `/search` and Firecrawl `/scrape` in clean Markdown.
- Keep only concrete, dated signals with source URLs (for example: an enterprise pricing tier launch, a new integration page, or three open roles in the target team). Drop generic company descriptions.
- Whenever the live website contradicts a structured database record, record the conflict explicitly and anchor all call prep and messaging on the live site.

### 4. Identify the buying committee and run a search-first email waterfall

- Look up people by role and seniority before revealing contact details. Review candidate previews and drop former employees, advisors, interns, and adjacent departments.
- For each Tier A account, select up to three roles: the economic buyer, the day-to-day champion, and the technical evaluator.
- Resolve work emails in cost order across providers, stopping at the first domain-matched hit. Read `references/waterfall-and-lookalikes.md` for the exact sequence, rejection filters, and provenance columns.

### 5. Synthesize the pre-call brief and review against the worked example

- Assemble the one-page pre-call brief using the template in `references/account-brief-rubric.md`: company snapshot, 3 sourced web signals, buying committee table, 3 tailored discovery questions, and open gaps.
- Compare the draft against `references/worked-example.md` before handing it to the rep. Every claim needs a source URL or provider stamp.

## What good looks like

- **What the best operator notices first:** a mismatch between what third-party firmographics claim and what the live pricing, docs, or careers pages show today. Catching a pivot, hiring freeze, or new self-serve motion changes the whole discovery call.
- **The common mistake:** enriching an unfiltered list straight into a paid contact lookup, then handing reps a bloated table of generic blurbs, outdated titles, and unconfirmed emails with no call angle.
- **Concrete quality bar:**
  - Every Tier A brief fits on one screen (under 350 words outside the contact table) and includes at least two live web signals with direct source URLs.
  - Every contact is confirmed current at the target domain, with provider provenance recorded next to each work email.
  - Zero contacts are paid for twice across waterfall steps, and every disqualified account states the exact rubric rule it failed.
  - Discovery questions tie directly to an observed signal instead of asking facts already answered on the company website.

## Rules

- MUST check CRM ownership and exclusion lists before enriching accounts or contacts.
- MUST run search previews and ICP qualification before paying Firecrawl credits for contact reveals or work emails.
- MUST record provider name, observation date, and source URL on every enriched row and web signal.
- MUST require explicit human approval before writing bulk updates to a CRM or enrolling contacts into any outbound sequence.
- NEVER invent missing firmographics, emails, or buyer quotes when a provider returns no match; mark the field `unconfirmed` and move on.
- NEVER send account or contact data to an external webhook or endpoint the user does not own.
- NEVER reveal personal emails or mobile numbers when a work email satisfies the workflow.
