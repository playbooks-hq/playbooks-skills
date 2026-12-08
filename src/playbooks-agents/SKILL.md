---
name: playbooks-agents
description: Author a Playbooks Project Agent, inspect or test the version released to a Site, and integrate a managed Agent into an authenticated application backend.
---

## Find the environment

For initial setup, use Node.js 22.20 or newer, run `npm install --global @playbooks/cli@2.0.0`, run `playbooks login`, and register MCP with `playbooks mcp install codex` (or `claude`, `cursor`, or `vscode`). Retain `core,operator,discovery,project,workspace` in `--toolsets`. Reconnect and inspect `playbooks_help`.

Resolve the owning Workspace and Project before editing. Use `playbooks_project_agents` to find the draft and `playbooks_project_agent` to inspect it. Review instructions, model, selected resources, and connection requirements before saving. The draft works in the source Project. A Site uses the Agent definition in its active release.

Use `playbooks_project_agent_create` with `workspace`, `project`, and `data` containing the name, configuration, and a stable `idempotencyKey`. To edit the draft, use `playbooks_project_agent_update` with the same scope, the `agent` UUID, and its current `data.expectedRevision`. Review the edit before confirming it.

## Exercise a definition or configure a Site

Builder conversations belong to the authorized builder in the selected environment. Use `playbooks_project_agent_conversation_list` and `playbooks_project_agent_conversation_create` in the `project` toolset, or `playbooks_site_agent_conversation_list` and `playbooks_site_agent_conversation_create` in `workspace`. Pass `workspace`, the exact `project` or `site`, and the `agent` UUID. Create a conversation with a stable `data.idempotencyKey`.

Use the matching `playbooks_project_agent_conversation_send` or `playbooks_site_agent_conversation_send` with the same scope, the conversation UUID as `conversation`, and `data.text` and `data.idempotencyKey`. Review the target and usage before confirming. Pass the returned run ID as `execution` to `playbooks_project_agent_conversation_result` or `playbooks_site_agent_conversation_result` in the same environment. Project builder conversations exercise the draft. Site builder conversations exercise the active release.

Inspect production settings with `playbooks_site_agent_settings` using `workspace`, `site`, and `agent`. Make authorized availability or binding changes with `playbooks_site_agent_settings_update`, the current `data.expectedRevision`, and confirmation. To prepare MCP bindings for a prospective release, pass `data.preparation: "draft"` and the precise source revision as `data.expectedSourceRevision`. Edit the definition in its source Project and release it to the Site.

To inspect conversation Workers, use `playbooks_worker_list` with `workspace`, `kind` set to `"project-agent"` or `"site-agent"`, the environment UUID as `owner`, and the exact `agent` and builder `conversation` UUIDs. Use `playbooks_worker_tasks` with the selected `worker` UUID, then verify any result in the owning conversation.

## Integrate a backend

Authenticate your application users on your server. Pass a stable opaque identifier derived from the verified user as `Playbooks-Agent-Subject`. Keep `PLAYBOOKS_AGENTS_URL` and `PLAYBOOKS_AGENTS_KEY` in backend configuration. Use the [managed Agent API](https://www.playbooks.ai/reference) or an SDK verified to support that API. Use a fresh idempotency key per conversation creation or message and reuse the original key for an exact retry. Poll the returned execution or read its saved messages. A successful admission can precede completion.

Verify the user's authority over the domain record before granting a connection operation. For BigCommerce order status, assign a separate Orders read-only account to the intended Project or Site. Verify the authenticated customer owns the order, then submit the exact `commerce-bigcommerce-orders` / `get_order` grant with `orderId` and `customerId`. The Agent can read the status fields through the admitted account. Keep the provider credential in the connection settings.

## Review operation and release evidence

Verify each Site's active release and connection settings independently. Check the status, admitted revision and environment, payer, and usage in the execution receipt. Inspect the exact saved result. Use the current run controls for retry, continue or cancel when allowed. A Project template can carry a portable Agent definition and its connection requirements; set up the copied environment's accounts before release.
