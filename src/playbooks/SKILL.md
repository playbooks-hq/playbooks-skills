---
name: playbooks
description: Connect an editor to Playbooks, discover authorized Workspaces, or choose a Playbooks resource for a new developer task. Use for onboarding and questions about how Playbooks works.
---

Read [the resource model](references/resource-model.md) when selecting a destination and [the MCP guide](references/using-playbooks-mcp.md) when connecting or inspecting access.

Start with `playbooks_help` and `playbooks_status`. Use `playbooks_workspace_list` to resolve the intended Workspace. For direct invitations check `playbooks_shared_resources`. Reuse exact returned identifiers and clarify ambiguous names before changing anything.

For a finished content edit, find the Chat with `playbooks_workspace_chats`. Inspect `playbooks_content_list` and `playbooks_content_read`, apply the authorized change to its exact revision with `playbooks_content_apply`, then verify the saved file and preview. Use the playbooks-content Skill when installed. A request to edit working files does not authorize an Operator run, publication or Site update.

For application development inspect `playbooks_projects`. For a retained Artifact, follow `playbooks-artifacts` to review its checkpoint and audience. Use the scoped source and revise tools for direct edits to existing Docs, Sheets or Custom collections. For production operations, inspect the target Site and current release first. Use available specialist Skills for deeper workflows.

Check tool availability on this connection before proceeding. If a tool is missing, inspect its name with `playbooks_help` and check the installed CLI help. Explain required toolsets or hand off to the Studio if unsupported. Respect read-only mode and permission denials across clients.
