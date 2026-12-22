# What goes where

Each kind of statement has one home. To place a statement, ask what it is. The answer gives the home. Other files link to the home and never restate it.

## The map

Ask the questions in order. Stop at the first yes.

| # | Question | It is | Its home | Example |
|---|---|---|---|---|
| 1 | Is it a key, token or password? | A secret | A named secret, never a file. Delete the text | An API key pasted into a skill |
| 2 | Is it true for one run only, or does Swan already show it (a run, a sequence, a ticket)? | A run log | Nowhere. Archive it | "Ran Dec 4, 12 contacts added" |
| 3 | Is it a log, a backup, an old version or a dated patch note? | History | The archive, which no run reads | "v2 backup before Dec 1 edit" |
| 4 | Is it a number or an on/off switch: a schedule, a trigger filter, a daily limit, approval before send, the default Campaign? | A setting | The setting itself, not text | "30 emails per mailbox a day" |
| 5 | Is it how one teammate wants Swan to work, or their goal? | A preference | That person's USER-PREFS.md | "Send me drafts in Slack, not email" |
| 6 | Is it how one sender sounds: tone, words, sign-off? | Voice | That sender's writing instructions | "Plain words, no dashes, sign off with first name" |
| 7 | Is it about one company or person? | A record fact | That record's field or memory | "Acme's CFO is the buyer" |
| 8 | Is it about one dated event: dates, lists, copy, who attends? | An event | `/brain/workspace/org/events/{event-year}/`, one folder per event | Booth plan for a March trade show |
| 9 | Is it data a method updates on each run: a queue, a ledger, counts, a roster? | Saved data | A named file in the agent's memory folder, or a custom object for rows | The counts behind a weekly kill switch |
| 10 | Is it what an agent learned from its own results? | A learning | The agent's MEMORY.md: Hypotheses, Decisions (dated) or Lessons (with evidence) | "Openers that name the trigger got 2x replies" |
| 11 | Is it a fact about the company, product, buyers, customers, competitors or team? | A fact | An org knowledge page, one subject per file, linked from SWAN.md | Buyer personas, approved customer results |
| 12 | Does it say what the work must always or never produce: who to target, the sender, the channel, approval, a hard stop? | A rule | The most specific place that covers every run that must obey it. See "Where a rule lives" below | "A reply holds only the person who replied" |
| 13 | Does it say how to do a task: the steps, the checks inside a step, how to pick a person, the shape of the output? | A procedure | A skill named for the task when two or more automations or chats use it; the PLAYBOOK.md when one automation alone uses it | "Process an opt-out", "Write a cold sequence" |
| 14 | Is it a long text to read, not to follow: a transcript, a report, research? | A document | `/brain/workspace/org/docs/`, never a source of rules | A call transcript |
| 15 | None of these | Noise | Nowhere | |

Two rules sit on top of the map:

1. **Write each thing once.** In one org, one rule was copied into 38 files.
2. **A rule lives in the most specific place it can.** It sits where the work that obeys it happens, so only the runs that need it read it.

## Where a rule lives

Ask who must obey the rule. Do not ask how many files it appears in. A rule that appears in ten skills is not an org rule for that reason: it is often one check that ten skills run.

Go down this list and stop at the first place that covers every run that must obey the rule:

| Who must obey it | Its home | Example |
|---|---|---|
| One step of one skill | That step, on the skill's page for the step (SKILL.md, or the step's reference file in a large skill) | "In the opt-out check, an unsubscribe from any address at the domain counts for the whole domain" |
| Every use of one skill | That skill's SKILL.md | "Write an outreach email: never quote a customer result that is not in the proof list" |
| One event | That event's folder | "Invites for the spring trade show go only to the booth-meeting list" |
| One automation | Its PLAYBOOK.md | "At most 5 invites a day from this list" |
| Every automation of one agent | That agent's AGENT.md | "This agent never sends; it only drafts" |
| One person | That person's USER-PREFS.md | "I approve every draft from my inbox" |
| Every run in the org, or every contact with a person, always and with no exception | SWAN.md | "Never contact a person who opted out", "Never send an automatic reply", "Always write the brand name as Acme" |

SWAN.md holds only rules that are true for every run, every time. When a rule has an exception, or applies to only some work, it is not a SWAN.md rule. In one org with 263 rules, 18 qualified. When more than 25 rules qualify for SWAN.md, check each one again.

When several skills run the same check, the rule goes into the skill that does the check, and the other skills call that skill. "Who may be contacted" rules go into the skill that checks a contact before outreach, not into SWAN.md and not into each outreach skill.

**Never build a shared rules page.** A page such as `RULES.md` or "Outreach rules" that skills and playbooks link ("Apply the rules in RULES.md") makes every run read every rule. In one org, a cleanup moved 263 task rules out of their skills into one rules page and 7 topic pages, because each rule appeared in several skills. Almost every run then read the rules page, and the rule text that a run read went up from 52,000 to 113,000 characters on average. A simple reminder run read rules about the dates of one trade show and one rep's paused campaign.

## Budgets

| Home | Loaded | Budget (characters) |
|---|---|---|
| SWAN.md | Every chat, run and heartbeat | 6,000 |
| USER-PREFS.md | Every chat and run of that person | 3,000 |
| AGENT.md | Every run of that agent | 4,000 (goal 1,000, body 3,000) |
| PLAYBOOK.md | Every run of that automation | 4,000 |
| SKILL.md | When a run picks the skill | 8,000 |
| Skill reference file, knowledge page, event page | When a step or a link needs it | 15,000 each |
| Agent MEMORY.md | Every run of that agent | 8,000 |
| Writing instructions | Every message for that sender | 5,000 |

A run that loads SWAN.md, USER-PREFS.md, AGENT.md, MEMORY.md and PLAYBOOK.md reads up to 25,000 characters before its first step. Each copy of a rule in those files is read on every run.

## Hard cases

- **Split a sentence that mixes kinds.** "Never email companies under 50 employees; they go to self-serve" is a fact (the size line), a rule (never email them) and a routing step. Each part goes to its home. A reason stays on the same line as its rule.
- **A skill that holds no steps is not a skill.** "Opt-outs and holds" is a set of rules with no steps. Its few rules that every contact must obey go to SWAN.md. The others go into the skill that does that check, for example "Process an opt-out", at the step that applies them. "Our product" is a fact: it goes to a knowledge page. A rep's writing style is voice: it goes to that rep's writing instructions. A past event is an event folder.
- **Writing instructions hold voice, never procedure.** Angles, offers, sequence steps and approval rules in a sender's writing instructions move to a skill or a rule home. Only the voice stays.
- **Automatic sending is a rule, not a setting.** Turning approval off does not make sequences send by themselves; the automation must say to send automatically. Keep that line in the playbook or AGENT.md. Never drop it as "already set".
- **A setting written as text** is dropped only when the setting already holds the same value. When the values differ, it is a question, not a drop.
- **Saved data keeps its path** while a live playbook reads it. Move it only when the same change rewrites that playbook.
- **An org that already keeps its rules in one linked page** (for example `RULES.md`): move its always-true rules to SWAN.md and each other rule to the skill, automation or agent that obeys it. Then remove the page and every "apply the rules in" line that links it. Keep the rule numbers when people refer to them.
- **A personal file** (one person's examples, notes, drafts) goes to that person's folder under `/brain/workspace/users/`.
- **An exception lives next to the narrowest rule it changes.** An exception for one person in one skill never moves to SWAN.md.

## Reachability

A run sees its agent's skill list, the skills its playbook links, and the skills those skills link. A chat sees every org skill by its description. After the cleanup, every skill that a live playbook names must be in its agent's skill list or linked by full path.
