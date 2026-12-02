# The tune-up proposal

One short page. The reader is a busy builder or leader who did not see the audit. Write it in Simplified Technical English: one idea per sentence, 20 words or fewer, active voice, simple words, the same word for the same thing. The reader must get each change from its headline and three short lines.

Length: under 600 words of prose. At most five changes: the win moves first (at least two), then the stop-waste moves. The Numbers table, the Goals table and the "Waiting for your yes" list do not use change slots and do not count toward the 600 words. No section the reader does not need.

```
# Swan tune-up, {organization}, {date}

{Two sentences. Where the results come from today. What this page changes, with the credits and the result.}

## Numbers
| | Now | After |
|---|---|---|
| Agents | | |
| Credits a month | | |
| Positive replies received in the last 30 days (90-day monthly average in brackets) | | |

## Goals
| Agent | Goal now | Suggested goal | What is counted |
|---|---|---|---|
| {agent} | {goal as written, or "no number"} | {outcome, number a month, from when} | {positive replies, conversations or meetings} |

## Waiting for your yes
- {request or repeated blocker}, from {agent}, since {date}. {expected result}. A {yes} / B {no}.

## Win more

### 1. {The move, as a headline of 8 words or fewer}
**What I saw.** {One or two sentences. Facts with numbers.}
**Why it matters.** {One sentence. The cost or the risk.}
**What I suggest.** {One or two sentences. The action and its expected effect.}
Your call: A {option} / B {option} / leave as is.

### 2. ...

## Stop waste

### 3. ...

## Already applied
{One line each: what changed, and how to undo it. Name the rollback folder once.}

Next tune-up: {date 30 days out}.
```

Rules for the page:
- Every "What I suggest" names credits a month or the result it moves. Mark estimates with "about".
- "What I saw" holds only facts the audit read. "Why it matters" holds the consequence. "What I suggest" holds the action.
- No file paths. Name agents and automations by their names. Name the rollback folder by its last segment only.
- "Now" may carry a short history in brackets when the current month is empty: "0 (24 in June to August)". Write "0 visible in Swan" when the sending runs in another tool, and "not estimated" in the After cell when the org has no reply rate.
- When a move needs a person to act outside Swan (reconnect an inbox, fix a token), add one line under it: "Needs: {person} to {action}."
- The Goals table lists every agent whose goal has no number or whose KPIs count a proxy (accepted connections, drafts, runs, closed tickets). The team edits the numbers in its yes. Leave the table out only when every goal and KPI already passes check A1.
- "Waiting for your yes" holds at most three lines: growth requests the agents asked for (W8) and blockers they repeat (A7). Leave it out when there are none.
- An optional "Also seen" list of at most three one-line items may follow the changes.
- No "What stays" section. Put the surviving agents and their goals in SUMMARY.md in the rollback folder, where the next tune-up reads them.
- Cut adjectives, history and method. If a sentence explains how the audit worked, delete it.

## Apply order after the yes
1. Goals and KPIs as the team edited them, into each AGENT.md, and the answers to the waiting requests.
2. Pauses and cadence changes.
3. New signal watches and lists.
4. Automation moves and merges, with memory consolidation.
5. Sending changes.
6. Deletions, last, after a read-back of everything above.
Write SUMMARY.md with the "Numbers" table, the surviving agents with their goals, and the date, so the next tune-up compares against it.
