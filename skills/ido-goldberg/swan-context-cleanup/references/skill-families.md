# Skill families: remove, combine, move, keep

After the map, every skill gets one of four outcomes. The page shows them by skill name.

| Outcome | When | What happens |
|---|---|---|
| Remove | Nothing reaches it: no agent lists it, no live playbook or reachable skill links it, and no person asked for it in the last 30 days | Archived in the cleanup folder. Its rules still go through the ledger first |
| Combine | It shares most of its steps with other skills | One skill named for the task, with one method file for each difference |
| Move | It holds no steps: rules, facts, voice, one event, saved data or history | Each part goes to its home; the skill is archived |
| Keep | It is a procedure for one task and no other skill does the same steps | Rewritten within budget. Its always-true org rules go to SWAN.md; its own rules stay, each on the step that applies it |

## Combine by steps, not by topic

Merge two skills when they share most of their steps. Do not merge skills that share only a topic.

- **Merge:** a conference scan and an awards scan that both search, filter by date, score and list the same way. One skill "Find speaking and award opportunities", with `references/conferences.md` and `references/awards.md`.
- **Merge:** two reps' network builders with the same steps and different lists. One skill, one method file per rep.
- **Do not merge:** "LinkedIn outreach" as one skill for ten different jobs. The description gets vague, and a run can no longer pick from the skill list. It must open the group skill and then a method file on every task.
- **Do not merge:** skills of different owners when their senders, approvals or caps differ. In one skill, a run can apply one play's rule to the other. When a playbook says "no permission from the other play carries over", keep them apart.
- **Do not merge:** a check that many skills call (do-not-contact, duplicate guard, CRM update). It stays its own skill, and the others link it.

Before a merge, read the steps of every skill in the family, not only the descriptions. Write down which steps are shared and which differ. When fewer than half of the steps are shared, keep the skills apart.

## Name and shape of a kept or combined skill

- The name is a verb and an object: "Write an outreach email", "Process an opt-out", "Run an event campaign".
- The description says when to use it, in the words people use when they ask for it.
- SKILL.md holds the steps, at most 8,000 characters. It names each reference file and says which step opens it.
- Reference files hold templates, examples (at most three for each method), long tables, and one method each for the differences.
- A skill holds the rules that its own steps apply, and each rule sits on the step that applies it. "In the contact check, a reply in the last 90 days holds only the person who replied" stays in the contact-check skill, at that step. In a large skill with one reference file per step, the rule goes on that step's file, so a run that does not do the step does not read it.
- A skill never holds a rule that is true for every run, every time ("never contact a person who opted out"). That rule goes to SWAN.md once, and the skill does not repeat it.
- A skill never says "apply the rules in RULES.md" or links a shared rules page.

## Events

Each past or live event gets one folder in `/brain/workspace/org/events/{event-year}/` with its facts: dates, lists, copy, who attended. It stays as knowledge after the event ends, so the next year's campaign can use it. One skill, "Run an event campaign", holds the steps for any event and links the folders.

## Keep reach

After the plan, work out each agent's skill list:

1. Drop a removed or moved skill.
2. Swap a combined skill for the skill that took it in.
3. Add every skill the agent's AGENT.md or live playbooks link or name.

Then check every live playbook: each skill it names must exist and be reachable. A skill that people know by name ("awards radar") may disappear in a merge; put the old name in the description of the new skill, so a request for it still finds it.

## Archive a whole family

When nobody used any skill of a family, remove the family; do not merge it. A merge must not keep a large unused skill alive. In one dry run, a merge kept 78,000 characters of rosters for a play that had stopped.
