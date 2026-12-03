---
name: swan-tune-up
title: Swan tune-up
description: |
  Use this skill when a team that already runs Swan wants it audited and improved: agents that do not reach their goals, too many agents and automations, credits spent on monitors and research that bring no replies, approvals nobody reviews, tags used as lists, instructions nobody can read. Typical asks: "audit our Swan", "tune up my agents", "why are my agents not hitting their goals", "where do our credits go", "simplify our setup". Run it from Claude, ChatGPT, Cursor or Claude Code with the Swan connector attached.

  It produces one page the team can say yes to: the moves that raise replies and meetings first, then the waste to cut, at most five changes, each with what it should move and what it costs or saves a month, plus the safe fixes it already made. Then it applies what the team approves and leaves a rollback.
category: RevOps
workflow: false
tags:
  - RevOps
  - Leadership
---

Use this when Swan has run for a month or more and the question is "is the setup good, and what should change". It is not a first-time setup and not a fix for one broken run. It reads everything, decides, simplifies, fixes what is safe, and asks once.

The output is a tune-up proposal (one page) plus the applied changes and a dated rollback folder in the brain.

## 1. Know the goal before the inventory

Read the organization memory and every agent's goal first. Judge everything against two questions: does this move an agent's goal, and what does it cost.

- A goal says what the agent reaches and by when, with a number: "15 first meetings a month from December". It never says how. When a goal has no number or no period, recommend one that fits the work and the org's history, and let the team adjust it. Check the KPIs too: each must count the goal's result (positive replies, conversations or meetings), never accepted connections, drafts or closed tickets. Every suggested goal and KPI goes in the page's goals table, which never uses one of the five change slots. Measure the rest of the tune-up against it.
- Read the plan and the pricing version before any credit number. Read references/credits-and-pricing.md first: the two versions charge for different things.
- State what each change costs or saves a month. Never warn the team about their credit balance or renewal date.
- When an automation body changed inside the window, say the date and mark that play untested.

## 2. Inventory, one slice at a time

Never load everything first. Start with the three org-level reads that decide where the value is: positive replies by campaign and by source (automations against outreach built in chat), the top spenders by credits, and each agent's last review (its headline, blockers and what it changed). Most tune-ups find their biggest finding here: the play that wins lives in chat, one trigger pays a fee on every event it then discards, or the reviews churn tickets nobody answers. When nobody was contacted in 90 days (the sending runs in another tool, or no sender is connected), rank sources by handoffs posted and tickets answered instead, and say that replies are not visible in Swan.

Then agent by agent. For each agent, note in one line each: its goal and number, its automations (on, off, trigger kind, schedule), runs, failures and credits in the last 30 days, the outreach it produced and the positive replies, its memory size, and the skills it loads. Drop the raw data after each line. Read the body of an automation only when a check flags it. When every agent shares a creation date or most automations were paused on one day, a migration happened: read 90 days and say so. When the org is younger than 30 days, use its whole life as the window and judge each automation on its runs a day. With sub-agents available, give each agent to one sub-agent with the brief in references/sub-agent-brief.md and merge their JSON. Without sub-agents, rank agents by credits, add any agent with more than ten automations and the agent of the kind that produced most replies, deep-pass those, and give the rest the quick checks only.

Then the remaining org slices: senders and approvals, lists and tags, skills, open tickets, connected tools, the agents' pending reminders (a reminder that verifies or re-runs another automation is a hidden automation: fold it into the source), and the automations nobody owns well (one-automation agents, personal clones of the same play).

## 3. Diagnose with the catalog

Run every check in references/findings-catalog.md. Each check names its evidence, its threshold and its default action. The checks that matter most, in order:

1. **Goal gap.** The agent's number against its target, and the stage where people drop out.
2. **Spend without result.** Runs that produce nothing a person acted on, fees paid on events the run then discards, pollers and backups of another automation, cadences out of proportion to what they protect. Fix each with a trigger setting when one exists, otherwise with a stop at the top of the body (references/narrow-or-stop-early.md).
3. **Monitors that should be signals.** A schedule that checks companies for hiring, funding, leadership changes, news or website changes does by hand what a signal watch does per matching event (references/signals-instead-of-schedules.md).
4. **Sprawl.** More than one agent per kind of work, agents with nothing on, personal copies of one play, automations idle for 30 days.
5. **Approvals nobody gives.** Outreach that waits more than a week reaches nobody.
6. **Tags as lists.** A tag that marks a batch, a wave or a target set is a list without its status, owner and date columns.
7. **Instructions nobody can follow.** Long bodies, rules copied into several files, dated patch notes, memory files that grew into run diaries. Re-home the ten heaviest files with references/re-home-context.md, one file at a time, meaning unchanged.

## 4. Find the moves that win

A tune-up that only cuts cost is a failure. Before you write the proposal, find at least two moves that raise the goal's number, and put them first. Read references/win-playbook.md and references/winning-plays.md. To find moves the org does not run yet, read references/angles-that-work.md: 30 angles that won, each with its moment and the library playbook that builds it. The moves come from seven places, in this order:

1. **Scale what already wins here.** The source, play or sender with the best positive-reply rate in the last 90 days gets more volume: a higher cap, a second sender, the same play on the next list. Say the expected replies at the current rate, and write a standing rule into the agent so its reviews keep growing the winner after the tune-up.
2. **Turn the winning chat play into an automation.** When the replies come from campaigns built in conversation, the move is a standing automation on the list the team already works.
3. **Watch the moment, not the calendar.** The moments that win are the ones a buyer creates: a form, a booked call, an event, a reply, engagement on the team's own posts, a fresh public fact. Hiring, funding and intent signals pick and time accounts; they are not the reason to write.
4. **Copy a play that wins across Swan.** references/winning-plays.md holds the plays that won in many orgs, each with its trigger, settings and message shape. Propose the first one that fits this org and does not run there yet.
5. **Make outbound learn.** Most orgs run signal-based or list outbound, and many have no inbound or events. There the first win move is to give the outbound agent Swan's playbook for its kind of work and run a real test: two angles, each in its own Campaign, about 100 people reached each, with the answers to common replies ready before the first send (play 12 in references/winning-plays.md).
6. **Deliver what is already found.** When handoffs, alerts or tickets fail to reach a person (a broken Slack or CRM connection, a channel nobody reads), the move is to send them where the owner works. Count the handoffs a month that would arrive.
7. **Use the capacity that sits idle.** Senders below a third of their daily limits, approved drafts nobody sent, accepted connection requests with no message: name the number and the move that uses it.

Each win move states the number it should move, in replies or meetings a month, and its credits a month. When the org has no reply rate of its own (it sends from another tool, or no reply was positive yet), the number is people reached or leads handed to sales a month, and the page says "replies not estimated". A move without a number is not a move.

## 5. Decide, then simplify radically

Write the target shape before the proposal: at most one agent per kind of work, every automation short with its method in a skill, one list per audience, no clone automations, every monitor on a signal where a signal exists, approvals only where a person reviews. Compare the current shape with the target and keep only the moves that close the gap. If the proposal has more than five changes, it is not simplified yet: merge or drop until it is.

Apply the safe fixes yourself before you present (the catalog marks them): pause dead automations and automatic sends that produced nothing, slow the review cadence of idle agents, drop out-of-proportion cadences to daily, write missing watch criteria, fix broken paths and names, consolidate a memory file, create the list that a tag was standing in for, write the rollback. Everything that changes who is reached, what is sent, what is spent or what is deleted goes on the proposal. In the first 30 days after a migration, still apply the pauses that only stop spend without result (checks B1, B6, B8, C6 and D9). Propose cadence changes and every other pause, so the migration's own effect stays visible. In an org a partner manages, propose body edits; apply only pauses and cadence changes.

## 6. Present one page, get one yes, apply, verify

Write the page with references/proposal-template.md: Simplified Technical English, under 600 words, at most five changes, win moves first. Each change reads what I saw, why it matters, what I suggest, with the decision on its last line. Above the changes, the Goals table and the "Waiting for your yes" list (growth requests and repeated blockers the agents already raised) take no change slot. Ask once. Apply in the template's order, read each change back, and write the summary and rollback to the brain. Suggest the next tune-up in 30 days, and leave the baseline numbers in the summary for it.

## What good looks like

A good tune-up reads like a growth lead's memo, not a scan. Its first change makes the number go up; its cost cuts pay for that. It says "your hiring monitor ran 120 times for 3,100 credits and reached 4 people; a business-event watch on the same list costs about 60 credits a month" and proposes the swap with the exact watch. It cuts 23 agents to 12 and can say what each surviving agent owns. It finds the one agent whose replies are good and asks to double its volume. It leaves the team with fewer files, every one of which they could read in a minute.

A weak tune-up lists forty findings of equal weight, proposes rewrites nobody asked for, changes wording and style, or asks the team to clear a backlog the agent caused.

## Rules

- MUST back up before any change: copy every file you will change or delete to a dated folder in the brain, and write how to restore it.
- MUST judge by outcomes (replies, meetings, actions a person took) and credits, never by run counts or activity.
- MUST change a goal only with the team's yes. Change how an agent reaches its goal, not what it reaches for.
- MUST keep approval where a person reviews within a week, and propose automatic sending only with a daily cap and the stop rule from the catalog.
- NEVER send, delete records or contacts, change a live sequence, or merge or delete an agent without the team's yes on the proposal.
- NEVER propose a trigger setting the trigger does not have. Check references/narrow-or-stop-early.md; when no setting can do it, propose a stop at the top of the automation body and say that the fee stays.
- NEVER rewrite wording for taste. Shorten only what the catalog flags, and keep the rules that stop real harm.
- NEVER present more than five changes or more than 600 words. Simplify first. Every change reads as what I saw, why it matters, what I suggest, in short plain sentences.
