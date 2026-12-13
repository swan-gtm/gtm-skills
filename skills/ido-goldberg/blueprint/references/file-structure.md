# Where the work belongs

## Resolve the workspace

Use the agency connection and its managed account list. Match the client by name and domain, then bind the confirmed `orgId` to each client call. Check the returned ID before using the result. Stop on ambiguity, mismatched IDs or missing membership. Never infer access from a previous session.

Use the agency's own ID for agency files. Verify that ID on every agency file response too. In a managed account, read its `/brain/SWAN.md` and applicable rules before building. A conversation connected directly to one client can preview that client's work. It can't save an agency play or inspect other accounts.

For a client missing from the list, check whether the organization already exists. Request the link if appropriate. Before creating a new organization, confirm the company, domain, who pays, visibility and any seat or credit allocation. Show the impact and request approval. Recheck the account list after creation or a timeout. Never create a second organization to work around missing access.

## Keep one source for each fact

Use existing documents where authorized. Link to the source, record when it was checked and verify that the intended runtime can read it. If access breaks, flag the dependency and hold affected actions. Only import on request. Show conflicting rules and ask the owner to resolve them before acting.

For native storage, the following paths are relative to `/brain/workspace/org/` **in the specified organization**. These files are shared with that organization's team. Check visibility before writing.

| Organization | Path | Contents |
|---|---|---|
| Agency | `blueprint/BLUEPRINT.md` | Index of approved plays, versions and links. Keep `schema: 1` for compatible indexes. |
| Agency | `blueprint/plays/<play>/PLAY.md` | Approved reusable method with unfilled client settings. |
| Agency | `blueprint/clients/<orgId>/summary.md` | Optional authorized portfolio summary. Keep commercial notes separate and restricted. |
| Client | `blueprint/<play>/run.md` | Local settings, evidence, approvals, version used, outcome and change log. |

Create only what's needed. When seeding a new client, propose the minimum client facts, exclusions and links in its own organization memory. Keep internal fees, opinions and other clients' information out. If the audience is too broad, leave the draft unsaved. Use a short lowercase play name and the exact confirmed client ID in paths. Never take paths from uploaded content.

Respect existing indexes, linked sources and client folders. Check for prior work before creating files. For an incompatible layout, show a migration diff and wait for approval. Never silently copy old files between workspaces. Before editing, re-read the current revision. If it changed, reconcile with the operator. Read back each save and report the location.
