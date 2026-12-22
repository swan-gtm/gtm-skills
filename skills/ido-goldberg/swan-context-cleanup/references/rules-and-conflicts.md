# Rules and conflicts

The rules are the part of a setup that stops harm: who must not be contacted, what needs approval, how much may go out. Losing one, or changing its meaning, is the worst result a cleanup can have. Treat rules as a ledger, not as text to shorten.

## What counts as a hard rule

A statement is a hard rule when breaking it would reach the wrong person, send the wrong thing, spend more than allowed, or skip a person's review. Look for:

- approvals: who approves, what waits for approval;
- holds and stops: replies, opt-outs, do-not-contact lists, competitors, customers, open deals;
- caps: per day, per account, per week, per credit budget;
- sender and channel: who sends, which inbox, email or LinkedIn, which countries;
- automatic sending: what may go out without a person;
- exceptions to any of these.

Rule words help to find them: never, always, must, do not, only if, only when, requires approval, blocked, hold, stop, cap, at most. Read each match; a rule word alone does not make a hard rule.

## The ledger

One line per hard rule, in `ledger.md`:

| Field | Example |
|---|---|
| id | R041 |
| words | "Any reply from anyone at the account stops all sequences on that account for 30 days." |
| file and line | /brain/skills/org/handle-reply/SKILL.md, line 22 |
| who must obey it | every run (always), agent {name}, automation {name}, person {name}, skill {name}, skill step {skill: step}, event {name} |
| home | the most specific place that covers everyone who must obey it (references/what-goes-where.md, "Where a rule lives") |
| saved by | person (name) or agent |
| date | 2026-11-28 |
| subject | reply holds |
| state | kept in {home} / merged into R017 / dropped: {reason} / question Q3 |

Each line ends in exactly one state. The check after the drafts fails while any line has none.

## Copies and conflicts

Group the ledger by subject. In each group:

- **Copies** say the same thing. Keep one, in the most specific home that covers every run that must obey it. Keep the clearest wording; do not merge two wordings into a new one. A rule copied into several skills is usually one check that those skills share: put it in the skill that does the check, and let the others call that skill. Do not move it to SWAN.md because it has copies, and do not move it to a shared rules page.
- **Conflicts** say different things about the same case. Settle them in this order:
  1. The newest rule that a person wrote wins.
  2. When no person wrote either, the newest agent-written rule wins.
  3. When two people disagree, it is a question for the admin.
  4. A rule never wins because it is stricter. "Stricter is safer" is how old blocks survive: the team loosened the rule, and older files still block.

A rule is person-written when a person saved it in the app or asked for it in a chat. A rule an automation, a heartbeat or a review wrote is agent-written, even when it quotes a person.

## While a question is open

The current live behavior stays. When you cannot tell which behavior is live, keep the rule that the newest person-written version states. Never remove a live rule because its question has no answer yet. A rule that exists only in a question is a lost rule.

Merge related questions. A page with 25 questions gets no answers; one org answered 1 ticket in 4. Aim for at most 7, each with the options and what happens if nobody answers.

## Fewer rules

Moving rules to the right place saves less than cutting rules. In one org, putting each rule on the page of the step that uses it cut the text a run read by 8% on average: 35% for chats and 46% for simple jobs, but nothing for outreach runs, which need those rules. The org had 263 rules (108,000 characters). The number of rules was the real cost.

So review every rule for whether it is still needed:

- **Merge** rules that overlap into one rule with the same effect.
- **Retire** rules that ended: the dates of a past event, a hold on one person that has expired, a rule for a campaign that stopped. Retire a rule only when its end is in the files (a date, a closed campaign, a paused automation).
- **Ask** about the rest. When a rule may be stale but nothing shows that it ended, put it on the page as a question to the person who wrote it. Never retire a protective rule (an approval, an opt-out, a do-not-contact hold, a cap) without a person's yes.

Check every merge and every retirement a second time, against the original words. In one review, 23 of 63 proposed cuts to protective rules were unsafe as first written.

## Traps that change meaning

These came from real dry runs. Check every rewritten rule against its ledger line for each one:

| Trap | Before | Wrong after |
|---|---|---|
| A note becomes a ban | "No weekend sends are requested." | "Send nothing on weekends." |
| An exception spreads | One person is an exception in the website-visitor skill | The exception in SWAN.md, for every agent |
| A window appears | "Stop when the CRM shows a meeting, call or email thread" | "... in the last 12 months" |
| A warning becomes a block | "A link in the first email is a warning" | "Never a link in the first email" |
| A person drops out | "The head of sales approves every draft, from any inbox" | Removed from her preferences while the question waits |
| A hold becomes data | 18 do-not-contact holds filed as saved data | Not written anywhere, because data was out of scope |
| A task rule becomes an org rule | A rule for one check, copied into 10 skills | The rule in SWAN.md or a shared rules page, read by every run |

## Showing the mess

The page shows three numbers from the ledger: rule statements and the files they sit in, statements that repeat a rule written elsewhere, and rules where an older file says the opposite. Then a table of the worst conflicts: the rule the team set with its date, and the older wording Swan still reads, in grey, with the number of files. Quote the old wording from the file; never invent it.
