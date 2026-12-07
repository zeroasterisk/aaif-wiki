---
type: working-group
title: Taxonomy and Landscape Workstream
description: Horizontal AAIF workstream curating shared agentic AI terminology, classification
  schemas, and ecosystem landscape mappings across all technical working groups.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
tags:
- working-group
- taxonomy
- landscape
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:45:45.622050+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-ef915dca0e43-10e94c95
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-23.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-30.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-pr-110
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/110
  author: galesky-a
  last_modified: '2026-12-01T19:52:19+00:00'
---

# Overview

The Taxonomy and Landscape Workstream is a cross-cutting AAIF initiative establishing shared vocabularies, standardized conceptual boundaries, and ecosystem landscapes across the Foundation [^evt-ws-taxonomy-landscape-pr-110]. The workstream reconciles domain-specific terms across all technical working groups, maintaining canonical JSON terminology definitions and reference web interfaces [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a][^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3].

# Architecture / Specification

The workstream operates structured intake and editorial pipelines governing agentic terminology [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a][^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]:

- **Meeting-First Intake**: Requires terms to be introduced and debated in workstream sessions prior to opening or merging pull requests [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a].
- **Culling and Domain Retention**: Terms evaluated as standard English or established non-agentic computer science concepts are culled from universal taxonomy, with domain-specific terms preserved in dedicated working group files such as `WG-IDT` [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a][^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642].
- **Tooling Infrastructure**: Integrates browser-based taxonomy explorers and single-term pull request generators directly into repository assets [^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a].
- **Reviewer Governance**: Enforces multi-reviewer assignment and requires comment acknowledgment before pull requests merge [^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642].

# Lifecycle History

In late 2026, the workstream completed full triage of its backlog spreadsheet terms and consolidated its catalog format onto JSON [^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3][^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]. In PR #110, the group published the AAIF Agentic AI Taxonomy 2026 Release (v0.1), capturing 59 accepted terms across universal and working group domains [^evt-ws-taxonomy-landscape-pr-110].

# References

- [ws-taxonomy-landscape Repository](https://github.com/aaif/ws-taxonomy-landscape)
- [AAIF Agentic AI Taxonomy 2026 Release (v0.1)](https://github.com/aaif/ws-taxonomy-landscape/pull/110)

[^evt-ws-taxonomy-landscape-file-53731cf2d2ba-9b1c5ae3]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-19.md
[^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-30.md
[^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
[^evt-ws-taxonomy-landscape-pr-110]: https://github.com/aaif/ws-taxonomy-landscape/pull/110
