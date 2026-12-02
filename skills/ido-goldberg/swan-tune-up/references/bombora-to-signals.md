# Moving off Bombora intent

Swan no longer runs the Bombora intent trigger. Every automation on it stops firing. The tune-up finds each one, understands what it did, and rebuilds the same play on signals Swan still has. Treat this as a Win more move, not a repair: the replacement usually reaches more of the right people, sooner, for fewer credits.

## What a Bombora automation did

Read its settings: `accountMode` (TARGET watches a known set of companies; FIND discovers new ones), `topics` (the research topics), `intentLevel`, `firmographics` (size, industry, geography), the companies (domains, a CRM list, or company filters), the schedule and `maxBusinesses`. Then read its body: what it did after a hit (research, qualification, who it contacted, channel, approval) and which Campaign it fed. The body and the Campaign stay; only the signal changes.

## Pick the replacement by what the topics meant

Bombora topics were a proxy for a buying moment. Map each topic family to the signal that shows the moment directly.

| The topics meant | Replace with | Why it is closer |
|---|---|---|
| "They are researching our category" at known accounts (TARGET) | A business-event watch on the same companies, families chosen from the topics: hiring in the department that buys (workforce), funding, new product or office (growth), technology adoption (strategic moves); plus a website-change watch on their careers and product pages | The change itself, not research about it; 1 credit per matching event; unmatched events skip free |
| "They are researching our category" across the market (FIND) | Market discovery on a schedule from PredictLeads: job openings by category and location, news events by category, financing events, technology detections, run weekly, capped like `maxBusinesses`; the body's qualification and outreach stay | Finds companies with a visible reason to act, with evidence to quote |
| "They visit sites like ours" | The website-visitor trigger on the team's own site, with the free stops first | First-party intent, named company, often a named person |
| "They compare vendors" | Competitor moments: technology detections for the competitor's product, competitor page engagers, competitor review scans | The person's own words or tools, not a topic score |
| "They read about the problem" | Public conversations: LinkedIn and community posts that name the problem, on a schedule | A quote to answer, not a score |
| Topics about a tool or platform | Technology detections for that tool (adopted, or last seen more than 30 days ago) | Direct evidence of the stack |

Firmographics carry over as company filters on the watch (size, revenue, market, tag) or as discovery filters.

## Shapes seen in the field

- One topic list copied into many automations that differ only by audience or mode: one watch per company set, not one per copy.
- Regional clones (EMEA by country, each capped at 50 companies a poll): one watch on the union of the company sets, up to 7,500 companies.
- Alert-only bodies (dossier plus an owner ticket, no outreach): the watch keeps the same alert.
- A Bombora automation an agent's review created days before retirement: pause it; it is not a play.
- A Bombora play that still polls keeps paying the fee until it is switched off. Pause first, the same day.
- Orgs with no Bombora automation: skip this page and say nothing.

## Rebuild steps

1. For each Bombora automation, write one line: mode, topics in plain words, companies source, Campaign, what the body does after a hit, results in 90 days (contacted, positive replies, credits).
2. Choose the replacement from the table. One Bombora automation can become two watches (for example workforce and growth) on the same companies; keep them in the same agent.
3. Create the replacement enabled, with the Bombora body's qualification, outreach and stops copied over and the "intent hit" wording replaced by the event. Write one sentence of criteria from the topics so unmatched events skip for free.
4. Keep the Campaign. Keep approval as the Bombora automation had it.
5. Pause the Bombora automation. Delete it after the replacement fires once; its text is in the backup.
6. On the proposal, show the swap as one change with the Bombora results next to the expected results of the replacement.

## What to say when Bombora produced nothing

Many Bombora automations only qualified a company and told a person, and nobody acted. Say this to the team with their own numbers next to it, and use the swap to move the budget to the source that wins in this org (see win-playbook.md). Do not rebuild a play that never worked only because it existed.

Most Bombora automations named a competitor, a platform or a category in their topics (conversational AI, commerce platforms, RevOps, cloud security). The closest replacement for those is a competitor-moments play: technology detections for the named platforms, engagers on the competitor's page, and review-site scans. For "they research our category" with no named product, use hiring in the buying department plus funding and new-product events on the ICP companies.
