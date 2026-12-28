---
type: guideline
title: Agent Plugin Portability Guidelines
description: Architectural guidelines ensuring agent plugins and skills execute reliably
  across both source checkouts and unversioned engine installations without environment
  dependencies.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/AGENTS.md
tags:
- guidelines
- agent-plugins
- portability
- security
- tooling
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:07:29.881334+00:00'
sources:
- id: evt-community-events-file-a54ff182c7e8-b01e6de9
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/AGENTS.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:34:13-08:00'
---

# Overview
Agent plugins and procedural skills must execute consistently across heterogeneous runtime harnesses without assuming access to a local git checkout, fixed working directory, or interactive shell environment [^evt-community-events-file-a54ff182c7e8-b01e6de9]. These guidelines establish packaging standards, secret discovery cascades, and path resolution rules verified by automated conformance checks [^evt-community-events-file-a54ff182c7e8-b01e6de9].

Related packaging standards are defined under [agent-plugins](../standards/agent-plugins.md) and [agent-skills](../standards/agent-skills.md).

# Architecture / Specification

## Installation Topology Differences
Agent execution engines diverge significantly in how plugins are deployed [^evt-community-events-file-a54ff182c7e8-b01e6de9]:
- **Git Clone Harnesses**: Engines like Goose provision skills via a direct git clone, providing access to repository metadata, history, and root markers [^evt-community-events-file-a54ff182c7e8-b01e6de9].
- **Unversioned Directory Harnesses**: Engines like Claude Desktop install decoupled filesystem snapshots stripped of `.git` metadata, stored in version-isolated folders, and executed from arbitrary working directories without preconfigured shell profiles [^evt-community-events-file-a54ff182c7e8-b01e6de9].

## Portability Invariants
To ensure multi-engine compatibility, plugins must comply with strict operational rules enforced by automated linters such as `check_skill_portability.py` [^evt-community-events-file-a54ff182c7e8-b01e6de9]:
- **Relative Path Anchoring**: Skills must invoke executable scripts via `<skill-root>` placeholders resolved dynamically from `SKILL.md` rather than assuming fixed repository-relative paths like `skills/<name>/...` [^evt-community-events-file-a54ff182c7e8-b01e6de9].
- **Secret Resolution Hierarchy**: Plugins must not rely solely on process environment variables. Secret lookup should cascade systematically across process environment variables, repository-root configuration files (`.env`), and host credential managers (such as the macOS keychain) to ensure reachability in headless desktop runner sessions [^evt-community-events-file-a54ff182c7e8-b01e6de9].
- **Isolated Working Directories**: Skills must avoid polluting the operator's current working directory with scratch files, backups, or audit logs. Temporary state must be routed through centralized data directories or ephemeral system scratchpaths (`mktemp -d`) [^evt-community-events-file-a54ff182c7e8-b01e6de9].
- **PII Quarantine**: Public repositories containing skills must enforce strict data boundaries preventing real personally identifiable information (PII) from being committed in test fixtures, docstrings, or live trace outputs [^evt-community-events-file-a54ff182c7e8-b01e6de9].

[^evt-community-events-file-a54ff182c7e8-b01e6de9]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/AGENTS.md
