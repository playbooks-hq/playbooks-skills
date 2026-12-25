# AGENTS

## Overview

Portable developer skills for Playbooks.

This file governs contributions to `playbooks-skills`. Read applicable parent instructions before working here.

## Project Context

Read the README and inspect the package commands, source organization, and nearest existing implementation before making changes. Follow any shared workspace context and contracts referenced by the applicable parent instructions.

## Collaboration

Build with the existing architecture and conventions. Prefer focused changes with explicit ownership. Preserve unrelated local work and avoid speculative abstractions or features. Resolve material ambiguity before making dependent changes.

In the Playbooks workspace, follow the [workspace instructions](../AGENTS.md) and shared [development authority](../playbooks-harness/src/preferences/coding.md#development-authority). Keep credentials out of source, logs and reports.

## Validation

Run the project's applicable lint, type, build, and existing validation commands. Keep Playbooks platform checks in Auto. Report checks that could not run and prerequisites that are missing.

## Documentation and Working Notes

Keep the README focused on the project's purpose, prerequisites, setup, and essential usage and development commands. Keep agent contribution instructions here rather than turning the README into an application manual.

Keep plans, audits and handoffs in the conversation and preserve existing documentation.

Edit each installable package directly in `src/<skill-name>/`. Keep the entry point in `SKILL.md` and any local references in the same package. Verify that a specialist can be installed and used on its own. When contributing from the Playbooks workspace, read ../playbooks-harness/src/about/ and select contracts through ../playbooks-harness/src/resources.md. Check public claims against the documented API and the MCP client.
