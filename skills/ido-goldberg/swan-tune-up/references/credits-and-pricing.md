# Credits and the two pricing versions

Swan bills in two ways, and an org is on one of them. Read the pricing version from the subscription before you read a single credit number. Every spend check in the catalog depends on it. Never say "this costs credits" without knowing which version the org is on.

## The two versions

| | Per-action pricing (version 1) | Data and intelligence pricing (version 2, since October 2026) |
|---|---|---|
| What costs credits | Almost every action: a CRM note or update (1), a Slack post (1), a code run (1), a web search (1), a page scrape (1), a sequence build (1), plus data lookups (email about 6, contact about 3, phone about 11) and a flat fee for every run a trigger starts | Data lookups at fixed public prices (enrichment, research, scraping, business-event pulls), signal fees when a watch fires, and intelligence credits for the AI's reading and reasoning |
| What is free | The AI's own reasoning | CRM writes, Slack posts, code runs, sequence builds, tickets, notices, file writes, and every run a schedule, webhook, form or CRM workflow starts |
| Fee when a trigger starts a run | Business event 2, Bombora 2, website visitor 2 per person or 1 per company, schedule 1, LinkedIn engagement 1, message received 1, form 1, webhook or integration event 1 (or the integration's own price) | Business event 1, website change 1, website visitor 4 per person or 2 per company; schedules, webhooks, forms, CRM workflows, LinkedIn engagement, message received and integration events: 0 |
| What a "discarded" run costs | The trigger fee plus one credit per action it took before stopping: a run at 1 to 2 credits stopped at once | No fee for most triggers, but the run pays for everything it read before it stopped: about 1 credit per 5,000 characters read before the first gate, so a 9,600-character body costs about 7 per empty run and a visitor run that reads a 31,000-character body about 12. A webhook with a 38,000-character body cost 42 a run |
| What makes a run expensive | Many actions: notes, posts, code calls, lookups | Many paid lookups, and long reads: a run that loads 60,000 characters of instructions, skills and memory pays for them every time |
| Credit totals | One credit per action, so a month is the count of actions | A month can be far larger for the same automations, because every read is charged: one org went from about 4,700 a month on version 1 to about 80,000 a month on version 2 with the same setup; the same webhook cost 2.6 a run before and 42 after. Never convert one currency into the other with a factor; the balance raise at the move is not a rate |
| Where the number lives | The credit ledger and the run totals agree. Model-usage rows exist for these orgs too, priced as if on version 2, but they are not charged: never add them to a version 1 org's spend | The credit ledger holds only data lookups and fees. Intelligence credits sit on the runs (the run's total and the subscription's used counter) and in the usage page and `swan-get-usage`, which add model usage to the ledger. A reader who sums the ledger alone under-reads a version 2 org several times over; a reader who adds model usage to a version 1 org overstates it many times over |

Many orgs moved from version 1 to version 2 inside the last 90 days, so check for both kinds of entries. A converted org can spend several times more a month than before the move, with the same automations. Judge its spend on the new version only.

## Rules for the tune-up

1. **Name the version on the page.** One line under the Numbers table: "Your plan prices per action" or "Your plan prices data and intelligence." Every credit number after it means that currency.
2. **Never mix windows.** When the org moved between versions inside the last 90 days, split every credit number at the move date and compare only within one version. Say the date. A per-run cost before the move is not comparable with one after it. Shares (this automation took 42 percent of its window) compare across the move; amounts never do.
3. **Apply the right fee table.** Check B6 (fee before the gate) and the "discarded run" measure use the version's fee: on version 1 a discarded run costs 1 to 2; on version 2 there is no fee for schedules, webhooks and CRM workflows, but each run still pays for what it reads, so a poll that runs 96 times a day on a long body costs thousands a month. On version 2 the saving of narrowing a source is the read cost times the runs a day. A stop at the top of the body saves the run's work but not the fee; only a trigger setting saves the fee (references/narrow-or-stop-early.md).
4. **Save credits where the version charges them.** On version 1, fewer actions: fewer notes, posts, code calls and polling runs. On version 2, fewer runs that read a lot and stop, fewer paid lookups before the free gate, and shorter reads: re-homing the context (G1 to G3) is a top spend move on version 2, not a hygiene move. Do not propose "stop writing notes to save credits" to a version 2 org; notes are free there.
5. **Read the usage by version, from the right source.** `swan-get-usage` and the usage page include intelligence credits; a raw ledger read does not. When both versions appear in the window, the tool gives the change date and the split; report them in two rows and never add them. "Credits a month, now" on a converted org is the current version's last 7 to 14 days scaled to 30, with the version named.
6. **Never recommend a pricing change to the customer.** Which version an org is on is Swan's decision. When the per-action model explains most of the waste (an integration trigger at 1 credit a run firing 50,000 times), say so in the skill feedback for Swan, not on the customer's page.

## How to read a converted org

Ask: when did the first version 2 entry appear? Everything before it is the old currency. The balance was raised on that day; that is not new spend. The run counts are comparable across the move; the credits are not.
