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

The agency's know-how lives in one blueprint, inside the agency's own Swan org. Each client gets a trimmed copy of it. The skill applies the blueprint to each client, and lessons from client work flow back into it.

## On every run

1. Check that the Swan MCP is connected and that the session is in the agency's org.
2. Read `/blueprint/BLUEPRINT.md`. If it doesn't exist, go to **crystallise**.
3. Work out the mode from what the user asked. If it's unclear, show the cockpit and ask.
4. Load only that mode's reference page.

## Modes

- **Crystallise**: no blueprint yet, or "update our playbook". Read `references/mode-crystallise.md`.
- **New client**: "new client X". Read `references/mode-new-client.md`.
- **Audit**: access complete, or "re-audit X". Read `references/mode-audit.md`.
- **Launch scope**: audit approved. Read `references/mode-launch-scope.md`.
- **Deploy**: scope approved. Read `references/mode-deploy.md`.
- **Learn**: after a session, or "this worked". Read `references/mode-learn.md`.
- **Cockpit**: "what needs me", or no clear intent. Read `references/mode-cockpit.md`.

Supporting pages, loaded only when a mode points to them:

- `references/existing-brain.md`: when the agency or client already keeps its knowledge somewhere (Notion, Drive, a repo, its own Claude setup).
- `references/access-checklist.md`: the access request for a new client, and the gate before audit or deploy.
- `references/audit-lenses.md`: the lenses each audit scores red, amber or green.
- `references/scoping-matrix.md`: placing candidate plays by access readiness and use-case maturity.
- `references/file-structure.md`: the agency and client file layout, and the PLAY.md spec.

## What good looks like

- The first session ends with an approved blueprint and one client in `waiting-on-access`. Nothing outward-facing is deployed in session one.
- Crystallise pulls plays out of 2–3 real artefacts (a client deck, a winning campaign, a kickoff transcript), not out of opinions. Ask for them before the interview starts.
- The brain mode (native, linked or import) is decided in the first ten minutes.
- An audit diagnoses, records a baseline and picks the first win. It never turns into an endless cleanup: observe first, rebuild later.
- Every launch scope carries one visible quick win that lands before the day-14 check-in.
- Every result is proven against the baseline captured at audit, not against memory.

## Hard rules

- **One client per session.** NEVER read or write two clients' data in the same context. Anything shared across clients goes through `/blueprint/learnings/`, anonymised. Context leaking between clients is the dealbreaker.
- **Access gate.** No audit or deploy until the access checklist is complete for that client.
- **Approval gates.** The agency approves the blueprint plays, the audit, the launch scope, every outward-facing automation, and every rollout to other clients.
- **Don't rip and replace.** NEVER rename or delete the client's CRM stages or properties. Add bridge fields instead.
- **Exec senders.** Nothing goes out in an executive's name without approval rules set in guardrails.
- **Everything is logged.** Every change goes into the client's change log, with who, what, why and the play.
- **Light before heavy.** Order workflow steps cheapest first, and estimate credits before deploying.
- **Respect existing brains.** If the agency or client already has a brain, NEVER copy it into Swan unless they ask. Follow `references/existing-brain.md`.
- **Engine vs data.** This skill is maintained by Swan; NEVER edit its own files. Everything agency- or client-specific is written as files in their Swan org (or their own brain), and the skill only reads and writes those.
- **Schema version.** BLUEPRINT.md carries `schema: 1`. If the skill expects a newer schema, offer a migration (diff, then approve) before doing anything else.
