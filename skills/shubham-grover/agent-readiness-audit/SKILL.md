---
name: agent-readiness-audit
title: Agent readiness audit
description: |
  Use this skill when someone asks whether an AI agent can actually buy from a company's
  site — "can an agent buy our product," "why does the assistant recommend us and nobody
  signs up," "audit our site for agentic commerce," "will we show up when a buyer asks an
  assistant to shortlist vendors," or before selling an agent-readiness review to a client.
  Produces a scored audit of one named buying task across five steps (discover, understand,
  price, compare, transact), the evidence that blocked each step, and a fix list ordered by
  how many steps each fix unblocks.
category: AEO
tags: [Marketing]
---

Use when a company wants to know whether an AI agent can find, evaluate and buy from it without a human. Produces a five-step score per buying task, the blocking evidence, and a fix list ordered by steps unblocked.

## Audit a buying task, not a website

Agent readiness is not a property of a site. It is a property of one buying task: "buy a 25-seat annual plan for a 200-person team", "shortlist three vendors for a mid-market payroll migration". Pick three to five tasks that carry real revenue, write each as the sentence a buyer would say to an assistant, and run the same path against each. A site can be fully ready for a self-serve trial and completely blocked for a procurement purchase, and one overall score hides exactly that.

## Walk the path as the agent, in five steps

For each task, start from the prompt and go in order. Record what an agent actually receives, not what the page looks like in a browser.

1. **Discover.** Does the company appear for the task, and does the answer link a page that serves it? Record the page an assistant lands on.
2. **Understand.** From that page's text alone, can an agent say what the product is, who it is for, and what it does not do?
3. **Price.** Is there a price in text on a public page, with the unit and the terms? "Contact sales" with no band is a fail, not a partial.
4. **Compare.** Are the facts an agent needs to weigh this against a named competitor on the page, in text: inclusions, limits, contract length, migration path, proof?
5. **Transact.** Can an agent start a trial, open a checkout, or submit a purchase request without a human, an email round trip or a call? Where a human is required by policy, is the handoff written down and machine-readable?

Score each step pass, partial, fail or blocked. **Blocked** is the step you could not test because an earlier step stopped you. It is not a fail, and it must not be scored as one, or the report invents a bigger gap than exists.

## Test as a fetcher, not as a browser

A browser renders the page; an agent usually fetches it. Run the audit on the raw response first: the text a plain fetch returns, the structured data in it, the crawler rules that decide whether an agent's fetcher is allowed at all. Content that appears only after client-side rendering is invisible in that response, and that failure never shows up when a human clicks through the site. The machine-readable layer is in `references/machine-readable-layer.md`.

## Read the four walls

Nearly every blocked step is one of four walls, and they are worth naming out loud because each has a different owner.

- **The form wall.** Pricing, docs or a datasheet behind a form. The agent has no work email to trade.
- **The human wall.** Signup, trial or purchase that requires a call, a demo, an approval, or a reply from sales.
- **The image wall.** The price, the plan table or the spec exists only as an image, a canvas, a PDF or a video, so it cannot be read as text.
- **The fetcher wall.** Crawler rules, bot protection or a consent interstitial that returns nothing to a non-browser fetcher.

## Order the fix list by steps unblocked, not by severity

Score first, then stop looking at the score. The only useful ordering is: which fix makes the most steps reachable. A price in text on a public page usually unblocks two or three steps at once; schema markup adds a point and unblocks nothing. Effort is the tie-break, never the lead. The rubric, the arithmetic and a worked example are in `references/scoring-rubric.md`; the full check list per step is in `references/step-checks.md`.

## Say what it does and does not predict

It says whether an agent-mediated buying path exists today for the tasks you tested, on the day you tested. It does not predict revenue, and it does not measure whether the brand is recommended in answers, which is a separate measurement with its own panel. Being cited is a marketing outcome, being transactable is a product and ops outcome, and the fixes go to different teams.

## What good looks like

The expert's tell is that the first blocker, not the lowest score, sets the work. A vendor that fails step three is not "60% ready"; its entire evaluation path is closed, and everything downstream of the price is untested until the price is public. Say that in one sentence and the client knows what to do on Monday.

The second tell is refusing to grade design. A beautiful pricing page behind a form is a blocked step, and a plain HTML table with a price and a limit is a pass. The mediocre version of this audit is a 90-item checklist with a percentage at the top, most of it schema and page speed, none of it asking whether anyone can buy.

Good output lets a skeptic re-run one task and land on the same blocking evidence: the exact URL, the exact string that was missing, the exact response a fetcher got. `references/fix-ordering-and-report.md` covers the write-up, the effort trade-off and the questions that come back.

## Rules

- MUST test the raw response as well as the rendered page, and say which one each finding came from.
- MUST name the buying task for every score, and never publish one blended number for the whole site.
- MUST record blocked steps as blocked, and keep them out of the fail count.
- MUST cite the URL and the missing string for every blocked or failed step.
- NEVER report a benchmark, a conversion rate or a share of buyers without a source the client can open.
- NEVER recommend a checkout or signup change that removes a human approval the client's policy requires.
- NEVER sell the audit as lost revenue. It is a readiness gap with a dated test behind it.
