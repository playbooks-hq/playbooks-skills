---
name: playbooks-agents
description: Author a Playbooks Project Agent, inspect or test the version released to a Site, and integrate a managed Agent into an authenticated application backend.
---

## Find the environment

Resolve the owning Workspace and Project before editing. Use `playbooks_project_agents` to find the draft and `playbooks_project_agent` to inspect it. Use `playbooks_project_agent_create` with a stable idempotency key or update the draft with its current `expectedRevision`. Review instructions, model, selected resources, and connection requirements before saving. The draft works in the source Project. A Site uses the Agent definition in its active release.

Use the CLI or the corresponding Project or Site Agent conversation tools exposed by MCP. Include the `project` and `workspace` toolsets and inspect the tool schemas before mutating a resource. An authorized builder has a separate conversation in each environment. Review the exact environment, Agent and conversation before sending a usage-bearing message.

## Integrate a backend

Authenticate your application users on your server. Pass a stable opaque identifier derived from the verified user as `Playbooks-Agent-Subject`. Keep `PLAYBOOKS_AGENTS_URL` and `PLAYBOOKS_AGENTS_KEY` in backend code. Use the scoped SDK runtime client or the managed Agent conversation API for that Agent. Use a fresh idempotency key per conversation creation or message and reuse the original key for an exact retry. Poll the returned execution or read its saved messages. A successful admission can precede completion.

Verify the user's authority over the domain record before granting a connection operation. For BigCommerce order status, assign a separate Orders read-only account to the intended Project or Site. Verify the authenticated customer owns the order, then submit the exact `commerce-bigcommerce-orders` / `get_order` grant with `orderId` and `customerId`. The Agent can read the status fields through the admitted account. Keep the provider credential in the connection settings.

## Review operation and release evidence

Verify each Site's active release and connection settings independently. Check the status, admitted revision and environment, payer, and usage in the execution receipt. Inspect the exact saved result. Use the current run controls for retry, continue or cancel when allowed. A Project template can carry a portable Agent definition and its connection requirements; set up the copied environment's accounts before release.
