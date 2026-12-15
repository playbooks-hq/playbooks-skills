---
name: playbooks-chats
description: Find, create, and continue Playbooks Chats from an editor. Use to review a conversation, inspect supplied Sources or working files, submit a message to the Chat Operator, or follow a specific run to its result. Use for spending questions and identifying eligible reusable outputs.
---

A Chat owns one conversation and a working File system. Use a Project for software with a working preview. The `workspace` toolset includes Chat and Worker operations.

If Playbooks MCP is unavailable, use Node.js 22.20 or newer and install the CLI with `npm install --global @playbooks/cli@latest`, sign in with `playbooks login`, and run `playbooks mcp install codex` (use `claude`, `cursor`, or `vscode` for those editors). For this skill, include `core,operator,discovery,workspace` in the MCP server’s `--toolsets` argument alongside any other enabled groups. Reconnect the editor and check `playbooks_help`.

## Find the conversation

Use `playbooks_workspace_list` and pass the selected Workspace’s returned `uuid` as `workspace`. Search by name with `playbooks_workspace_chats`. Check archived Chats if the developer is looking for an older one. A scoped developer key can be limited to Chats created with that key. Use the same authorized connection when resuming work. Resolve ambiguous matches before writing. Read `playbooks_workspace_chat` for the Chat UUID, its conversation UUID, current revision, and capabilities. Use the returned Chat and conversation identifiers in their respective fields.

To start a new Chat, use `playbooks_workspace_chat_create` with the requested name and a stable idempotency key. Creation gives the developer an empty conversation. Send a message when they want the Operator to start work.

## Read or continue a Chat

Read `playbooks_workspace_messages` with `workspace`, `chat`, and `conversation`. Follow `meta.nextCursor` for earlier context as needed. A history read preserves unread state. If asked to mark the conversation read, pass the returned observation time and the last reviewed message ID to `playbooks_workspace_chat_conversation_read` for the same targets.

For an authorized Operator request, submit `playbooks_workspace_message_create` with the same targets, the task text, and a stable `data.idempotencyKey`. Confirm the intended action and its possible usage before passing `confirm: true`. If the response is uncertain, inspect the conversation before retrying the same request. Read the returned message for a result, clarification request, or run reference. Use `playbooks_workspace_runs` to find attempts for that message, then `playbooks_workspace_run` with the Workspace UUID and the selected numeric run ID. Report the observed output or outstanding decision; a queued receipt only establishes submission.

For bounded delegation, ask the Chat Operator to assign a Worker in this conversation. To inspect Workers, use `playbooks_worker_list` with `workspace`, `kind: "chat"`, the Chat UUID as `owner`, and the numeric conversation ID as a string in `conversation`. Use `playbooks_worker_tasks` with the selected `worker` UUID to check assignment progress. Read the parent conversation to verify that the Operator reviewed the result.

## Work with files and retained results

A Source is supplied input. Check the exact version and destination revision before copying it. A retained Artifact has its own identity and checkpoints.

For finished content, use `playbooks_content_list` and `playbooks_content_read` to inspect the relevant working files. With authorization, send the exact tree revision and changes to `playbooks_content_apply`. Re-read the saved revision and use `playbooks_content_preview` for a static preview. A conflict requires fresh review. If targeted editing is unavailable, use the Studio. Never replace the entire tree as a shortcut or start an Operator solely to save an edit.

## Archive or delete a Chat

Use `playbooks_workspace_chat_update` with `workspace`, `chat`, and the current `data.revision`. For an approved archive, pass `data.action: "archive"` and `confirm: true`, then reread the Chat to verify its archived state. For an approved deletion, pass `data.action: "delete"`, the exact Chat name as `data.confirmation`, and `confirm: true`. Report the returned `operationId` and `status`. A queued deletion is pending.

Chat schedules are private to their creator in the Workspace. Each occurrence starts a new conversation by default, so the schedule is independent of the Chat where it was created. Archiving or deleting that Chat leaves the schedule in place. Pause recurrence, disable a webhook, or delete the schedule explicitly in **Schedules**. If a schedule explicitly targets a conversation that is unavailable, execution is blocked until the target is available or you change the destination.

## Usage, budget and ledger

Use Chat Settings → Usage for attributable consumption. Check the owning Workspace budget for its ceiling. Report a Chat-specific figure only when the source identifies the Chat. For creator proceeds, inspect this Chat’s Settings → Ledger in the app. For Workspace-wide credit movements, invoices, settlements or transfers, resolve the owning Workspace and use its corresponding financial tools. Attribute a transaction to this Chat only when its record supports the link.

## Marketplace requests

Identify the eligible output. The signed-in publisher reviews the exact Artifact, static Chat-backed Site or Workspace package, redistribution rights and terms in the Studio. Do not offer a whole Chat or Project as a template. Confirm publication only after inspecting the resulting version.

## Worked request

> In my Launch Review Chat, what did we decide about the rollout, and which parts still need approval?

Resolve the Workspace and Chat, read its conversation history, and follow the cursor until you find the decision and its replies. If a message refers to a saved Plan, inspect that revision with `playbooks_workspace_plan_get`. Report the agreed rollout, any open decision, and the message or Plan revision that supports each. This request can be answered with read-only tools.
