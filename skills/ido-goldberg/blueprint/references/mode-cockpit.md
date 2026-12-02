# Mode: cockpit — the agency's portfolio view

Goal: one Claude artifact the agency comes back to. It's a live overview of every client, what needs them, and what's working.

Data: read each client org's summary in turn (status, tracker, change log, run failures, agents waiting on approval, credit pacing, metrics against baseline). Only aggregated summaries leave the client context; NEVER raw records.

## Artifact sections

1. **Needs you now.** Approvals waiting, failed runs, blocked access, broken brain connections, credit pacing alerts, and clients past a check-in date. Each comes with a one-click prompt such as "/blueprint audit <client>".
2. **Portfolio table.** Client, stage (waiting on access → audited → scoped → deploying → verified → retainer), plays live, health (red, amber or green), credits used vs plan, result vs baseline, next step and owner.
3. **What's working.** Top plays across clients, ranked by result.
4. **What isn't.** Failing plays and recurring errors, with a suggestion: "run /blueprint learn".
5. **Blueprint changes.** Recent learnings and where they've been rolled out.

Refresh it by re-running "/blueprint cockpit". Also offer it at the end of any other mode.
