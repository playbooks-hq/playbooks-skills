---
name: playbooks-marketplace
description: Discover Playbooks Marketplace templates, compare public listings and collections, and remix an exact Chat, Project, or Workspace template version.
---

Ask what the recipient should receive. A Template lets the recipient remix an independent resource. An invitation grants access to the same resource, and a Site release serves an application.

If Playbooks MCP is unavailable, use Node.js 22.20 or newer and install the CLI with `npm install --global @playbooks/cli@2.0.0`. Sign in with `playbooks login`, then run `playbooks mcp install codex` (or use `claude`, `cursor`, or `vscode`). In the existing MCP configuration, include `core,operator,discovery,templates` in `--toolsets`, keeping any other enabled groups. Reconnect the editor and check `playbooks_help`.

## Discover and remix

Use `playbooks_templates` for public discovery. Set `kind: "all"` to search across template types, with optional `query` text. To narrow results, set `kind` to `"chat"`, `"project"`, or `"workspace"`. Omitting `kind` lists Project templates only. In the CLI, use `playbooks templates --kind all` or pass the specific type to `--kind`. A Project template can include managed Agent definitions for development.

Use `playbooks_collections` to browse public collections. The template search’s Following view requires an authorized Workspace and a developer key with `marketplace.listings.read`.

Inspect the listing with `playbooks_template`. Use its `currentVersion.uuid` for the current published version. Use Explore in the app to select a different published version and review its setup. The `templates` toolset adds protected operations for owned drafts, publishing, remix, and adopted Chat setup.

For a Chat or Project remix, confirm the intended destination and creation authority. Resolve the destination with `playbooks_workspace_list` and pass the returned Workspace `uuid` as `workspace`. A developer key needs `marketplace.listings.read` plus the grant for the selected template type. For a Chat, add `chats.run`. For a Project, add `projects.create` and use **All projects** scope. Call `playbooks_workspace_template_remix` with the listing identifier as `template`, the exact published version UUID as `data.versionId`, a stable UUID as `data.idempotencyKey`, and `confirm: true` after approval. Inspect the result and report its identifier and remaining setup. Reconcile an uncertain response before retrying with the same key and inputs.

For a Workspace template, use Explore as a signed-in person. Remix creates a new private Workspace owned by the recipient. Continue setup there with the recipient’s own access and credentials.

## Set up a remixed Chat

Remix restores the Chat’s working files and eligible Artifact editing assets into its File system. Reusable Files, Designs, and Skills are separate imports into the destination Workspace.

Use `playbooks_workspace_chat_template_setup` for the adopted Chat’s inventory and `playbooks_workspace_chat_template_item` to inspect an exact item by category and key. These tools require `chats.read` and `marketplace.listings.manage` on the same authorized connection, plus Chat administration and Workspace resource management authority. To import reviewed items, call `playbooks_workspace_chat_template_import` with the adopted `chat`, its `workspace`, `confirm: true`, and `data` containing one `category` (`files`, `designs`, or `skills`), the reviewed `keys`, `acknowledgment: true`, and a stable UUID `idempotencyKey`. Configure Connectors and MCPs separately with recipient-authorized credentials.

## Compare candidates

Compare candidates by template type, publisher, version, included resources, permissions, and remaining setup. Use the selected Workspace’s Library in the app to save a listing or organize a Workspace Collection. Remix only when the developer asks for an independent resource.

For a publishing request, start from the owning Chat, Project, or Workspace. Follow [source review and publication](references/marketplace-publication.md).
