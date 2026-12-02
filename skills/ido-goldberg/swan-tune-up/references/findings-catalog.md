# Findings catalog

Every check has evidence, a threshold and a default action. "Fix myself" means the change is reversible, changes no outreach, no spend and no data, and goes in the "Safe fixes" part of the proposal with its rollback. Everything else is a decision on the proposal.

Thresholds are starting points. Read the pricing version first (credits-and-pricing.md): the fee tables and the meaning of a cheap run differ between the per-action version and the data-and-intelligence version, and a window that spans a move between them must be split at the move date. Scale spend thresholds to the org: "a lot" means more than 3 percent of the last 30 days' spend, or of the plan divided by 12 on an annual plan. In an org a partner manages (members from an agency domain), propose body edits and apply only pauses and cadence changes. Say why when you deviate.

## Default goals by kind of work

Read the agent's KPIs and its last reviews before you flag a goal; targets often live there. When none exists, recommend one of these and let the team adjust.

| Kind of work | Goal shape | Default number |
|---|---|---|
| Outbound, signals, ABM, win-back, warm intros | first meetings or positive replies a month | positive replies: 1 per 100 reached; meetings: 15 a month for a team, 4 for one seller |
| Inbound | every request answered within a day; meetings booked from inbound | 100 percent within one business day |
| Website and LinkedIn pipelines | conversations a month from visitors or engagers | 2 to 5 a month |
| Events | positive replies per event campaign | 20 percent of people reached |
| Meetings and deals | meetings with a dated next step; replies answered | 80 percent of meetings; replies within one business day |
| Trials and onboarding | trials that become paid | the org's last 90-day rate plus a third |
| Customer success | alerts acted on within 7 days | 1 action per alert |
| Support | tickets resolved within SLA | 90 percent |
| Records | records out of sync or blank | zero older than 7 days |
| Intel and reports | findings a person acted on | 1 a week |

## A. Goals and results

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| A1 Goal or KPIs not measurable | Agent goal, the KPIs in AGENT.md (the agent's reviews count the KPIs, not only the goal), last review | The goal has no number, no period, or method words (sources, channels, approvals). Or a KPI counts a proxy instead of the goal's result: accepted connections, drafts, runs, or Swan tickets closed. When every goal shares one template and one date (a migration wrote them), write one org-level finding, not one per agent | Recommend a goal with the outcome, the number a month and the period, from the table above and the org's last 90 days. Rewrite the KPIs so each counts the goal's result: positive replies, conversations or meetings. Both go in the page's goals table, never in a change slot; the team edits the numbers when it says yes. Move method text to the agent's rules | Recommend: yes. Write it: after the yes |
| A2 Goal not moving | Outreach analytics and runs, 30 and 90 days | 0 positive outcomes in 90 days with more than 50 contacted, or 0 runs | Stop the sources that produce nothing; scale the one with results. When 200 or more people were reached with no positive reply, the next test changes something the buyer sees: the message, the offer, the channel or the persona. A new source with the same message is not a new test | No |
| A3 Winner starved | Analytics by automation and by campaign | One source holds most positive replies but a small share of volume | Raise its cap or volume; name the number expected. Write a standing rule into AGENT.md so the agent's reviews keep doing it: give a source more volume when its positive-reply rate is twice the agent's average over 20 or more people reached | No |
| A4 Reviews on idle agents | reviewEveryDays; runs; outcomes | Daily or three-day reviews on an agent with nothing on, or no outcomes in 30 days and no experiment running | 7 days with an experiment running, 14 otherwise. In the 30 days after a migration (all agents share a creation date), propose instead of apply | Yes, except after a migration |
| A5 The winning play lives in chat | Analytics by campaign vs by automation | Most positive replies come from campaigns built in chat, not from an automation | Propose one standing automation for that play under the agent of its kind, with the list it works from | No |
| A6 Heartbeat stopped | The date of the agent's last review against reviewEveryDays | The last review is older than twice the review interval | Report it on the page in one line; check that the agent and its review are still on | Report |
| A7 The same blocker in every review | The blockers of the agent's last reviews | The same blocker in 3 reviews or more | One ask in the page's "Waiting for your yes" list, with the person who can clear it; the reviews stop asking again | Report |

## B. Spend

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| B1 Runs without results | Credits and parent runs 30 days (children count with their parent); outcomes; tickets answered as a share; replies in its destination thread; the agent's own review when a thread cannot be read | More than 3 percent of monthly spend (last 30 days, or the plan divided by 12 on an annual plan), or more than 100 runs, with no positive outcome, no ticket answered and no reply in its thread. A run that completes but reports the platform refused its core action (403, release rejected, no data) counts as 0 results | Pause; when another system acts on the record it writes (a CRM routes it), gate instead of pause; propose replacement with a signal watch or deletion | Pause: yes. Delete: no |
| B2 Cadence out of proportion | cron; what the run protects; credits per caught event. An automation created inside the window is judged on its run rate per day, not its 30-day sum | Runs more often than the thing it protects can change, or more than 200 credits per event it caught. A double cron that works around daylight saving is not a finding | Daily, or twice a day for a safety scan whose next step is days away | Yes, when the body shows no event that must be caught within the hour |
| B3 Research before the gate | Body: enrich, research, lookup, long reads or writes before a free check | Paid lookups, notes or posts before the records, CRM, size or tag gate | Write a "Stop first" section at the top of the body as references/narrow-or-stop-early.md shows: free checks on the event and the Swan record, no work on a miss; move the long method into a skill opened after the stop | Yes |
| B4 Reports nobody reads | Report automations; replies in their destination thread; the agent's own reviews (read them before pausing: a review may name the one report people use) | 0 human replies to the last 5 reports, or the agent's review says no decision came from them. A digest sent as a direct message to one person has no thread to read: ask that person once | Pause for 2 weeks; keep only if someone asks for it; ask Swan to read the thread when the client cannot | Yes, except digests to one person: ask first |
| B5 Reviews that mostly open tickets nobody answers | Tickets opened by reviews in 30 days; how they closed | More than half expired or dismissed | Slow the reviews as A4 says and reduce what they ask; one ticket per review | Yes |
| B6 Fee before the gate | Event triggers whose runs end at the version's fee (1 to 2 credits on per-action pricing; the signal or visitor fee on data-and-intelligence pricing, where schedules and webhooks have no fee) with "no change", "out of territory", "not a buyer" | More than half of runs discard the event, and the version charges a fee for them | Sort each discard reason with references/narrow-or-stop-early.md. A reason a trigger setting can express goes into the setting (it saves the fee and the run). Any other reason becomes a stop at the top of the body (it saves the run's work, not the fee); say that the fee stays and report the missing setting to Swan. For website visitors, no setting filters on size, industry, ICP fit, target market or page: never propose these as settings | Apply the setting when it exists; write the body stop as in B3 |
| B7 Pollers, backups and verifier reminders | A schedule or a reminder that re-reads, verifies or re-runs another automation's output, or that checks on a cadence for an event a native trigger already catches (a calendar poll beside a calendar-event trigger). Compare the backup's credits with the trigger it guards | Any | Fold it into the source automation and let the source notify directly. For a backup of a native trigger: pause it, or run it at most hourly when it also corrects moved or cancelled items | Propose |
| B8 Discovery scans that find nothing | Scheduled discovery over companies not in Swan | 3 runs in a row with 0 qualified | Pause; propose a different source or query | Pause: yes |
| B9 Chat spend without a play | Credits by teammate; sequences each person built; contacts enriched vs messaged | One person over 25 percent of the month's credits on research, enrichment or code with no sequence sent, or enriched contacts nobody messaged | One rule in organization knowledge: enrich a contact only when it enters a sequence or a call queue; the paid lists get a sequence (a win move) | Propose |
| B10 Event storms | Runs per day per trigger, week over week | More than 1,000 runs of one trigger in a day (a bulk CRM edit, or a shared CRM object that fires on every record), or runs a day up more than 10 times week over week on the same companies | Narrow the trigger at the source or move it to a CRM list trigger; state the credits a month it saves | Report: yes. Fix: as the source allows |

## C. Monitors that should be signals

Applies to schedules over companies already in Swan (records, a list, a tag, a CRM list). Net-new discovery over the open market stays a schedule and goes through B1, B3 and B8.

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| C1 Scheduled hiring, funding, news, leadership monitor | SCHEDULE body checks known companies for job posts, hiring, raised, funding, appointed, leadership, news, partnership, acquisition, expansion | Any | Replace with a business-event watch on the same companies (see signals-instead-of-schedules.md); pause the schedule after the watch fired once | Build the watch: no (new spend). Pause after the first fire: yes |
| C2 Scheduled website checks | SCHEDULE body fetches company pages to see what changed | Any | Website-change watch, daily, 1 credit per change | Same as C1 |
| C3 Scheduled visitor or engagement scans | SCHEDULE body reads website visitors or LinkedIn reactions | Any | The visitor or LinkedIn-engagement trigger | Same as C1 |
| C4 Watch without criteria | A business-event watch (any signal family) or a website-change watch with empty criteria | Any | Write one or two sentences of criteria about the event itself (role, seniority, department, round, kind of change) so unmatched events skip for free. Company traits go to `companyFilters`, relationship checks to a stop in the body: the criteria judge sees only the event (references/narrow-or-stop-early.md) | Yes |
| C6 Bombora intent automation | Trigger type BOMBORA_INTENT in any state, and any schedule, skill or tag that calls a Bombora tool | Any: Bombora is retired; until it is switched off it still polls and pays the fee | Pause the same day. When the Bombora play produced at least one positive reply, rebuild its body on the closest signal as bombora-to-signals.md says and show it as a Win more move; otherwise it is a pause in Already applied with its numbers. Regional clones with one topic list become one watch on one company set; alert-only bodies become a watch with the same alert | Pause: yes. Build: no |
| C5 Watch with loose criteria | Sampled runs of the watch | More than 70 percent of runs end as not relevant. A rule in the watch's criteria runs before the fee; the same rule in the body runs after it | Move each rule to where it can be judged: event rules (roles, departments, changes the org sells to) into the criteria, company rules into `companyFilters`, relationship rules into a stop at the top of the body. Remove ICP or size wording from the criteria: the judge cannot see it and lets the event through | Yes |
| C7 Scheduled CRM poll | A schedule that reads the CRM every hour or so for stage changes, new deals, bookings or field updates, often with a state copy in a sheet | Any. On data-and-intelligence pricing the poll has no fee but every empty run pays its read: runs a day times the read cost is the saving | The CRM's workflow trigger fires once per change; keep the run's body; drop the state copy. When the replacement watch already exists next to the schedule, delete the schedule | Propose; build after the yes |
| C8 Signals that end in a note | Event or watch automations whose body forbids drafts, tickets and notices (a suppression paragraph) and only writes CRM notes | 0 people contacted in 90 days while the trigger keeps running | Add the draft step back, with approval, or pause the trigger: a note nobody reads is not a result | Propose |

## D. Sprawl

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| D1 Two agents, one kind of work | Agent goals mapped to the library kinds (inbound, outbound, ABM, signals, website, LinkedIn, events, meetings, win-back, warm intros, calls, support, success, billing, records, intel, partners). Personal copies of an org agent count | Two or more agents on one kind | Merge into one; keep the one with results | No |
| D2 Agent with nothing on | Enabled automations | 0 | Delete, after moving anything worth keeping | No |
| D3 One-automation agents | Automations per agent | 1, and another agent of the same kind exists | Move the automation; delete the agent | No |
| D4 Per-person clones | Same play as a personal automation per teammate | 3 or more copies | One org automation with the sender list, or one run per timezone group that writes per person | No |
| D5 Dead automations | Runs 30 days; enabled; created before the window; the cron against the cadence the body states | Enabled, created more than 30 days ago, and 0 runs in 30 days on a schedule or a watch. A yearly cron on a body that says daily is a broken cron, not a dead automation: fix the cron. One-time reminders and batch runs fire once by design and are not automations: leave them out of every count | Pause now; propose delete | Pause: yes |
| D6 Long-disabled automations | enabled false; last run | No run in 90 days | Delete schedule ones (rebuildable from text); keep webhook, form, CRM-workflow and integration ones parked 30 days, then delete | No |
| D7 Failing automations | Failed share; completed runs whose summary says blocked, 403, unavailable | More than 30 percent failed in 30 days, or 3 blocked summaries in a row | Diagnose the first stage that diverged; fix the owning file | Fix: yes when the cause is a path, a removed tool name or a missing tool on the agent |
| D8 Plays that outlived their event | Automations and skills named after an event or a date; pilots with an end date in their body | The date passed, or the pilot's end date passed and its cron still runs | Pause the automation; archive the skill | Pause: yes. Archive: propose |
| D9 Dead integration, live spend | Integration status; automations that call it; completed runs whose summary says the destination was unavailable (a run can complete while its Slack post or CRM write failed) | The connection returns errors and automations still run against it | Pause them until the connection is fixed; name what the team must reconnect | Pause: yes |
| D10 Heartbeat churn | Automations created, re-enabled or rebuilt by the agent's own reviews (the automation's frontmatter says the agent created it) | Any that sends automatically without a person's yes (a review's own "below threshold" approval is not a yes; only an answered ticket is), or more than 3 review-created automations in 7 days, or a rebuild that recreates paused automations under new names | Pause the senders. Keep an experiment only when it has a read date and reaches about 100 people before that date; an outreach experiment that reaches 2 to 5 people a week cannot show a result, so give it the volume or stop it. Score experiments on all replies, not only positive ones. Slow the reviews as A4 says | Pause: yes |

## E. Approvals and sending

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| E1 Backlog | Sequences awaiting approval | More than 20 older than 7 days, or expiries | Withdraw stale drafts; propose automatic sending for the automation with a daily cap of 10 and the stop rule | Withdraw: no. Propose: yes |
| E2 Approval where nobody reviews | Rejected share and average wait of the last 50 reviews | Under 5 percent rejected and average wait over 24 hours | Automatic sending at most 10 a day; back to approval when more than 10 percent of 20 sends bounce or 3 negative replies outnumber positives | No |
| E3 Sender holds | Senders with requiresApproval | Used by an automation meant to send automatically | Name it; the team decides | No |
| E4 Disconnected sender in use | Senders status; automations naming it | Any | Name it; the automation is paused until reconnected | Pause: yes |
| E5 Automatic sends with no result | Auto-sent sequences by automation | 0 positive after 50 contacts, or negative replies outnumber positives. When E2 and E5 both fire on one automation, E5 wins | Pause; back to approval | Pause: yes |
| E6 Sender capacity as the bottleneck | Sequences waiting for daily limits; the sender's actual sends in the last week | More than 50 for more than 7 days while the sender sends near its limit. A queue that waits while the sender sent almost nothing is a stuck session or a paused sender: E4 first | Stop the lowest-yield source feeding the queue; raise limits only on senders with results | Propose |
| E7 No sender connected | Senders list | No live email or LinkedIn sender, or all removed | The first line of the proposal: name who reconnects which inbox; no outreach move can run before it | Report |
| E8 Connection-first sequences that die at the request | Connection requests sent vs accepted, 90 days | Under 25 percent accepted and most sequences end expired | First touch by email where an address exists; the LinkedIn request as step two | Propose |

## F. Data

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| F1 Tags as lists or statuses | Tag names like list, batch, wave, tier, score, q1, cohort, target, stage; tags kept exclusive by a sync automation | 10 or more tags and 0 lists, or any tag family that carries a status | One list per audience with status, owner, next step and date; a status becomes one field; keep the tag only while a trigger filters on it | Create and fill: yes. Remove the tag: no |
| F2 Status in memory files | Record memory lines used as a status | More than 50 records | Move to a list column or a record field | Propose |
| F3 Lists without an owner or status | List attributes | A list an automation works from with no status column | Add the columns the automation writes | Yes |
| F4 Lists as batch logs | Many lists named per person, per batch or per date | More than 10 of one family | One list with a batch or owner column; archive the rest | Propose |
| F5 Record cap | Live records per object (the cap is per object; a custom object used as an event log hits it first) | Over 40,000 of the 50,000 cap on any object | Archive stale records; an event log of per-run rows moves to a dated file or gets a retention rule; propose | No |

## G. Instructions, skills and memory

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| G1 Long automations | Body length; characters a run reads (automation plus skills plus agent files). On data-and-intelligence pricing every read costs intelligence credits, so this is a spend check too | Over 6,000 characters, or a run that reads over 40,000 characters | Re-home with re-home-context.md: facts to the brain, rules to the agent, methods to a skill, lessons to memory; keep trigger, qualification, output and stops | Yes, for at most ten files per tune-up, the heaviest first, with the backup and a read-back |
| G2 Rules copied across files | Same normalized sentence in 3 or more files (find them with code, by hashing sentences); identical bodies across watches of one family | Any | One home: SWAN.md for org rules, AGENT.md for agent rules, a skill for method; the copies become one line each | Yes, within the ten-file budget |
| G3 Dated patch notes | "As of", "UPDATE:", dates inside instructions | Any | Rewrite the rule in place as the current rule; the why goes to memory under Decisions when it matters. Keep one authorization line per file when the org's own gate requires it | Yes, within the ten-file budget |
| G4 Skill weight and loops | Number and size of org skills; skills that load each other; use counts over time (last-used dates are unreliable when every run touches the index) | More than 500,000 characters of skills, or a cycle of 3 or more | Archive skills with no use in 60 days by use count; break the cycle; one entry skill per kind of work | Propose |
| G5 Memory as diary | Agent memory over 4,000 characters, or per-run entries. Above 5,000 characters Swan tells every review to tidy the memory, so a file near that size is rewritten every day and loses lessons | Any | Consolidate to under 4,000 characters: decisions by a named person, one rule per lesson, live bets with read dates, one line per experiment with its score in the experiment's own file. Drop lessons that only repeat a tool's error message. Archive the rest | Yes, with the archive copy |
| G6 Shared tool quirks | Same tool lesson in several agents' memory | 3 or more agents | One org note; link from each memory | Yes |
| G7 Broken paths and removed tools | Instructions naming a path, tool or skill that does not exist | Any | Fix the reference | Yes |
| G8 Skills as state, code or secrets | Skills holding a person's work state, a progress log, a data cache rewritten daily, a software project (many script files with tests), a token or a key; automations that write a fallback file per run; lock files, leases and state ledgers that automation bodies keep | Any. Scripts a person runs from chat are fine | State to a list or a memory file; a software project to one skill that names its entry point, the rest archived, and its automations rebuilt on native triggers; secrets to a named secret; per-run files to one state file | Propose; secrets: yes, remove the text |

## W. Win more (always on the proposal, first)

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| W1 Scale the winner | Positive-reply rate by automation, campaign and sender, 90 days | One source beats the others and runs below its sender limits or cap | Raise its cap or add a sender; expected replies at the current rate | No |
| W2 Chat play to automation | Positive replies by source | Most positive replies come from conversations | One standing automation on the list the team works | No |
| W3 Unwatched moment | Trigger catalog vs the org's automations | A signal that fits how this org wins is not watched | One watch on the named companies, with criteria; its first result | No |
| W4 Play that wins across Swan | winning-plays.md and the tiers in win-playbook.md vs the org's plays | A Best or Strong play fits the org and does not run there | Propose it as the recipe in winning-plays.md says, with its trigger, settings and first result | No |
| W5 Idle capacity | Sender daily limits per mailbox that sent in the last 30 days (several rows can be one inbox) vs sends by channel; approved drafts stopped before any message; accepted requests without a message (finished sequences with a connection accepted and no message sent) | Idle capacity next to a play with sequences waiting, or more than 20 approved drafts unsent, or more than 50 accepted requests unmessaged. Idle capacity alone is not a finding: most orgs have it | The move that uses it, with its number | Propose |
| W6 Bombora swap | BOMBORA_INTENT automations | Any | The replacement from bombora-to-signals.md, shown as a win move with results next to the old ones | Build: no. Pause the old one: yes |
| W7 Deliver what is already found | Handoffs, alerts and tickets in 30 days; run summaries that say the post or write failed; tickets that expired unanswered in a channel nobody reads | A play finds qualified people or accounts, and more than a third of its output never reaches a person | Send the output where the owner works (a CRM task, an email to the owner) until the channel is fixed; count the handoffs a month that would arrive | No |
| W8 Growth request waiting for a yes | Open tickets from the agents' reviews that ask for more contacts, a higher cap, a new list, a new sender or more budget; their age | Older than 2 days | One line each in the page's "Waiting for your yes" list, with the expected result; apply it on the yes | No |
| W9 Outbound agent without its playbook | Agents that message new prospects (signal-led selling, targeted outreach, ABM, win-back, or any agent whose automations start cold sequences); the skills on each; its rules | The agent lacks Swan's agent-library method for its kind of work (the outreach, outbound-improvement and method skills), or writes with an older outreach skill | Propose "Give {agent} its playbook": install the library skills for its kind on the agent, add the library's experiment rules, keep its goal and automations, then start the first test as play 12 in winning-plays.md describes | No |

## H. Coverage

| Check | Evidence | Threshold | Default action | Fix myself |
|---|---|---|---|---|
| H1 Demand not handled | Website visitors, demo forms, replies, bookings with no automation on them, or a handler with no source (0 events in 10 runs) | Any | Propose the library agent for it, one automation, on; or name the source the team must connect | No |
| H2 Method not tried | The agent's library catalog methods vs its automations | A method whose "fits when" matches the org | Propose one, with its first result and credits per run from the catalog | No |
| H3 Tools missing | Integrations status vs what automations need | A connected tool not on the agent, or a tool missing | Add to the agent; or name the connection the team must make | Add to agent: yes |
| H4 Half the play lives outside Swan | Webhook automations with tiny bodies fed by n8n, Zapier or Clay; sending in Instantly, Amplemarket or Nooks; judgment or routing in another system | Any | Say so on the proposal and ask the team for that system's reply numbers; the Numbers table says "0 visible in Swan" rather than 0 | Report |

## Order on the proposal
0. Win more moves first (W), at least two.
1. Anything that reaches the wrong people, sends what it must not, or sends automatically with no result (E5, D10).
2. Spend without result (B, C).
3. Goals not moving and the winning play without an automation (A). Goal and KPI numbers (A1) go in the Goals table, and A7 and W8 go in "Waiting for your yes"; neither takes a place in this order.
4. Sprawl (D).
5. Approvals (E).
6. Data and instructions (F, G).
7. Coverage (H).
