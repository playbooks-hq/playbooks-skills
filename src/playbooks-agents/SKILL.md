---
name: playbooks-agents
description: Configure and operate reusable Playbooks Workspace Agents. Use to inspect Agent permissions and assigned resources, connect a calling application, continue an Agent conversation, or follow an Agent execution and its results. Use for spending questions and publishing this resource to the Marketplace.
---

A Workspace Agent has its own configuration, conversations, grants, and attributable usage. Inspect retained Workers and their assignments from the conversation that owns them. The `workspace` toolset exposes `playbooks_worker_list` and assignment inspection and cancellation. The owning Operator delegates work to a Worker.

If Playbooks MCP is unavailable, install the CLI with `npm install --global @playbooks/cli@^1.1.0`, sign in with `playbooks login`, and run `playbooks mcp install codex` (use `claude`, `cursor`, or `vscode` for those editors). For this skill, include `core,operator,discovery,workspace` in the MCP server’s `--toolsets` argument alongside any other enabled groups. Reconnect the editor and check `playbooks_help`.

## Select and configure an Agent

Resolve the owning Workspace with `playbooks_workspace_list` and use its returned `uuid` as `workspace`. List Agents with `playbooks_agents`, resolve ambiguous names, and read the selected record with `playbooks_agent`. Carry its returned identifier as `agent`. The default `core` toolset covers discovery, configuration, invocation, schedules, and execution inspection. Conversations, grants, credential metadata, and budget inspection require the optional `workspace` toolset. Check the enabled input schemas with `playbooks_help`.

Creating an Agent with a developer key requires all eight managed Agent permissions in the target Workspace, including credentials, budgets, and lifecycle. To create an Agent, use `playbooks_agent_create` with its purpose, configuration, and a stable idempotency key. For an edit, read the current configuration, submit the requested change with its revision through `playbooks_agent_update`, and verify the saved record. Associating an Agent with a Project or Site organizes the Agent. Review runtime access and application grants separately before claiming the application can invoke it.

## Inspect access in both directions

- **Who may call the Agent?** Inspect direct human grants for the Agent through the resource access tools. Use `playbooks_agent_applications` for application roles. For a Project or Site caller, also inspect its runtime Agent access. When updating application roles, read the complete current grants and revision: the update replaces the grant list. Preserve unrelated callers.
- **What may the Agent use?** Inspect `playbooks_agent_resources` for assigned resources and `playbooks_agent_externals` for authorized external operations. Use the available options for that Agent when assigning a resource or granting operations. Inspect credential metadata through `playbooks_agent_credentials`; keep credential values out of the conversation. Check `playbooks_agent_budget` when the request depends on a spending limit.

## Execute or review work

Before the first execution, verify that the Agent has an active responses-capable model in `configuration.modelId`. Choose it in Agent settings or use its numeric ID from the authorized inference model catalog. When updating configuration, retain the existing settings and pass the current Agent revision.

For an explicitly requested one-off execution, review the Agent, instruction, and usage-bearing action. Call `playbooks_agent_invoke` with a stable idempotency key and the required confirmation. Inspect the returned execution identifier with `playbooks_agent_execution`. After an uncertain submission, reconcile with `playbooks_agent_executions` before retrying. Report the observed state, output or blocker; a receipt alone establishes admission.

For an ongoing conversation, select it through `playbooks_agent_conversations` and inspect its messages. Creating an empty conversation and sending a message are separate actions. Sending work with `playbooks_agent_conversation_send` can incur usage. For recurring work, review instructions, timezone, references and timing. Each occurrence starts a fresh Agent conversation. Use `playbooks_agent_schedule_occurrences` to find the outcome of a particular occurrence.

## Usage, budget and ledger

Use `playbooks_agent_usage` and `playbooks_agent_budget` for the selected Agent. Report period, units, scope and observed limit. Before a requested change, show the current and proposed values. Use `playbooks_agent_budget_update` with the current revision and the authorized fields, then reread the limit. Workspace limits still apply. For creator proceeds, inspect this Agent’s Settings → Ledger in the app. For Workspace-wide credit movements, invoices, settlements or transfers, resolve the owning Workspace and use its corresponding financial tools. Attribute a transaction to this Agent only when its record supports the link.

## Publish a Marketplace Template

Enable the `templates` toolset alongside the existing groups and reconnect before inspecting the draft. Use `playbooks_workspace_agent_template_draft` for the selected Agent; `playbooks_workspace_agent_template_create` creates or returns its draft. Review portable configuration, assignments and recipient setup. Keep original working outputs, application grants and credentials outside the recipient’s setup. Read `playbooks_workspace_template_source` for included material, exclusions, and recipient setup. Review listing details, visibility, and revision with the publisher. Use `playbooks_workspace_template_update` for requested edits. With explicit approval, publish the reviewed package with `playbooks_workspace_template_publish` and confirmation. On a revision conflict, read the draft again. Verify the published version with `playbooks_workspace_template_versions` and visibility with `playbooks_workspace_template`.

## Worked request

> Can our Pricing Project call the Quote Review Agent, and what happened on its last execution?

Resolve both resources in the selected Workspace. Inspect the Project’s runtime access with `playbooks_project_agent-access` and the Agent’s application roles with `playbooks_agent_applications`. Identify which grant covers the caller or which access is missing. List executions, select the latest by its returned timestamp, and inspect its details with the same Agent and execution ID. Report the access evidence and last observed outcome. If there are no visible executions, say so. This inspection requires no new invocation or credential rotation.
