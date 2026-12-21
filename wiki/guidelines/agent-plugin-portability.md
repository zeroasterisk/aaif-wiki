---
type: guideline
title: Agent Plugin Portability Guidelines
description: Architectural guidelines ensuring agent plugins and skills execute reliably
  across host environments, file structures, and credential stores.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/MAINTAINING.md
tags:
- guidelines
- plugins
- skills
- portability
- runtime
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:54:02.215910+00:00'
sources:
- id: evt-community-events-file-953dd2e86174-aa074a1c
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/MAINTAINING.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-file-a54ff182c7e8-2d5d5bf6
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
---

# Overview
Agent Plugin Portability Guidelines define implementation conventions required for agent plugins and skills to run consistently across heterogeneous host runtimes such as [Goose](../resources/goose.md), Claude Desktop, Claude Code, and developer IDEs[^evt-community-events-file-953dd2e86174-aa074a1c]. Discrepancies between source checkouts and package installations require defensive filesystem pathing, persistent storage routing, and multi-tier credential lookup[^evt-community-events-file-a54ff182c7e8-2d5d5bf6].

# Architecture / Specification

## Checkout vs. Installed Plugin Topology
Host environments package and execute plugins differently[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]:
- **Cloned Runtimes**: Tools like Goose maintain a git checkout of the plugin repository[^evt-community-events-file-a54ff182c7e8-2d5d5bf6].
- **Copied Snapshot Runtimes**: Desktop harnesses (such as Claude Desktop) unpack an isolated directory snapshot per plugin version without `.git` metadata[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]. New plugin updates replace this directory entirely, orphaning any state stored inside it[^evt-community-events-file-953dd2e86174-aa074a1c].
- **Execution Working Directory**: Harness sessions execute commands from arbitrary working directories without propagating login shell environment variables[^evt-community-events-file-a54ff182c7e8-2d5d5bf6].

## Portable Path Resolution
- **Skill Root Parameterization**: Script invocations within skill definitions (`SKILL.md`) must reference scripts using the dynamic `<skill-root>` token rather than relative paths from the repository root[^evt-community-events-file-a54ff182c7e8-2d5d5bf6].
- **Data Directory Isolation**: Plugins must not default output writes to the current working directory[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]. Shared and persistent state must write to standard OS user application directories (e.g. `~/Library/Application Support/<app>` on macOS or `$XDG_DATA_HOME` on Linux), overrideable by an absolute path environment variable[^evt-community-events-file-953dd2e86174-aa074a1c].
- **Scratch Files**: Ephemeral intermediate files must use isolated temporary directories (such as `mktemp -d`) rather than the workspace root[^evt-community-events-file-a54ff182c7e8-2d5d5bf6].

## Credential Resolution Fallbacks
Because non-shell desktop harnesses do not inherit shell environment variables, plugins requiring API keys or tokens should implement hierarchical secret resolution[^evt-community-events-file-953dd2e86174-aa074a1c][^evt-community-events-file-a54ff182c7e8-2d5d5bf6]:
1. Active process environment variables.
2. Local `.env` file at the repository root (if operating in a development checkout).
3. Host OS secret stores, such as the macOS Keychain or platform secret services[^evt-community-events-file-953dd2e86174-aa074a1c][^evt-community-events-file-a54ff182c7e8-2d5d5bf6].

# References
- [Agent Plugins Standard](../standards/agent-plugins.md)
- [Agent Skills Standard](../standards/agent-skills.md)
- [Community Event Operations](../skills/community-event-operations.md)

[^evt-community-events-file-953dd2e86174-aa074a1c]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/MAINTAINING.md
[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
