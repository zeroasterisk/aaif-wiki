---
type: guideline
title: Agent Plugin Portability Guidelines
description: Architectural guidelines ensuring agent plugins and skills execute reliably
  across host environments like Claude Code, Codex, and Cursor through capability
  abstractions and portable manifests.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/PORTABILITY.md
tags:
- plugins
- skills
- portability
- standards
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:11:36.127759+00:00'
sources:
- id: evt-community-events-file-57c4a0921db3-7bd7bd69
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/PORTABILITY.md
  author: Rahul Parundekar
  last_modified: '2026-09-30T18:54:05-07:00'
- id: evt-community-events-file-63a9c44a44ac-37822210
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/.pre-commit-config.yaml
  author: Rahul Parundekar
  last_modified: '2026-09-30T18:54:05-07:00'
- id: evt-community-events-pr-54
  resource: https://github.com/aaif/community-events/pull/54
  author: rparundekar
  last_modified: '2026-10-01T02:01:13+00:00'
---

# Overview
The AAIF agent plugin portability guidelines define structural constraints, manifest packaging conventions, and runtime capability abstractions enabling agent plugins and skills to execute predictably across diverse host environments such as Claude Code, Codex, and Cursor.[^evt-community-events-file-57c4a0921db3-7bd7bd69] By standardizing root manifests, relative path resolution, and vendor-neutral capability descriptions, plugins prevent lock-in to proprietary agent runtime tooling.[^evt-community-events-pr-54]

These standards are maintained in coordination with the [Agent Plugins Specification](../standards/agent-plugins.md) and [Agent Skills Specification](../standards/agent-skills.md), establishing strict boundaries between portable declarative contracts and host-specific operational interfaces.[^evt-community-events-file-57c4a0921db3-7bd7bd69]

# Architecture / Specification
Portable plugin packaging adheres to a dual-manifest hierarchy where the root `plugin.json` provides the canonical specification conformant with Agent Plugins v1, while client-specific directories (such as `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`) are maintained exclusively when required for platform marketplace integration or compatibility overlays.[^evt-community-events-file-57c4a0921db3-7bd7bd69]

### Capability Abstraction Model
Portable skills avoid referencing client-proprietary tool functions directly, instead specifying agent requirements in terms of universal capability primitives:[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- **Read bundled files**: Access bundled workflows, references, or static assets relative to `<skill-root>`; agents halt and report if a target is missing.[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- **Run Python and subprocesses**: Execute deterministic helper scripts rather than attempting ad-hoc reimplementations in prompts.[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- **Read web pages**: Retrieve external documentation, APIs, or public metadata; missing network access prompts for manual checklist workflows.[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- **Show local files**: Present generated HTML, images, or documents by returning file paths for operator inspection.[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- **Request user approval**: Halt execution before crossing documented write or notification gates until explicit approval is granted.[^evt-community-events-file-57c4a0921db3-7bd7bd69]

### Path and Argument Conventions
1. **Skill Root Placeholder**: Skills must reference local paths relative to the directory containing `SKILL.md` using the `<skill-root>` token, which the agent resolves at runtime, rather than proprietary environment variables like `${CLAUDE_SKILL_DIR}`.[^evt-community-events-file-57c4a0921db3-7bd7bd69][^evt-community-events-pr-54]
2. **Metadata Namespacing**: Non-standard arguments or client hints (such as Claude autocomplete `argument-hint`) must reside under namespaced `metadata` fields in `SKILL.md` frontmatter so portable parsers can ignore them without failing validation.[^evt-community-events-file-57c4a0921db3-7bd7bd69][^evt-community-events-pr-54]
3. **Workflow Separation**: Complex operational procedures should be extracted from `SKILL.md` into sibling `WORKFLOW.md` files, preserving a concise execution contract in frontmatter and L0 guidance.[^evt-community-events-pr-54]

### Authorization and Boundary Invariants
Portable skills must enforce deterministic authorization invariants independent of client capabilities:[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- Workflows are read-only and plan-by-default unless an explicit mutation flag (`--write`, `--apply`, or `--create`) is passed following human review.[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- Human attestation flags (such as `--i-have-approval`) must never be synthesized autonomously by the agent.[^evt-community-events-file-57c4a0921db3-7bd7bd69]
- Sensitive secrets must never appear on command-line arguments (`argv`), tracked configuration, or reports, and must be sourced exclusively from environment variables or keychains.[^evt-community-events-file-57c4a0921db3-7bd7bd69][^evt-community-events-file-63a9c44a44ac-37822210]

[^evt-community-events-file-57c4a0921db3-7bd7bd69]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/PORTABILITY.md
[^evt-community-events-file-63a9c44a44ac-37822210]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/.pre-commit-config.yaml
[^evt-community-events-pr-54]: https://github.com/aaif/community-events/pull/54
