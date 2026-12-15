---
name: playbooks-workspaces
description: Manage a Playbooks Workspace from an editor. Use for membership and invitations, resource sharing, Workspace settings and connected resources, or questions about Workspace usage and budget. Use for budget changes, billing and creator earnings, Enterprise policies and Workspace Template publishing.
---

Resolve the target with `playbooks_workspace_list` and pass the selected record’s `uuid` as `workspace`. Ask which Workspace the developer means when names are ambiguous. Someone with direct access to a single resource can find their accepted grants through `playbooks_shared_resources`, including the owning Workspace.

If Playbooks MCP is unavailable, use Node.js 22.20 or newer and install the CLI with `npm install --global @playbooks/cli@latest`, sign in with `playbooks login`, and run `playbooks mcp install codex` (use `claude`, `cursor`, or `vscode` for those editors). For this skill, include `core,operator,discovery,workspace` in the MCP server’s `--toolsets` argument alongside any other enabled groups. Reconnect the editor and check `playbooks_help`.

Use `playbooks_help` to inspect the connected server’s toolsets and input schemas. Discovery works with `core`; the administrative operations below require the optional `workspace` group. When enabling it, retain the other groups the developer needs and reconnect. A read-only connection is sufficient for inspection.

## Membership and access

Use `playbooks_workspace_members` for membership and `playbooks_workspace_invitations` for pending invitations. Follow pagination before reporting a complete inventory. For access to one Chat or Project, inspect that resource’s visibility, direct grants, and outstanding invitations. Use `playbooks_resource_members` and `playbooks_resource_invitations` with the owning Workspace, resource ID, and the matching resource type in `kind` (`chats` or `projects`). A private resource may have direct collaborators. A Workspace-visible resource can also be accessible through membership.

For a membership lifecycle change, read `playbooks_workspace_member_governance` first. Explain the effect on owned resources and any blockers. Use the selected action’s required revision, recipient or typed name as applicable. If the revision changes, inspect governance again. Verify the resulting membership state and disposition of owned resources.

## Settings, connections, and usage

Use `playbooks_workspace_settings` for Workspace Operator defaults and instructions. For an authorized change, inspect the current settings, send only the requested fields through `playbooks_workspace_settings_update`, then read them back. Check a resource’s own settings when the question concerns its effective configuration. Public profile fields such as name and tagline belong to `playbooks_workspace_update`.

Use `playbooks_workspace_connectors` and `playbooks_workspace_mcps` to inventory configured connections. Use `playbooks_workspace_secrets` for metadata. Keep credentials in the app’s setup flow. Workspace skills returned by `playbooks_workspace_skills` are resources inside Playbooks; editor skills are installed in the developer’s environment.

## Budgets, billing, and creator earnings

Use `playbooks_workspace_budget` to inspect the current limit before a change. Show the requested credit limit, stop-new-work behavior, thresholds and recipients as applicable. Apply only the authorized fields with `playbooks_workspace_budget_update` and confirmation, then reread the budget. Explain which work the limit governs.

For funding and charges, open **Workspace Settings → Billing**. Use `playbooks_workspace_credits` for credit records and `playbooks_workspace_invoices` for invoices. Open **Workspace Settings → Usage** or use `playbooks_workspace_usage` to see consumption by resource or service.

For creator earnings, open **Workspace Settings → Ledger**. Use `playbooks_workspace_settlements` and `playbooks_workspace_settlement` to inspect finalized allocations from eligible paid use of adopted templates. Use `playbooks_workspace_transfers` to trace movement to the merchant account, then check payout history in the Ledger for delivery to the bank. A finalized allocation, a transfer, and a payout are separate stages. A missing deposit calls for reconciliation of the recorded payment status and reference.

Match the Workspace and period when comparing records, and follow pagination before reporting complete results. Keep credits and currency separate, and compare amounts in the same currency. Report the dates, amounts, statuses, and references returned, along with the range searched. Use Workspace activity for operational events.

See [Billing](https://www.playbooks.ai/docs/billing/overview), [Usage](https://www.playbooks.ai/docs/billing/usage), and [Ledger](https://www.playbooks.ai/docs/marketplace/ledger).

## Governance, publishing and Library

For Enterprise questions, establish the selected Workspace, entitlement and administrator capability. Inspect `playbooks_workspace_resource-retention` through the exact tool name returned by `playbooks_help`. Read the current policy before an authorized retention update and verify it afterward. Use Workspace settings in the app for MFA, SSO, zero data retention, Marketplace policy and audit history when the corresponding control is absent from the connected tools. Report only policies actually observed.

Publish a portable Workspace package from Workspace Settings → Marketplace. Review the included resources and their relationships, governance and setup with the owner. Check Workspace publication policy and redistribution rights. The signed-in owner must personally confirm the exact reviewed package and terms in the Studio. Then verify the listing visibility and published version. For saved Marketplace items, open Library in the selected Workspace to manage bookmarks and Collection membership. Confirm the intended Workspace before changing its curation.

## Worked request

> Give our client view access to the Launch Project only.

Resolve the Workspace, then use `playbooks_projects` to select Launch. Inspect its direct members and pending invitations with `kind: "projects"`. If the intended recipient already has access or a matching pending invitation, report what you found. Otherwise resolve the recipient email and role, then use `playbooks_resource_invite` with the reviewed target, schema-supported Viewer role and confirmation. Re-read the invitations and report whether the invitation is pending or access has been accepted. Keep Workspace membership unchanged.
