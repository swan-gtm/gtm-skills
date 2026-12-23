# Rewrite, check and test

## Write each file from its statements

Write a new file only from the statements the plan gave it. Do not bring back text the plan dropped, and do not add new rules.

- **Lead with the current state.** "Do not send to agencies", not "UPDATE Nov 12: we no longer send to agencies". When the reason matters, put the dated decision in the agent's memory.
- **Link, do not copy.** Name the home by full path: "Check the [do-not-contact list](/brain/workspace/org/do-not-contact.md) before any outreach."
- **Never cut to fit.** When a file goes over budget, move the steps that overflow to a reference file and link it. Log each move. A writer that drops a step or a number to fit a budget has lost content.
- **No pointers to the past.** Never write "these rules replace the old ones", "ignore the old branches" or "see the removed skill". The new file is the only version.
- **Keep ids.** A rewritten skill, agent or automation keeps its id and frontmatter.

## Shape of each home after the rewrite

| Home | Holds | Never holds |
|---|---|---|
| SWAN.md | Only the rules that are true for every run, every time; one or two lines per subject that every run must know, each linking its knowledge page | Rules with an exception or for only some work, steps, events, voice, history |
| AGENT.md | The goal; rules for every automation of this agent; the skill list | Rules for one automation or one skill, steps, facts, run notes |
| PLAYBOOK.md | What starts it and which events qualify; what is special to this automation (list, sender, caps, approvals, holds, notifications); the skill it follows, by link | A copy of a SWAN.md or AGENT.md rule; steps that a skill holds; schedules already in config.json |
| SKILL.md | The steps of one task; checks inside a step; the rules its steps apply, each on its step; the output shape | Always-true org rules, agent rules, links to a rules page, facts, voice, data |
| MEMORY.md | Hypotheses, Decisions (dated), Lessons (with evidence) | Run logs, queues, copies of rules |

A rewritten playbook should answer seven questions and nothing else: what the run is for, which event qualifies, what to read, what to decide, when to stop, where the result goes, who hears about it.

## Checks on the drafts

Run all of these before the page. Fix the drafts until each passes.

1. **Every ledger line has one state.** No hard rule lives only in a question.
2. **Every kept rule is in its home with the same meaning.** Compare each rewritten rule with its ledger words for each trap in references/rules-and-conflicts.md.
3. **Budgets.** Every file is within its budget, or the plan says why (saved data that a daily run updates can go over).
4. **Skills are procedures.** Each kept skill has steps and a task name. No always-true org rule and no agent rule sits in a skill.
5. **Rules are in the most specific place.** Read each rule in SWAN.md and ask: is it true for every run, every time, with no exception? When the answer is no, move it down to the agent, automation, skill or step that obeys it. Read each rule in AGENT.md the same way. No file links a shared rules page, and no line says "apply the rules in".
6. **Links resolve.** Every full path in a draft exists in the drafts or in the live files that stay. No live file links a file the plan removes.
7. **Reach.** Every skill a live playbook names is in its agent's skill list or linked by path.
8. **Apply together.** When a live playbook loses its steps because the work ended, its automation pause is on the page in the same change. When a setting replaces text, the setting change is on the page too.
9. **Automatic sending.** Every live automation that sent automatically before still says so.
10. **Size before and after.** Count every file in scope after the change, also the files the plan does not touch. Counting only the rewritten files overstates the cut.
11. **Text read per run.** For each replay case, add up the files the run loads by itself (SWAN.md, USER-PREFS.md, AGENT.md, the agent's MEMORY.md, PLAYBOOK.md) and the files it opens (skills, reference files, pages). Do it with today's sizes and with the draft sizes. A total that goes up fails the check, even when the whole setup got smaller. The usual cause is a rule that moved to a file more runs read.

## Replay real work

Pick 5 to 10 cases from the last 30 days: chat requests that touch the rules you moved, and runs of the live automations you rewrote. For each case:

1. Write the input: the request or the event.
2. Answer it with today's files only: what Swan would do, which rules apply, what it would refuse.
3. Answer it with the drafts only.
4. Compare: same, better, worse, or different. Mark "lost a protection" when the draft answer skips an approval, a hold, a cap or a stop that today's answer applies.
5. Count the text the case reads, before and after (check 11).

With sub-agents, give steps 2, 3 and 4 to three separate sub-agents, so the second never sees today's files. Without them, answer step 2 for all cases before you read any draft.

Repair each case that lost a protection or got worse: fix only the lines the comparison names. Then run steps 3 and 4 again on the repaired drafts. Stop after two repairs and list what is left on the page.

The replay checks only what the cases touch. The ledger check covers every hard rule. Together they are a good check, not a proof: say so on the page.
