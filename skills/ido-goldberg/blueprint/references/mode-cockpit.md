# Mode: cockpit — the agency's portfolio view

Goal: one Claude artifact the agency comes back to. It's a live overview of every client, what needs them, and what's working.

Data: start from `clients/CLIENTS.md` in the agency's org, then read each client org by its orgId (status, tracker, change log, run failures, agents waiting on approval, metrics against baseline). The artifact shows summaries per client, NEVER raw records.

## Artifact sections

1. **Needs you now.** Approvals waiting, failed runs, access a next play waits on (with the direct link to connect it), broken brain connections, and clients past a check-in date. Each comes with a one-click prompt such as "/blueprint audit <client>".
2. **Portfolio table.** Client, stage (started → audited → scoped → deploying → verified → retainer), plays live, health (red, amber or green), result vs baseline, next step and owner.
3. **What's working.** Top plays across clients, ranked by result.
4. **What isn't.** Failing plays and recurring errors, with a suggestion: "run /blueprint learn".
5. **Blueprint changes.** Recent learnings and where they've been rolled out.

Refresh it by re-running "/blueprint cockpit". Also offer it at the end of any other mode.
