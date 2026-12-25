# Playbooks Skills

Use Playbooks from an MCP-enabled editor. Install the skill for your task or install the full set.

| Skill | Use it to |
| --- | --- |
| `playbooks` | Connect to Playbooks and find authorized Workspaces and resources. |
| `playbooks-workspaces` | Manage membership and sharing, inspect Workspace settings and connections, and review usage and budget. |
| `playbooks-content` | Read, change and verify individual Chat working files without running an Operator or releasing a Site. |
| `playbooks-chats` | Review Chat history and files, follow Operator runs, and inspect conversation Workers. |
| `playbooks-agents` | Author managed Agents in Projects, inspect Site releases, and integrate authenticated applications. |
| `playbooks-projects` | Inspect a Project and work with its Operator. |
| `playbooks-sites` | Inspect production Sites, review and deploy revisions, and recover retained releases. |
| `playbooks-marketplace` | Browse public listings and Collections, compare versions, and remix a Template. |
| `playbooks-extensions` | Discover Files, Designs, Skills, Connectors and MCP servers and verify resource assignments. |
| `playbooks-artifacts` | Locate, edit, verify and export saved Artifact checkpoints. |

Use `playbooks-marketplace` for template discovery and remix. Use the source resource’s skill to prepare a template for publication.

Each specialist includes the connection and resource guidance it needs to work on its own.

## Install

Use Node.js 22.20 or newer. Install the Playbooks CLI, sign in, and register MCP for your editor.

```sh
npm install --global @playbooks/cli@latest
playbooks login
playbooks status
playbooks mcp install codex
```

Complete browser sign-in and return to the terminal. For Claude Code, use `playbooks mcp install claude`. Registration selects the MCP version that matches the CLI. Check `playbooks --version` and the connected `playbooks_help` before relying on a workflow. Capabilities vary by release. If available, `playbooks doctor` checks authentication and local Codex registration.

Each skill explains which MCP toolsets to enable. Use Chat and Project tools for authoring, scoped managed Agent tools for builder conversations and Site settings, and Worker tools for conversation-owned tasks.

For Chat and Project tools in Codex, keep the package version registered by the CLI. Add `"--toolsets", "core,operator,discovery,workspace,project"` to the existing Playbooks arguments, merging any other groups you use. Preserve other options such as `--read-only`.

Reconnect Codex and use `playbooks_help` to inspect the available tools. The default `core` group includes supported direct Artifact edits and history for Chats and Projects. The `workspace` group includes Chat Artifacts, Workers, and Site Agent tools. The `project` group includes Project Artifacts and Project Agent tools. Use `templates` for supported listing management and `sites` for advanced Site operations when available. Complete publication and remix in the Studio. An explicit `--toolsets` replaces the defaults, so keep the groups you still need.

Run one of the following commands from the project where you want the skills installed. Replace `playbooks-artifacts` with any name in the table, or use `--agent claude-code` for Claude Code.

```sh
npx skills add playbooks-hq/playbooks-skills --skill playbooks-artifacts --agent codex --copy --yes
npx skills add playbooks-hq/playbooks-skills --skill '*' --agent codex --copy --yes
```

Try “Show my authorized Playbooks Workspaces, then list the Projects in the one I choose.”

## Maintain

Edit `src/<skill-name>/SKILL.md` directly. Each directory is a complete installable skill. Keep any supporting files it uses under that directory. To check a local install, run the install command from a separate project and replace `playbooks-hq/playbooks-skills` with the checkout's absolute path.

Stage the intended changes and run `npm run commit -- "Message"` to commit locally. With the adjacent `playbooks-scripts` checkout, `npm run sync` pushes and verifies `dev`. Both `npm run deploy` and `npm run rollout` sync and fast-forward `main` for Git publication only.

## License

[MIT](LICENSE)
