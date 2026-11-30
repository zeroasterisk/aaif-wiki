---
type: guideline
title: Agent Plugin Portability
description: Guidelines and architectural constraints ensuring agent plugins and skills
  execute reliably across git checkouts and installed desktop runtimes.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
tags:
- guidelines
- plugins
- runtimes
- portability
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:21:10.229109+00:00'
sources:
- id: evt-community-events-file-a54ff182c7e8-2d5d5bf6
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:48:58-07:00'
- id: evt-community-events-pr-60
  resource: https://github.com/aaif/community-events/pull/60
  author: rparundekar
  last_modified: '2026-10-11T15:58:20+00:00'
---

# Overview
The Agent Plugin Portability guideline establishes architectural constraints, file-system conventions, and secret-resolution hierarchies required for agent skills to operate interchangeably within git checkouts and installed desktop agent harnesses, such as Goose and Claude Desktop[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60].

# Architecture / Specification
Installed agent plugins differ fundamentally from developer checkouts: Goose instantiates plugins via git clones, while Claude Desktop installs `.git`-less directory snapshots per version without inherited shell environment variables[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60]. Portability requires adherence to four core design rules:

- **Relative Skill Root Resolution**: Skills must reference scripts and bundled tools using a dynamic `<skill-root>` placeholder rather than repository-relative paths (e.g., `skills/<name>/...`) or `PYTHONPATH` modifications[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60]. Automated CI linters (`check_skill_portability.py`) enforce this rule across skill manifests[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60].
- **Multi-Tier Secret Resolution**: Engines must resolve secrets through an ordered, fall-through sequence: active process environment variables, repository-root `.env` files, and operating system secret stores (such as the macOS keychain)[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60]. This allows desktop harnesses running without a shell environment to securely obtain credentials[^evt-community-events-file-a54ff182c7e8-2d5d5bf6].
- **Working Directory Isolation**: Agent engines must never default persistent or intermediate writes to the current working directory (`cwd`), which often maps to an operator's personal or cloud-synced directory[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60]. Writes must resolve through a dedicated data directory manager (e.g., the repo root in checkouts or `~/Library/Application Support/AAIF` in installed plugins), while temporary scratch files reside in secure ephemeral directories (`mktemp -d`)[^evt-community-events-file-a54ff182c7e8-2d5d5bf6][^evt-community-events-pr-60].
- **Git Independence**: Operations and synchronization scripts must not depend on `.git` directory presence, ensuring execution resilience within stripped plugin caches[^evt-community-events-pr-60].

# Lifecycle History
Formulated and implemented within `aaif/community-events` following cross-harness compatibility testing and self-review findings merged in PR #60[^evt-community-events-pr-60].

# References
- `AGENTS.md`
- `scripts/check_skill_portability.py`
- `../standards/agent-plugins.md`
- `../skills/aaif-check-setup.md`

[^evt-community-events-file-a54ff182c7e8-2d5d5bf6]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/AGENTS.md
[^evt-community-events-pr-60]: https://github.com/aaif/community-events/pull/60
