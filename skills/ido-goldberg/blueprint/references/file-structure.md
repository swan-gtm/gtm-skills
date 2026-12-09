# File structure

Every file lives in a Swan brain under `/brain/workspace/org/blueprint/`, the folder the whole team of that org shares. The same folder name is used in the agency's org and in each client's org; the orgId on each call says which one. In linked mode, files are pointers into the agency's or client's own brain. The skill reads and writes these files; it never edits its own.

## Agency org — `/brain/workspace/org/blueprint/`

- `BLUEPRINT.md`: index of the blueprint. Carries `schema: 1` and `brain: native | linked | import`.
- Philosophy, offers, standards (lifecycle mapping, house rules, guardrails) and audit questions, one file each.
- `plays/<play>/PLAY.md`: one file per play (spec below).
- `learnings/LEARNINGS.md`: anonymised lessons — date, lesson, file changed, clients it was rolled out to.
- `clients/CLIENTS.md`: the portfolio. One line per client: name, slug, orgId, status, next step and owner.
- `clients/<slug>.md`: notes only the agency should see about a client (margin, relationship, internal opinions). Nothing here is written into the client's org.

## Client org — `/brain/workspace/org/blueprint/`

- `CLIENT.md`: the agency's engagement with this client: the plays and standards likely to apply, `brain:` mode, access (connected, asked, not needed), approvers, visibility limits, status. No company facts: link to `/brain/SWAN.md` instead.
- `audit.md`: summary, red/amber/green table, baseline, recommended plays, open questions.
- `launch-scope.md`: chosen plays with owner, date, success metric, fee; check-ins at day 14, 30, 60.
- `tracker.md`: setup boxes per play, including the access each play still waits on; all ticked → Swan verified.
- `CHANGELOG.md`: who, what, why and the play, for every change.

The client's own people see this folder when they join their org. Write it so they can read it.

## Client org — the company brain, outside the blueprint folder

What the client sells, who buys, the proof, competitors and the current goal live where every Swan agent reads them: `/brain/SWAN.md` and the files in `/brain/workspace/org/` (`CURRENT-WORK.md`, `VALUE-PROP.md`, `ICPS/<profile>/ICP.md`, `COMPETITION.md`, `HOW-WE-SELL.md`, `VOICE.md`, `NEWS.md`), plus customer and competitor records. `seed-client-brain.md` says what goes in each file.

Client status moves: `started` → `audited` → `scoped` → `deploying` → `verified` → `retainer`. Access is tracked per play, not as a stage.

## PLAY.md spec

- `status:` draft or approved
- When to use it
- What it requires: access, data, senders. Say which part runs on public data alone.
- Setup steps (client context, skills, agents, automations, records or fields)
- Client-specific settings
- What "done" looks like
- Typical effort and fee
- The metric that proves it, measured against the audit baseline
