---
type: working-group
title: Taxonomy and Landscape Workstream
description: Cross-cutting AAIF workstream establishing shared agentic vocabulary,
  term triage criteria, and landscape classifications across all foundation working
  groups.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-30.md
tags:
- governance
- taxonomy
- landscape
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:16:43.225986+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-30.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
  author: Junjie Bu
  last_modified: '2026-12-01T10:57:10-08:00'
- id: evt-ws-taxonomy-landscape-pr-110
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/110
  author: galesky-a
  last_modified: '2026-12-01T19:52:19+00:00'
---

# Overview
The Taxonomy and Landscape Workstream is a cross-cutting Agentic AI Foundation initiative standardizing agentic AI terminology, term evaluation rubrics, and technology landscape taxonomies across all seven technical working groups.[^evt-ws-taxonomy-landscape-pr-110] The workstream maintains the authoritative glossary of ratified and pending terms, establishing consistent semantic boundaries for concepts such as witness scopes, operational conformance, and runtime boundaries.[^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]

# Architecture / Specification
The workstream operates through a consensus-driven review pipeline enforcing explicit term triage criteria and multi-reviewer consensus.[^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a] Proposals must be presented live during working group sessions before being eligible for formal review in the repository.[^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]

## Triage and Term Classification
Candidate terms undergo triage against criteria distinguishing novel agentic concepts from standard software engineering or dictionary terminology:
- **Universal vs. Domain-Specific**: Universal terms apply across all agentic architectures, whereas domain-specific terms are organized into dedicated working-group taxonomy files (e.g., `WG-IDT` for [Identity and Trust](../working-groups/identity-and-trust.md)).[^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]
- **Culled Concepts**: Self-defining phrases and standard English terms are culled from the master vocabulary; recent culled terms include `constraints` (covered by [guardrail](../taxonomy/guardrail.md)), `end user`, `role`, and `multi-agent system`.[^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]
- **Review Workflow**: Pull requests require at least two reviewer approvals; repository practices mandate addressing and acknowledging open review comments before merging.[^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]

## 2026 Taxonomy Release
The workstream authored the AAIF Agentic AI Taxonomy 2026 Release (v0.1), capturing 59 accepted terms (53 ratified, 6 pending) to serve as a unified reference baseline across the foundation.[^evt-ws-taxonomy-landscape-pr-110]

# Lifecycle History
In October 2026, the workstream integrated the web-based [Taxonomy Explorer](../resources/taxonomy-explorer.md) directly into the repository and completed initial triage of [Observability and Traceability](../working-groups/observability-and-traceability.md) terms, ratifying [witness scope](../taxonomy/witness-scope.md), [emission conformant](../taxonomy/emission-conformant.md), and [operationally conformant](../taxonomy/operationally-conformant.md), while deprecating [self-reported](../taxonomy/self-reported.md).[^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a] By late November 2026, the workstream cleared 100% of its initial spreadsheet debate backlog, established the first working-group-specific export file (`WG-IDT`), and prepared transition into the landscape cataloging phase.[^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]

# References
- [Taxonomy Contribution Guide](../guidelines/taxonomy-contribution-guide.md)
- [Taxonomy Landscape Meeting Notes](../guidelines/taxonomy-landscape-meeting-notes.md)
- [Taxonomy Explorer](../resources/taxonomy-explorer.md)

[^evt-ws-taxonomy-landscape-file-a2a240eb72d3-5dff9642]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-11-30.md
[^evt-ws-taxonomy-landscape-file-ef681ca7158b-01adc16a]: https://github.com/aaif/ws-taxonomy-landscape/blob/f01fbfa3c779725da1a4df5e61adb89579b32fe2/meeting-notes/2026-10-05.md
[^evt-ws-taxonomy-landscape-pr-110]: https://github.com/aaif/ws-taxonomy-landscape/pull/110
