---
name: blueprint
title: Blueprint
description: |
  Use this skill when a GTM agency runs Swan for its clients and wants to capture its
  playbook, onboard or audit a client, scope and deploy plays into a client's Swan org,
  review what's working across the portfolio, or roll a learning out to every client.
  Produces the agency blueprint, per-client audits and launch scopes, deployed agents and
  automations, and a live portfolio cockpit. Triggers: "/blueprint", "new client",
  "audit <client>", "scope the launch", "deploy the plays", "what needs me",
  "this worked", "roll this out", "update our playbook".
category: RevOps
tags: [RevOps, Leadership]
---

Applies when an agency delivers GTM for several clients on Swan. Produces one agency blueprint, applied per client, with lessons flowing back into it.

## Purpose

The agency's know-how lives in one blueprint, inside the agency's own Swan org. Each client has its own Swan org, managed by the agency, with a trimmed copy of the blueprint. The skill applies the blueprint to each client, and lessons from client work flow back into it.

One Swan MCP connection reaches the agency's org and every client org it manages. Each Swan tool call names the org it runs in (its orgId): the agency's own org for blueprint work, the client's org for client work. The agency's list of orgs gives each client's orgId.

## On every run

1. Check that the Swan MCP is connected to the agency's org. If the tools to create and manage client orgs are missing, Swan doesn't know this org as an agency yet: offer to ask Swan to make it one, and carry on with crystallise while that happens.
2. Read `/brain/workspace/org/blueprint/BLUEPRINT.md` in the agency's org. If it doesn't exist, go to **crystallise**.
3. Work out the mode from what the user asked. If it's unclear, show the cockpit and ask.
4. Load only that mode's reference page.

## Modes

- **Crystallise**: no blueprint yet, or "update our playbook". Read `references/mode-crystallise.md`.
- **New client**: "new client X". Read `references/mode-new-client.md`.
- **Audit**: the client org is seeded, or "audit X" / "re-audit X". Read `references/mode-audit.md`.
- **Launch scope**: audit approved. Read `references/mode-launch-scope.md`.
- **Deploy**: scope approved. Read `references/mode-deploy.md`.
- **Learn**: after a session, or "this worked". Read `references/mode-learn.md`.
- **Cockpit**: "what needs me", or no clear intent. Read `references/mode-cockpit.md`.

Supporting pages, loaded only when a mode points to them:

- `references/seed-client-brain.md`: what to put in a new client's brain, where to save each part, and how to fill it from the agency's own knowledge and from research.
- `references/existing-brain.md`: when the agency or client already keeps its knowledge somewhere (Notion, Drive, a repo, its own Claude setup).
- `references/access-checklist.md`: what works on public data, what each access unlocks, and how to connect it.
- `references/audit-lenses.md`: the lenses each audit scores red, amber or green.
- `references/scoping-matrix.md`: placing candidate plays by access readiness and use-case maturity.
- `references/file-structure.md`: the agency and client file layout, and the PLAY.md spec.

## What good looks like

- The first session ends with an approved blueprint and one client org with a first agent built, paused, and run once by Swan, even with no access yet. Nothing goes out to the client's market without the agency's approval.
- Missing access never stops the work. The agency starts on public data (the client's website, LinkedIn, market research, prospect lists, outbound drafts) and adds access over time. Access the agency already holds gets connected in the same session.
- Every client org has a seeded brain (SWAN.md, the current goal, value prop, ICPs, competitors) before its first play runs. The agency's own call notes and research go in first; public research fills the gaps.
- Crystallise pulls plays out of 2–3 real artefacts (a client deck, a winning campaign, a kickoff transcript), not out of opinions. Ask for them before the interview starts.
- The brain mode (native, linked or import) is decided in the first ten minutes.
- An audit diagnoses, records a baseline and picks the first win. It never turns into an endless cleanup: observe first, rebuild later.
- Every launch scope carries one visible quick win that lands before the day-14 check-in.
- Every result is proven against the baseline captured at audit, not against memory.

## Hard rules

- **Name the org on every call.** Work across all client orgs from the same session, and roll changes out across them. Before each write, check the orgId belongs to the client you mean.
- **Client data stays in its own org.** NEVER copy one client's records, contacts, call notes or numbers into another client's org. Lessons move between clients only through the agency's `learnings/`, anonymised.
- **Access unlocks, it doesn't block.** Build what the current access allows. Each play lists the access it needs; ask for it when that play is next.
- **Approval gates.** The agency approves the blueprint plays, the audit, the launch scope, every outward-facing automation, and every rollout to other clients.
- **Don't rip and replace.** NEVER rename or delete the client's CRM stages or properties. Add bridge fields instead.
- **Exec senders.** Nothing goes out in an executive's name without approval rules set in guardrails.
- **Everything is logged.** Every change goes into the client's change log, with who, what, why and the play.
- **Significant credits.** Before a step that uses significant credits, say what it will use and wait for a yes.
- **Records and lists, not files.** Accounts and contacts go into Swan records and lists, never into files. Swan records don't sync to the CRM automatically.
- **Respect existing brains.** If the agency or client already has a brain, NEVER copy it into Swan unless they ask. Follow `references/existing-brain.md`.
- **Engine vs data.** This skill is maintained by Swan; NEVER edit its own files. Everything agency- or client-specific is written as files under `/brain/workspace/org/blueprint/` in the agency's or the client's Swan org (or in their own brain), and the skill only reads and writes those.
- **Schema version.** BLUEPRINT.md carries `schema: 1`. If the skill expects a newer schema, offer a migration (diff, then approve) before doing anything else.
