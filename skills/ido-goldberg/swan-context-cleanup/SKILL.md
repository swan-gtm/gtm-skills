---
name: swan-context-cleanup
title: Swan context cleanup
description: |
  Use this skill when a team's Swan setup has grown past what its agents can follow: the same rule written in many skills and playbooks, older copies of a rule that still say the opposite, skills that hold rules, facts or past events instead of steps, long playbooks, agent memory that became a run diary, and agents that block work the team already allowed. Typical asks: "clean up our Swan context", "simplify our skills", "our agents read too much", "Swan still follows an old rule", "why does Swan block what we allowed", "reorganize our Swan setup". Run it as an admin from Claude, Claude Code or another client with the Swan connector attached.

  It rebuilds the setup so that each statement lives in one place, the right place, and other files link to it. First it shows one page: what goes where, the conflicting rules it found, the skills it removes, combines and moves, and the questions only a person can answer. After one yes it applies the whole change (Swan asks once more for each delete), keeps a backup of every file it touched, and can undo all of it or one file.
category: RevOps
workflow: false
tags:
  - RevOps
  - Leadership
---

Use this when Swan has run for some weeks and its rules, skills and playbooks have grown by addition. It is not a first-time setup and not a fix for one broken run. It does not change what the team targets, who sends, or what agents aim for. It changes where each statement is written, so that every run reads one current version of it.

The output is a cleanup page, the applied change, a cleanup note in the brain, and an undo path for every file.

Never ask Swan's own agent to do the cleanup. An agent that edits its own instructions keeps old text "to be safe": in one org it shortened the skills by 3% and kept all 107 rule passages it found. Do the reads and writes yourself with the direct file tools.

## 1. Measure, then plan the sessions

Count the characters of every file in scope before you read any of them. The scope, the commands and the size rules are in swan.md. Tell the admin three numbers before you start: the characters in scope, the number of live automations, and the number of sessions the cleanup needs. A setup above about 300,000 characters is cleaned area by area: the org files first, then one agent at a time, then the shared skills. Save the state of each area in the cleanup folder, so a new session continues where the last one stopped.

## 2. Map what is there today

Label each file by what it holds, with references/what-goes-where.md. Most of the value is in five findings:

1. Skills that hold no steps: rules, facts, one event, a sender's voice, saved data or history.
2. Rules in the wrong place: always-true org rules inside skills, and rules for one task in SWAN.md, AGENT.md or a shared rules page that every run reads.
3. The same rule in three or more files. Find copies with text search, not by reading.
4. Dated patch notes ("UPDATE Dec 9: ...") that sit next to the rule they changed.
5. Skills that no live automation names, no agent lists and no live file links.

## 3. Build the rules ledger and settle conflicts

Write every hard rule to a ledger: approvals, caps, holds, bans, do-not-contact, sender, channel, automatic sending. Each line has the exact words, the file, who saved it and when. Then group the rules by subject and settle each conflict in the order that references/rules-and-conflicts.md gives. The newest rule a person wrote wins. A rule never wins because it is stricter. When two people disagree, it is a question, and the current behavior stays until someone answers.

Then give each rule its home: the most specific place that covers every run that must obey it. A rule for one step of a skill goes on that step. A rule for one skill goes in that skill, for one automation in its playbook, for one agent in its AGENT.md. Only a rule that is true for every run, every time, goes in SWAN.md. A rule that appears in many files is not an org rule for that reason; it is usually one check that many skills share, and it goes into the skill that does the check. Never collect rules on a shared rules page that other files link. Then cut the rules that ended, merge the ones that overlap, and ask about the ones that may be stale.

## 4. Plan the new layout

Write the target tree before you write any file. Each statement ends in one state: kept in one home, merged into another statement, dropped with a reason, or a question. Combine skills that share most of their steps, with references/skill-families.md. Some text is safe to remove only if an automation pauses or a setting changes at the same time. List those as "apply together". When the admin says no to the pause or the setting, keep the text.

## 5. Write drafts, check them, test them

Write each new file as a draft from its own statements, within its budget (references/rewrite-and-check.md). Never cut a step to fit a budget: move it to a reference file. Run every check on the drafts. Then replay 5 to 10 real requests and runs from the last 30 days: answer each one with today's files and with the drafts, and compare the decisions. Repair each case that lost a protection, and test it again. Also count the text each of those runs reads, before and after. When a run would read more after the cleanup, the layout is wrong: most often, rules moved up to a file that every run reads.

## 6. Show one page and get one yes

Write the page with references/cleanup-page.md. It opens with the what-goes-where map, then shows today's mess in numbers and the worst conflicts, then the changes by skill name, then the questions. Ask once. A change that a question blocks waits; the rest goes ahead. Swan still shows its own approval form for each delete and each undo. Say on the page how many to expect, and do the deletes last, together.

## 7. Apply, read back, close

Back up, apply the whole change in one session, and read back every file (swan.md). Re-read each file just before you write it: when a person changed it after your read, skip it and say so. Write the cleanup note, answer the questions the admin answered, and suggest a check of the rewritten automations' runs after 7 days.

## What good looks like

A good cleanup reads as a short list of decisions, not a scan. A team with 138 skills ends with 35: 22 removed because nothing used them, 62 combined into 10 procedures, and 29 moved to knowledge pages, event folders and writing instructions. The page shows the 18 rules where older files still say the opposite, each with the wording the team set and its date. SWAN.md goes from 11,000 to 6,000 characters, and every playbook of a live automation fits in 4,000. The replay finds no case that lost a protection, and the admin can say where any rule lives in one sentence.

A weak cleanup shortens each file where it sits. In one dry run, 94% of each skill's text stayed in the same skill, and nothing got simpler. Other weak results:

- "No weekend sends are requested" becomes "Send nothing on weekends".
- An exception for one skill moves to SWAN.md and applies to every agent.
- "In the last 12 months" gets added to a stop that had no time window.
- A live rule disappears while its question waits for an answer.
- Rules leave the skills that use them and go to one shared rules page. In one org, 263 task rules went to a rules page and 7 topic pages because each appeared in several skills. Every run then read them, and the rule text per run doubled, from 52,000 to 113,000 characters.

## Rules

- MUST back up every file that has no version history before the first write, and write the undo steps into the cleanup note.
- MUST keep the meaning of every rule. A stop, an exclusion, an approval or a cap moves; it never weakens or tightens.
- MUST put each rule in the most specific place that covers every run that must obey it. SWAN.md holds only rules that are true for every run, every time.
- NEVER create a shared rules page, or lines such as "apply the rules in RULES.md".
- NEVER retire a protective rule without the yes of a person who can decide it.
- MUST apply only after the admin's yes on the page, and apply the whole change in one session.
- NEVER send a message, change a live sequence, delete a record, an agent or an automation, or change an agent's goal.
- NEVER rewrite the playbook of an automation that is off, or another person's personal agents and skills.
- NEVER change a sender's writing instructions without the sender's own yes.
- NEVER leave lines that point at removed rules ("these rules replace the old ones").
- In an org that a partner manages for a client, run it only with the client's yes.
