---
name: playbooks-extensions
description: Discover Workspace Files, Designs, Skills, Connectors and MCP servers, inspect their assignments, and verify what a Chat or Project can use.
---

Resolve the Workspace with `playbooks_workspace_list`. Ask which consuming resource needs the extension. Pass the selected Workspace UUID as `workspace` and inspect the enabled tools with `playbooks_help`.

If Playbooks MCP is unavailable, use Node.js 22.20 or newer and install the CLI with `npm install --global @playbooks/cli@latest`, sign in with `playbooks login`, and run `playbooks mcp install codex` (use `claude`, `cursor`, or `vscode` for those editors). For this skill, include `core,operator,discovery,workspace,project` in the MCP server’s `--toolsets` argument alongside any other enabled groups. Reconnect the editor and check `playbooks_help`.

1. Inventory the relevant resource type using `playbooks_workspace_files`, `playbooks_workspace_designs`, `playbooks_workspace_skills`, `playbooks_workspace_connectors` or `playbooks_workspace_mcps` in the workspace toolset. Report matching records and IDs. A managed File supplies scoped context; use the Chat File system for working output. A Playbooks Skill configures a platform Operator; editor skills install in the developer environment.
2. Check the consumer. Chats inherit Workspace configuration; report which effective settings you can actually inspect. For a Project inspect `playbooks_project_resources_state` and its applicable files, designs, skills, connectors or MCP inventory in the project toolset.
3. For a requested change, show the target, selected resource ID and effect. Inspect the exact mutation schema for that resource type. Preserve unrelated assignments and supply the reviewed revision where required. Reread effective assignments afterward. If setup requires an account connection or secret, hand off to the app and recheck readiness. An available or assigned connector alone does not establish authorization for a particular external action.
