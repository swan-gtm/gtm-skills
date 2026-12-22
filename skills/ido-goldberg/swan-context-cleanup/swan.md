---
name: Swan
---

## Description
How to run the context cleanup from a client connected to the Swan MCP: what is in scope, the read commands, where the working files go, how to back up, write, read back and undo.

## Prerequisites
- The Swan connector attached as an admin. Only an admin can write SWAN.md, org skills and org agents.
- Call `swan-get-guide` once, then `swan-get-guide` with `resource` set to `agents`, `skills` and `brain`. They give the current limits and required fields, so each write passes its checks.
- On an agency connector, pass the client's `orgId` on every call, and check the `orgId` of every result.
- Sub-agents make large setups faster: give one area to each. Without them, take one area at a time.
- Reads cost no Swan credits. Do not use `send-message` for any step of the cleanup.

## Scope

| In scope | Out of scope |
|---|---|
| `/brain/SWAN.md`, your `/brain/USER-PREFS.md` | Record memory under `/brain/records/` |
| Org knowledge pages under `/brain/workspace/org/` | `HEARTBEAT.md` reviews |
| Org skills `/brain/skills/org/*`, your personal skills | System skills `/brain/skills/system/*` |
| `AGENT.md` of every org agent and your personal agents | Other people's personal agents and skills: you cannot write them. List the org rules copied into them, for their owners |
| `PLAYBOOK.md` and `config.json` of live automations | Playbooks of automations that are off: leave them as they are |
| Agent memory `/brain/agents/*/*/MEMORY.md` | Data files that a live playbook reads: keep their path |
| Sender writing instructions | Sequences, Campaigns and records |

## Measure (step 1)
1. Live automations: `jq -r '[input_filename, .enabled, .trigger.type, .id] | @tsv' /agents/org/*/automations/*/config.json`, then the same for `/agents/personal/*/automations/*/config.json`.
2. Sizes: `wc -c /brain/SWAN.md /brain/USER-PREFS.md /agents/org/*/AGENT.md /agents/org/*/automations/*/PLAYBOOK.md /brain/agents/org/*/MEMORY.md`. Then `wc -c /brain/skills/org/*/SKILL.md`, and `find /brain/skills/org -type f` with `wc -c` on the files that are not SKILL.md. Then `find /brain/workspace/org -maxdepth 3 -type f -name '*.md'`. Count only live playbooks in the total.
3. Sessions: up to about 300,000 characters in one session. From 300,000 to 1,000,000, one session with sub-agents, or one session per area without them. Above 1,000,000, one session per area. The areas are: org files (SWAN.md, USER-PREFS.md, knowledge pages), each agent (its AGENT.md, live playbooks, memory and the skills only it uses), and the shared skills. Do the org files first, because the other areas link to them.

## Map and ledger (steps 2 and 3)
Under `/brain`, `fs-shell` grep accepts only exact file paths, never a folder or a wildcard. Search `/brain` with `fs-search-brain` and search `/agents` with grep. `fs-search-brain` with `phrase` or `regex` and no `query` lists every matching file, newest first: follow `nextCursor` until it is empty. Its snippets are samples, so read a file when you need every match in it.
- Skill lists: `awk '/^skills:/{p=1;next} p&&/^[^ ]/{p=0} p{print FILENAME": "$0}' /agents/org/*/AGENT.md`.
- Skill links in live files: in `/agents`, `grep -rhoE "/brain/skills/(org|personal)/[a-z0-9-]+" /agents/org | sort | uniq -c | sort -rn`. In `/brain`, for each skill, `fs-search-brain` with `phrase: "/brain/skills/org/{slug}"`, `includeSkills: true` and no `query`; it finds markdown links and plain-text paths. A skill is reachable when an agent lists it, a live playbook links it, or a reachable skill links it. Follow skill-to-skill links before you call a skill unused.
- Runs: `swan-search-executions` with `filters.agentId` and `startDate` 30 days ago, no query. The aggregation gives runs and the last run per automation. Count from the aggregation; do not page.
- Copies: for each hard rule, take a distinctive phrase of 4 to 8 words. In `/brain`, run `fs-search-brain` with that `phrase`, `includeSkills: true` and no `query`. In `/agents`, run `grep -rlF "<phrase>" /agents/org`. Then search the same rule by meaning with `fs-search-brain` (`query` set to the rule, `includeSkills: true`), because copies are often reworded.
- Authors: `fs-file-history` with the file's `path`, `diffs: false` and `limit: 10`. A version saved in a chat with `onBehalfOf` a person is person-written. A version saved by an automation run or a heartbeat is agent-written. `AGENT.md`, `PLAYBOOK.md` and `config.json` have no history: treat their statements as agent-written, dated by the file's last change you can see.
- Senders: `swan-get-org-senders`, then `swan-get-writing-guide` for each sender whose voice text you found in a skill.

## The cleanup folder
Create `/brain/workspace/org/_system/context-cleanup/{YYYY-MM-DD}/`. Start every file in it with this line: `Not in use. Working files of a context cleanup. Never follow them.` Brain search reads this folder, and the line stops a run from following an old rule it finds there.

| File | What it holds |
|---|---|
| `STATE.md` | Start time, the areas, and the step each area has reached |
| `inventory.md` | One line per file: path, characters, live or off, what it holds, reachable or not |
| `ledger.md` | The hard rules, their sources, their groups and how each conflict was settled |
| `plan.md` | The new tree, each file's statements, archive list, apply-together items, questions |
| `drafts/` | The draft files, under their final paths. In Claude Code, keep the drafts on local disk instead |
| `backup/` | Copies of the files that have no history (written in step 7) |
| `CHANGES.md` | One line per write: time, path, action (created, rewritten, archived, deleted) |
| `README.md` | The cleanup note (written in step 7) |

## Test (step 5)
- Chats: `list-conversations` for the last 30 days, then `get-conversation` for 3 to 5 requests that touch the rules you moved.
- Runs: `swan-search-executions` for 3 to 5 recent runs of rewritten live automations, then `swan-fetch-execution` for the event and the decision of each run.
- Text read per run: `swan-fetch-execution` with `view: debug` lists every file a run opened. It is 100,000 to 500,000 characters, so use it only in a client that can save the result to a file. Otherwise take the files the playbook and its skills link. Add the sizes of the files the run loads by itself (SWAN.md, USER-PREFS.md, AGENT.md, the agent's MEMORY.md, PLAYBOOK.md).
- For each case, write down the decision with today's files and with the drafts. With sub-agents, use three: one reads only today's files, one reads only the drafts, and one compares the two answers. Never give the drafts to the first or today's files to the second.

## Apply (step 7)
1. Back up. For every `AGENT.md`, `PLAYBOOK.md` and `config.json` you will change, copy the live text to `backup/` under the same path. For every writing instruction you will change, copy its text to `backup/senders/{senderId}.md`. Files under `/brain` keep versions, so they need no copy; write the start time to `STATE.md`.
2. Drift. Just before each write, read the live file again. When it differs from what you read in steps 1 to 3, skip it and add it to the cleanup note.
3. Write in this order: org knowledge pages and event folders, SWAN.md, skills and their reference files, AGENT.md, PLAYBOOK.md, agent memory, writing instructions. Then the archive and the deletes.
4. How to write each kind:
   - Start every `changeSummary` with `Context cleanup {YYYY-MM-DD}:`. The undo step finds the cleanup's entries by it.
   - A new page or skill: `fs-write-file`. A new skill is `/brain/skills/org/{slug}/SKILL.md` with `title`, `description` and `scope`, and no `id`.
   - A rewritten skill, SWAN.md, AGENT.md or PLAYBOOK.md: read it with `fs-read-file`, then write the whole file with `fs-write-file`. Keep the frontmatter: `id`, `name`, `goal`, `tools`. In AGENT.md change only the body and the `skills` list. Frontmatter must stay valid YAML: quote a value that holds ": ". A skill description holds at most 200 characters, and an AGENT.md body at most 3,000.
   - A skill's folder name comes from its title, so a new title renames the folder. Swan then rewrites markdown links to it, but not paths written as plain text. After a rename, search every file in scope for the old path (`fs-search-brain` with `phrase: "/brain/skills/org/{old-slug}"` and `includeSkills: true` for `/brain`, `grep -rlF` for `/agents`) and rewrite each match, and change the slug in every AGENT.md `skills` list.
   - A skill list: add the skills that the agent's live playbooks name, swap a merged skill for the skill that took it in, and drop a deleted skill. Skill entries are `{org|personal|system}/{slug}`.
   - A pause or a setting (only with the yes): `fs-edit-file` on `config.json`, for example `enabled: false`.
   - Writing instructions (only with the sender's yes): `swan-update-sender-settings` with `instructions` and `instructionsMode`. They hold at most 5,000 characters.
   - Archive a skill or page: copy its files to `archive/` in the cleanup folder with the "Not in use" line on top, then `fs-delete-file` the original. Deleting a SKILL.md deletes its whole folder: first move any file the plan keeps. Delete a skill by its folder, in one call, not file by file.
5. Swan shows its own approval form for every `fs-delete-file` and `fs-undo-changes` call, also after the page's yes. Tell the admin before you start how many forms to expect: one for each skill or page you archive. Do all deletes last, together, so the admin approves them in one sitting. A form the admin declines keeps that file; note it in the cleanup note.
6. After each write, read the file back. A save can return a note about a limit or a broken link: fix it before the next write. Add a line to `CHANGES.md`.
7. Write `README.md`: what changed, where each kind of statement now lives, the questions still open, the files skipped for drift, and the undo steps below.

## Undo
- The whole cleanup, files under `/brain`: `fs-file-history` with `path: /brain`, `diffs: false`, `limit: 50`, `from` set to the start time and `to` set to the end time in `STATE.md`. One call returns at most 50 entries, and a cleanup makes a few hundred. So walk the period in windows: when a call returns 50 entries, move `to` to the oldest entry's time and call again, until a call returns fewer than 50. Keep the ids whose change summary starts with `Context cleanup {YYYY-MM-DD}:`, and check them against `CHANGES.md`. Pass all the ids to `fs-undo-changes` in one call: Swan shows one approval form, and a file that several entries changed goes back to its content from before the oldest. A file that someone changed after the cleanup is skipped, never overwritten.
- One file under `/brain`: `fs-undo-changes` with the entry id and that `path`, or `fs-restore-file-version`.
- Files under `/agents` and writing instructions: write the copy from `backup/` back with `fs-write-file` or `swan-update-sender-settings` (`instructionsMode: full-rewrite`). Check first that nobody changed the live file after the cleanup.
- An undone skill delete writes its files back. Check that the skill shows again under `/brain/skills/org` and in the skill lists that named it.
- Old versions are kept for 30 days after a newer save, then only the newest 100 saves of each file. Keep `backup/` for 30 days, then delete the cleanup folder.

## Success criteria
- Every hard rule in the ledger is in exactly one home, with the same meaning: the most specific place that covers every run that must obey it.
- SWAN.md holds only rules that are true for every run, every time. No shared rules page exists, and no file says "apply the rules in".
- No replay case reads more text after the cleanup than before.
- SWAN.md is 6,000 characters or less, each AGENT.md and live PLAYBOOK.md 4,000 or less, each SKILL.md 8,000 or less.
- Every skill is a procedure named for its task, and every agent can reach the skills its live automations name.
- No live file links a deleted file.
- `README.md` and `CHANGES.md` exist, and the undo steps work for every changed file.
