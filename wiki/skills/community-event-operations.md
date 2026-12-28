---
type: skill
title: Community Event Operations Skill Suite
description: Operational agent skill suite and governance runtime managing AAIF chapter
  estates, Google Workspace assets, and multi-engine event synchronization.
resource: https://github.com/aaif/community-events/pull/54
tags:
- skills
- events
- operations
- plugins
- tooling
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:45:32.176285+00:00'
sources:
- id: evt-community-events-pr-54
  resource: https://github.com/aaif/community-events/pull/54
  author: rparundekar
  last_modified: '2026-10-01T02:01:13+00:00'
---

# Overview

The Community Event Operations Skill Suite is an automated operational runtime and collection of 23 modular skills that manage chapter provisioning, asset rebranding, event synchronization, and community communications for the Agentic AI Foundation.[^evt-community-events-pr-54] The suite implements client-neutral agent packaging compliant with Agent Plugins v1, enabling execution across diverse host environments while isolating declarative execution contracts from multi-step procedural workflows.[^evt-community-events-pr-54]

# Architecture / Specification

## Portable Packaging & Manifest Contracts

The skill suite utilizes a dual-manifest architecture anchored by a root `plugin.json` adhering to the Agent Plugins v1 specification alongside host-specific manifests.[^evt-community-events-pr-54]
- **Capability & Portability Declarations**: All 23 skills declare explicit `compatibility` constraints, with operational argument hints encapsulated within namespaced `metadata` blocks.[^evt-community-events-pr-54]
- **Path Neutrality**: Local skill directory paths are abstracted via `<skill-root>` placeholders rather than client-specific environment variables.[^evt-community-events-pr-54]
- **Contract & Procedure Separation**: Complex skills (including `aaif-sync`, `aaif-triage-intake`, `aaif-clean-data`, and `aaif-community-pulse`) maintain concise boundary contracts in `SKILL.md` while externalizing execution procedures into linked `WORKFLOW.md` files.[^evt-community-events-pr-54]

## Automated Validation and Reporting

The runtime enforces automated pre-commit and CI validation scripts, including `check_manifests.py`, `check_skill_portability.py`, and frontmatter schema linters.[^evt-community-events-pr-54] Synchronization reports feature bifurcated Drift and Synced panels with contextual alert glyphs to trace estate state against local tracker files.[^evt-community-events-pr-54]

# Lifecycle History

Initially built as a set of Claude-oriented automation skills, PR #54 ported all 23 skills to the vendor-neutral Agent Plugins v1 packaging format and introduced dedicated portability gates documented in `PORTABILITY.md`.[^evt-community-events-pr-54]

# References

- [Agent Plugins](../standards/agent-plugins.md)
- [Agent Plugin Portability Guidelines](../guidelines/agent-plugin-portability.md)
- [Agent Skills](../standards/agent-skills.md)

[^evt-community-events-pr-54]: https://github.com/aaif/community-events/pull/54
