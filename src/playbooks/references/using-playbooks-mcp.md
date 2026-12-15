# Connecting and selecting targets

Install the Playbooks CLI with `npm install --global @playbooks/cli@latest` on Node.js 22.12 or newer. The skills installer requires Node.js 22.20 or newer. Authenticate outside the conversation with `playbooks login`, complete browser sign-in, and run `playbooks status`. Register the stdio server with `playbooks mcp install codex` (or `claude`, `cursor`, `vscode`). Keep tokens in CLI configuration or a secret manager.

For Chat and Project tools in Codex, keep the package version registered by the CLI. Add `"--toolsets", "core,operator,discovery,workspace,project"` to the existing Playbooks arguments, merging any other groups you use. Preserve other options such as `--read-only`.

Inspect `playbooks_help` for enabled tools and their input schemas. Default toolsets are `core,operator,discovery`. Project configuration and source operations may require `project`. Explicit `--toolsets` replaces the defaults, so retain the groups needed for the task. Use `templates` for supported listing management and `sites` for advanced Site operations when available. Complete template publication and remix in the Studio. Restart the MCP connection after changing its configuration. The `--read-only` flag filters out mutations. Server permissions still govern access.

Use the `project` toolset for Project Agent drafts and Project builder conversations. Use `workspace` for Site Agent settings, Site builder conversations, and conversation Workers. For example, `playbooks_project_agent_conversation_list` takes `workspace`, `project`, and `agent`. The Site equivalent, `playbooks_site_agent_conversation_list`, takes `workspace`, `site`, and `agent`. The backend application API uses its own environment credential and an authenticated user subject.

Use `playbooks_worker_tasks` with the exact owner, conversation, and Worker to inspect assignments. For an authorized stop, pass the identified `task` to `playbooks_worker_cancel-task` with the same scope, then check the returned status and reread the task.

Use `playbooks_workspace_list` to find authorized Workspaces and pass the selected Workspace's returned `uuid` as `workspace`. Existing Project operations also take `project`. Resolve ambiguous names with the developer. Review the target and requested effects before passing `confirm`. Preserve a reviewed revision or idempotency key when the schema requires it. After an uncertain write, inspect the resulting state before retrying.

Use the [public reference](https://www.playbooks.ai/reference) for API consumers and the [documentation index](https://www.playbooks.ai/docs/llms.txt) for product guides.
