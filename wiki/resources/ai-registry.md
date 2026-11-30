---
type: resource
title: ai-registry
description: Open specification and client for interoperable AI artifact registries
  managing versioning, lifecycle metadata, and harness synchronization.
resource: https://github.com/aaif/project-proposals/issues/75
tags:
- registry
- specification
- agent-skills
- distribution
- interoperability
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:40:39.255608+00:00'
sources:
- id: evt-project-proposals-issue-75
  resource: https://github.com/aaif/project-proposals/issues/75
  author: benhuds
  last_modified: '2026-11-27T07:25:25+00:00'
---

# Overview
`ai-registry` is an open specification and client application (`aireg`) establishing standardized, interoperable registry architectures for AI artifacts such as Agent Skills, AGENTS.md, and MCP configurations [^evt-project-proposals-issue-75]. Developed at Atlan and open-sourced under the Apache-2.0 license, the project addresses registry fragmentation across vendor silos, coding agents, and cloud platforms [^evt-project-proposals-issue-75].

# Architecture / Specification
The specification establishes an open layout model inspired by Apache Iceberg, decoupling artifact storage and registry management from individual agent harnesses [^evt-project-proposals-issue-75]:
- **Metadata and Lifecycle Layer**: Wraps raw artifact definitions (such as `SKILL.md`) with standardized metadata tracking semantic versions, approval states, and deprecation notices without mutating underlying formats [^evt-project-proposals-issue-75].
- **`aireg` Sync Client**: Open-source client capable of detecting local coding harnesses (such as Claude Code, Codex, and Cursor) and keeping shared artifacts synchronized across local workstations and developer teams [^evt-project-proposals-issue-75].
- **Ecosystem Relationship**: Sits directly above context packaging standards such as [Agent Skills](../standards/agent-skills.md) and [Agent Plugins](../standards/agent-plugins.md), providing a shared registry blueprint for clients and storage systems [^evt-project-proposals-issue-75].

# Lifecycle History
`ai-registry` was submitted in November 2026 as an AAIF Sandbox project proposal to provide a neutral, open standard for AI artifact distribution and lifecycle tracking [^evt-project-proposals-issue-75].

[^evt-project-proposals-issue-75]: https://github.com/aaif/project-proposals/issues/75
