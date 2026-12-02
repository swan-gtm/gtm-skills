# File structure

All files below live in the agency's Swan org (or are pointers into their own brain, in linked mode). The skill reads and writes these; it never edits its own files.

## Agency blueprint — `/blueprint/`

- `BLUEPRINT.md`: index of the blueprint. Carries `schema: 1` and `brain: native | linked | import`.
- Philosophy, offers, standards (lifecycle mapping, credit discipline, house rules, guardrails) and audit questions, one file each.
- `plays/<play>/PLAY.md`: one file per play (spec below).
- `learnings/LEARNINGS.md`: anonymised lessons — date, lesson, file changed.

## Per client — `/clients/<slug>/`

- `CLIENT.md`: trimmed copy of the blueprint (only the plays and standards likely to apply), `brain:` mode, visibility limits, status.
- `audit.md`: summary, red/amber/green table, baseline, recommended plays, open questions.
- `launch-scope.md`: chosen plays with owner, date, success metric, credit estimate, fee; check-ins at day 14, 30, 60.
- `tracker.md`: setup boxes per play; all ticked → Swan verified.
- Change log: who, what, why and the play, for every change.

Client status moves: `waiting-on-access` → audited → `scoped` → deploying → verified → retainer.

## PLAY.md spec

- `status:` draft or approved
- When to use it
- What it requires (access, data, senders)
- Setup steps (client context, skills, agents, automations, records or fields)
- Client-specific settings
- What "done" looks like
- Typical effort and fee
- The metric that proves it, measured against the audit baseline
