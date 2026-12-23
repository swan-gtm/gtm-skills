# The cleanup page

One page that the admin can say yes to. Write it in Simplified Technical English: short sentences, one idea each, active voice, the same word for the same thing. At most 700 words outside the tables. Use skill and file names the team knows. Never describe the page itself.

## Order

1. **Title and one line.** "{Org}'s Swan setup: what changes". Then one sentence: the same rule is written in many files, older versions stay after a rule changes, and Swan reads all of them and must guess which one is current.
2. **What goes where.** The map from references/what-goes-where.md as a table of the kinds this org has: what it is, the test question, its home, one example from this org. Then the two rules: write each thing once; a rule for one task stays with that task.
3. **Today.** Three numbers: rule statements and the files they sit in; statements that repeat a rule written elsewhere; rules where an older file says the opposite. Then the worst conflicts, up to 7 rows.
4. **What changes.** One bar or line: skills before and after, split into removed, combined, moved, kept. Then one section for each outcome, by skill name.
5. **What a run reads.** For two or three live automations: characters loaded before and after. Then SWAN.md before and after.
6. **Apply together.** Each pause or setting that a text change needs, with what happens on a no.
7. **Questions.** At most 7. Each with its options and what stays if nobody answers.
8. **How it is applied.** Three steps, word for word below.
9. **The decision**, on the last line.

## Sections, with sample wording

**Today**

| | |
|---|---|
| 9,541 | rule statements in 628 files |
| 2,039 | of them repeat a rule that is written somewhere else |
| 18 | rules where older files still say the opposite, in 36 files |

| The rule your team set | Older wording Swan still reads | Files |
|---|---|---|
| A reply holds only the person who replied (Dec 9) | *"Any reply from anyone at the account stops all sequences on that account for 30 days."* | 6 |
| An unknown country alone never blocks email (Dec 7) | *"Unknown country: LinkedIn only, no email steps."* | 10 |

Show the old wording in grey italic, never struck through: a strike-through says it is already gone.

**Remove** (22 skills). One line each: the skill and why. "Spring trade show 2025 follow-up: the event ended; no automation uses it. Its facts move to the event folder."

**Combine** (62 skills into 10). One block per new skill: its task name, then "Replaces:" and the old skill names, then the method files it has.

**Move** (29 skills). Group by destination: Rules, Knowledge pages, Event folders, Writing instructions, Saved data, Personal folders. One line each: the skill, then where each part goes.

**Keep** (25 skills). Names only, with "shortened" where the text gets shorter.

## How it is applied (use this text)

1. The whole change is applied at once.
2. A full backup of every file stays as it is today.
3. If something looks wrong, the change is undone. If you need one piece of old content, it is found in the backup and brought back.

Then one line with the number of approval forms: "Swan asks you to approve each removed skill once more: {N} short forms at the end."

## The decision line

One sentence that names the change and its size: "Apply the cleanup: 138 skills become 35, SWAN.md goes from 11,000 to 6,000 characters, and 44 live playbooks get shorter. Nothing is sent, and no agent or automation is deleted." Then the questions that block a part, if any.

## What the page never does

- List every statement or file. The admin decides on skills by name and on rules by subject.
- Promise better results. Say what each run reads and which conflicts go away. The effect shows in the runs over the next weeks.
- Use model or pipeline words: ledger, statement id, extract, batch.
- Mention credits or plan limits.
