# Merge agents and consolidate memory

Merging is not moving files. The target agent needs one goal, one memory and one set of rules that its automations can follow without reading the history of three predecessors.

## Target shape
One org agent per kind of work. The kinds Swan's library knows: inbound requests, outbound (signals, intent, hiring, ABM accounts, champions, lost deals), website visitors, LinkedIn engagement, events, meetings and deals, trials and onboarding, customer success, support, billing, records and funnel bookkeeping, market and competitor intelligence, partners or agencies. A personal agent only for a play that needs one person's own inbox, calendar or LinkedIn and that no other teammate runs.

## Order
1. Write the target AGENT.md: a goal that names the outcome, the number and the period and nothing about how, the union of tools and skills of the sources, KPIs, the standing rules that survive (who approves, who is excluded, what never sends), review cadence. Keep the body under 3,000 characters; methods go to skills.
2. Move the automations into the target (they keep ids, webhooks and history). Move parked ones too.
3. Write the target MEMORY.md from the sources, then move the notes and experiment files. Delete nothing from the sources until the proposal's yes.
4. Grep every moved automation for the old agent folder path and rewrite it.
5. Retire the sources: after the yes, delete them. The backup holds their memory.

## Consolidating memory (never paste)
Read every source MEMORY.md and the files it links. Write one file with three sections:
- **Decisions**: rulings by a named person with the date, and configuration choices still in force. Drop decisions that are already written into an automation or that a later decision replaced.
- **Lessons**: one rule per line, with the one piece of evidence that proves it. When two sources learned the same rule, keep the stronger evidence. Tool quirks that any agent could hit go to one shared org note, linked from here.
- **Hypotheses**: every live experiment with its bet, its comparator, the number expected and the read date. These carry over whole.
Leave out: run diaries, pass logs, per-run receipts, "validated on" notes past their date, and anything about an account (that goes to the account's memory).
Keep the file under 4,000 characters: above 5,000, Swan tells every review to tidy the memory, and the daily rewrite loses lessons. Experiment scores go to each experiment's own file, with one line per experiment in MEMORY.md. Put the sources' paths in the first paragraph so a reader can find the full history.

## What each surviving agent should own
Write it in the proposal as one line per agent: the kind of work, the goal (outcome, number, period), and the automations it runs. If a line cannot be written in one sentence, the agent is still two agents.
