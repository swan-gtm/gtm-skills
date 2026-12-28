# Install Swan Agency

**Version 1.4.4 · 2026-12-28**

Paste this into Claude after the release is on the public main branch.

> Install Swan Agency as a private interactive artifact. Read https://raw.githubusercontent.com/swan-gtm/gtm-skills/main/skills/ido-goldberg/swan-agency/references/install.md and follow its Install section. Use my Swan connector and ask separately before enabling ticket actions or organization creation. Keep all client data out of the source.

For a local review, attach this guide and [swan-agency.html](swan-agency.html) together and paste this instead.

> Install the attached Swan Agency HTML as a private interactive artifact. Follow the attached install.md using the attached files only. Connect my Swan account with the listed reads and ask separately before enabling ticket actions or organization creation. If live access is unavailable, tell me why and offer the demo.

## Install

1. **Check the host.** Use Claude web or desktop with artifact creation and [connected apps in artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) enabled. For [Claude Code](https://code.claude.com/docs/en/artifacts#pull-live-data-with-mcp-connectors), use a connector on the viewer’s Claude account. A local-only server cannot supply the published artifact. Never ask for a token.
2. **Get the source.** Use the attached pair or the installed skill’s sibling HTML when available. For a public install, download [the raw HTML](https://raw.githubusercontent.com/swan-gtm/gtm-skills/main/skills/ido-goldberg/swan-agency/references/swan-agency.html) as a file using code execution. Never reconstruct it from a chat preview. Check it starts with a doctype, ends in `</html>` and the settings version matches this guide. If unavailable or truncated, request the complete file. Do not build a substitute.
3. **Identify the connector.** Use the exact Swan connector name shown by Claude. If several match, ask which to use. If missing, ask the user to connect Swan in [Connectors](https://claude.ai/customize/connectors). Check for `call-agency-read-tool`. Call it with `{"tool":"agency-get-overview","arguments":{}}`. Always include `arguments`. For a client read, put `orgId` inside that object. If the overview operation is unavailable, the same shared tool can run `agency-list-orgs`. Town Hall uses `agency-get-client-overview` with `decisions.agency` and `decisions.agencyTickets`. If neither agency route exists or the user declines permission, explain the limitation and offer a demo. Never substitute a single workspace or try to work around a denied permission.
4. **Prepare one file.** Copy the HTML byte for byte as `index.html`. Only change `orgCreation`, `ticketActions` and `connector` in the JSON inside `<script id="settings">`. The connector defaults to `Swan`. For a different name, serialize the name as a JSON string and escape every literal less-than character as `\u003c` before inserting it. Preserve the version, embedded licenses, fonts and saved catalog. No build, network assets or customer exports are needed.
5. **Create the private artifact** titled **Swan Agency** with this file and the MCP capability below. Use the exact connector name for `server` too. Omit unavailable tools and report affected sections. Ask whether to enable ticket actions and explain that resolving can resume work and send approved messages. Without explicit permission or if the ticket read or write tool is unavailable, set `ticketActions` to `false` and omit `call-tickets-write-tool`. Separately ask whether to enable organization creation. Only enable it for an agency admin who approves this permission and has access to `agency-create-org`. Otherwise set `orgCreation` to `false` and omit `call-agency-write-tool`. Never add other write tools, turn on live sharing or publish a public link. For a demo, omit the capability. If the host cannot create a connector-backed artifact, explain that limitation. An HTML preview alone runs the demo.
6. **Verify.** Ask the viewer to open the artifact and review the connector permissions. Confirm **Live** with the expected agency and one known client. Refresh, open the client and check the visible agency count in Town Hall against the same viewer’s open assignments. Confirm **Portfolio → Copy prompt to check for updates** shows this version. Do not paste real records into the handoff. A **Demo** label means live setup is incomplete.

## Connector capability

The declaration includes two optional write tools. A read-only installation omits both write tools and sets both flags to false.

**New org** uses `call-agency-write-tool` only for `agency-create-org`. The operator must choose who pays and confirm the company, normalized domain, billing and any starting credits. The artifact rechecks `agency-list-orgs` and the pool before submitting. The agency pays with one pool seat and optional credits, or the client starts a free trial. An existing domain may send a request to the Swan team. Never create a live org as an installation test.

**Tickets** fetches each client’s agency assignments when opened, up to three clients at once. Check the assignee picker against Town Hall. A missing or partial result is identified by client. Use Refresh to recheck all assignments.
The drawer uses `call-tickets-write-tool` only for `swan-resolve-ticket`, `swan-snooze-ticket` or `swan-dismiss-ticket`, one agency ticket per confirmation. It rechecks ownership and details, passes the client’s `orgId` inside `arguments`, then reads back the ticket to verify the change. Approvals can execute staged actions immediately. Never confirm a live change as an installation test. Use the fictional demo to try the buttons.

Town Hall reads agency tickets directly from the client overview. Opening a summary loads the full ticket through `call-tickets-read-tool` with `swan-get-ticket`. The other ticket tabs request their lists on demand. `fs-shell` reads the agent catalog and, when the viewer selects Treasury’s **By whom** breakdown, agency member IDs for spending attribution. Record queries read KPI definitions and history. Only the viewer’s connector supplies live results. A copied prompt may propose a change in a separate chat. Review the prompt and explicitly approve the specific action there.

```json
{
  "mcp": {
    "servers": [
      {
        "server": "Swan",
        "tools": [
          "call-agency-read-tool",
          "call-agency-write-tool",
          "call-automations-read-tool",
          "call-org-knowledge-read-tool",
          "call-outreach-read-tool",
          "call-tickets-read-tool",
          "call-tickets-write-tool",
          "fs-shell",
          "swan-get-outreach-analytics",
          "swan-get-sequence",
          "swan-query-records",
          "swan-search-executions",
          "swan-search-sequences",
          "swan-search-tickets"
        ]
      }
    ]
  }
}
```

## Troubleshooting

- **Demo after setup.** Check the connector name in both settings and the declaration. Verify agency access, organization policy and the viewer’s grants, then reload. Never infer that a missing tool alone proves the account type.
- **Only one section fails.** Check that section’s grants and client access. If the agency ticket fields are missing, check that the connector has the updated client overview. **Open** still shows visible tickets without assuming ownership. Build can still show the dated copy of the agent library.
- **A ticket says “This connection can’t resolve tickets from this page.”** Nothing changed. Choose **Open in Swan** and answer the ticket there. A new install or extra permissions do not change this.
- **A colleague cannot connect.** Each person should install their own private copy with their own connector. Never share a live client feed as a workaround.

## Update

1. Find the private artifact by title. Ask which copy if ambiguous. Read the version and connector from the settings block. For a pre-release copy with a separate `version.json`, read that version and ask before migrating any customizations.
2. Read the latest public guide and compare the three version numbers as integers. Stop if the installed version is equal or newer. If the source is unavailable, report an incomplete check.
3. Summarize every newer release below, any permission changes and the effect on custom edits. Wait for explicit approval before replacing files or changing permissions.
4. Update the same artifact using the Install steps. Preserve its link, privacy settings and connector name. Keep the new version number. Recheck the agency, one client and the displayed version. Never update on a schedule without approval. If the operator requests a weekly check, schedule a notification only.

## Release notes

### 1.4.4 · 2026-12-28

Resolving a ticket works with both the current and the next version of Swan. Update before Swan’s next release, because older copies can no longer resolve tickets after it. A successful snooze no longer shows an error. When Swan does not accept an update, the drawer says that nothing changed, shows Swan’s reason and offers **Open in Swan**. No permissions changed.

### 1.4.3 · 2026-12-28

Copy buttons now copy straight to the clipboard inside Claude. Before, they could open a text box instead. No permissions changed.

### 1.4.2 · 2026-12-28

The header shows your agency’s name next to the Swan mark, in the same font as the headings. The menu on the right shows **Live** or **Demo**. No permissions changed.

### 1.4.1 · 2026-12-28

“Agency” in the header is now set in Ms Madi, a thinner script. The lettering is embedded for offline use. Copy buttons no longer show the prompt text on the page. Paste a prompt to read it before you send it. No permissions changed.

### 1.4.0 · 2026-12-28

Build is now an illustrated gallery of Swan’s agent playbook. Each agent has its own page with how it works, an example where the playbook has one, when it fits and its setup prompt. An agent is set up with one starting method. Three prompts improve what a client already has: two use the Swan tune-up skill and one uses the Swan context cleanup skill. No permissions changed.

### 1.3.1 · 2026-12-28

The header pairs the official Swan mark with “Agency” in Caveat Bold. The lettering is embedded for offline use. No permissions changed.

### 1.3.0 · 2026-12-28

Adds **Tickets** for cross-client agency work and **New org** for creating client workspaces. The only new permission is optional `call-agency-write-tool`. Approve it separately from ticket actions.

### 1.2.0 · 2026-12-27

Adds one optional permission, `call-tickets-write-tool`, to the 12 reads. Review and confirm agency ticket answers, snoozes and dismissals in Town Hall. The map reserves red for exhausted credits or a majority of agents blocked or enabled automations repeatedly failing, with at least two affected.

### 1.1.0 · 2026-12-27

Switch to the 12 read permissions above. Replace the three direct agency reads, briefing, senders and usage with five shared read tools for agency, automations, outreach, org knowledge and tickets. Retain the seven direct tools shown above. Review the revised permissions before updating. Agent and ticket details now separate decisions, metrics and supporting evidence. Treasury includes tool calls and agent heartbeats.

### 1.0.0 · 2026-12-27

First release. Includes the island map, sortable portfolio, five client views, agent library, copyable prompts and version check.
