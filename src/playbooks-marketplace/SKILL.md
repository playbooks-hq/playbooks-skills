---
name: playbooks-marketplace
description: Discover Playbooks Marketplace templates, compare public listings and collections, and guide a signed-in user through remixing an Artifact, Site, or Workspace template.
---

Ask what the recipient should receive. A Template lets the recipient remix an independent resource. An invitation grants access to the same resource, and a Site release serves an application.

If Playbooks MCP is unavailable, use Node.js 22.20 or newer and install the CLI with `npm install --global @playbooks/cli@latest`. Sign in with `playbooks login`, then run `playbooks mcp install codex` (or use `claude`, `cursor`, or `vscode`). In the existing MCP configuration, include `core,operator,discovery,templates` in `--toolsets`, keeping any other enabled groups. Reconnect the editor and check `playbooks_help`.

## Discover and remix

Use `playbooks_templates` with `kind: "all"` and optional `query`. Inspect the available schema before filtering to `artifact`, `site` or `workspace`. Browse collections with `playbooks_collections`. Compare publisher, version, included materials, permissions and setup requirements. Inspect the chosen listing with `playbooks_template`.

For an independent copy, open the selected published version in Explore. The signed-in recipient reviews its contents, confirms the destination and completes Remix. Verify the new identity and explain remaining setup before suggesting further work.

- An Artifact remix creates a private editable copy.
- A static Site remix creates a private Chat with working files. Creating or releasing a Site requires a separate request.
- A Workspace remix creates a private Workspace with fresh account setup. Connections and automation require separate authorization.

If interrupted, inspect the destination before repeating the operation. For a publishing request, follow [source review and publication](references/marketplace-publication.md).
