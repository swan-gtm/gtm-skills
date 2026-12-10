# Existing brain

Ask at the start of crystallise (agency brain) and new-client (client brain): "Do you already keep this knowledge somewhere?" Then pick one mode per brain and record it in BLUEPRINT.md or CLIENT.md under `brain:`.

## Modes

- **Native**: no brain yet, or they want Swan to hold it. The full blueprint and client files live in Swan.
- **Linked** (default when a brain exists): they keep their brain and won't migrate. Their brain stays the source of truth; Swan files are thin pointers.
- **Import**: they want to move off the old brain. One-time import into Swan files, then they archive the old brain.

## Linked mode, in practice

- Connect the brain to the right workspace: the agency brain to the agency org, each client's brain (or client-safe mirror) only to that client's org. NEVER connect one client's brain to another client's org.
- Write pointer files instead of copies, e.g. `ICPS/<profile>/ICP.md` → `source: notion://<page> · last read: <date> · summary: <3 lines>`. Agents read the live source at run time.
- Swan still owns what must live with execution: agents, automations, guardrails, tracker, change log, run results, baseline metrics.
- Learn mode proposes edits *back into their brain* (as a suggested change for them to accept), never into a Swan copy.
- On each run, check the brain is still reachable; a broken connection goes to the cockpit's "Needs you now".
- If the brain and Swan disagree (e.g. two ICP versions), the brain wins; flag the conflict, don't merge silently.
