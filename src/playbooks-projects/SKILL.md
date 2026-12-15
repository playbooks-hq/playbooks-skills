---
name: playbooks-projects
description: Inspect or develop a Playbooks Project from an editor. Use for listing Projects, reviewing source or configuration, submitting Project Operator work, and following runs to a working preview. Use for spending questions and identifying eligible reusable outputs.
---

A Project owns the source and working preview. Release a reviewed revision to a Site for production. Share access to collaborate on the same Project.

If Playbooks MCP is unavailable, use Node.js 22.20 or newer and install the CLI with `npm install --global @playbooks/cli@latest`, sign in with `playbooks login`, and run `playbooks mcp install codex` (use `claude`, `cursor`, or `vscode` for those editors). For this skill, include `core,operator,discovery,project` in the MCP server’s `--toolsets` argument alongside any other enabled groups. Reconnect the editor and check `playbooks_help`.

1. Resolve the Workspace with `playbooks_workspace_list`. Pass its returned `uuid` as `workspace` to `playbooks_projects`. Match the requested Project and carry the Workspace UUID and Project identifier into subsequent operations.
2. Inspect Project Git source with `playbooks_project_source`. For a supplied Source, pass the owning conversation, source, and version to `playbooks_project_source_get`. Use `playbooks_help` to check the enabled tool and its inputs.
3. Resolve the intended conversation with `playbooks_project_conversations`. If the request calls for a new conversation, create it with `playbooks_project_conversation_create` and use its returned identifier. To submit authorized Operator work, call `playbooks_project_message_create` with `workspace`, `project`, `conversation`, and `data` containing the task text, intended mode, and a stable `idempotencyKey`. Review the target and usage-bearing action before setting `confirm`. Reconcile an uncertain response before resubmission.
4. Inspect the message receipt. Handle clarification, a queued message, or an identified execution attempt according to its actual state. Use playbooks_project_runs and playbooks_project_run to follow the selected attempt. Report its outcome, outstanding blockers, and any observed preview or revision. For a preview request, stop at the working preview.
5. For a production release, use `playbooks_project_sites` to find the intended Site. Inspect its source and saved revisions with `playbooks_site_source` and `playbooks_site_release-options`. Call `playbooks_site_preflight` with the Workspace, Site, and reviewed source, revision, component, current release, and configuration revision. For an authorized deployment, use `playbooks_site_deploy` with those same values, a stable request ID, and confirmation. Follow the receipt’s release UUID with `playbooks_site_release` and verify the serving release with `playbooks_site`.

For a bounded assignment, ask the Project Operator to delegate within the intended conversation. Enable `workspace` alongside the Project tools to inspect Workers. Pass `workspace`, `kind: "project"`, the Project UUID as `owner`, and the numeric conversation ID as a string in `conversation` to `playbooks_worker_list`. Use `playbooks_worker_tasks` with the selected `worker` UUID and verify the reviewed result in the parent conversation.

## Usage, budget and ledger

Use `playbooks_project_usage` and `playbooks_project_budget` for the selected Project. Report period, units, scope and observed limit. Before a requested change, show the current and proposed values. Use `playbooks_project_budget_update` with confirmation and the authorized fields, then reread the limit. Workspace limits still apply. For creator proceeds, inspect this Project’s Settings → Ledger in the app. For Workspace-wide credit movements, invoices, settlements or transfers, resolve the owning Workspace and use its corresponding financial tools. Attribute a transaction to this Project only when its record supports the link.

## Marketplace requests

Identify the eligible output. The signed-in publisher reviews the exact Artifact, static Chat-backed Site or Workspace package, redistribution rights and terms in the Studio. Do not offer a whole Chat or Project as a template. Confirm publication only after inspecting the resulting version.
