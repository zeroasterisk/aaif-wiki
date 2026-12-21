---
type: guideline
title: Governance Deliverable Template and Management Guidelines
description: Standardized document structure, frontmatter schema, lifecycle transitions,
  and editorial rules governing working group policy and regulatory deliverables.
resource: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/AGENTS.md
tags:
- governance
- templates
- specifications
- guidelines
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:22:43.408732+00:00'
sources:
- id: evt-wg-governance-risk-and-regulatory-file-7a84413abf98-0f2cd100
  resource: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/AGENTS.md
  author: Sriram Natarajan
  last_modified: '2026-12-19T20:46:56+00:00'
- id: evt-wg-governance-risk-and-regulatory-file-a9e41c531556-ee29e470
  resource: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/README.md
  author: Sriram Natarajan
  last_modified: '2026-12-19T20:46:56+00:00'
---

# Overview

The Governance Deliverable Template and Management Guidelines standardize document metadata, file lifecycle conventions, and authoring rules for deliverables produced by foundation workstreams such as the Governance, Risk & Regulatory Alignment Working Group (GRRA WG) [^evt-wg-governance-risk-and-regulatory-file-7a84413abf98-0f2cd100].

# Architecture / Specification

### Document Frontmatter and Structure
Deliverables must define standard YAML frontmatter fields including `status`, `route`, `version`, `editors`, `working_group`, `last_updated`, `description`, `endorsement`, and `feedback` [^evt-wg-governance-risk-and-regulatory-file-7a84413abf98-0f2cd100].

### Lifecycle States and Naming Conventions
Working group deliverables follow four discrete stages [^evt-wg-governance-risk-and-regulatory-file-7a84413abf98-0f2cd100]:
1. **Draft (`draft`)**: File names retain a `DRAFT-` prefix (e.g., `DRAFT-legal-context-schema.md`). Used for active work under review.
2. **Incubating (`incubating`)**: Pre-final specifications establishing multi-organizational implementation traction, retaining the `DRAFT-` filename prefix.
3. **Final (`final`)**: Formal deliverable approved through recorded working group consensus or Chair sign-off; the `DRAFT-` prefix is stripped and an explicit approval note is inserted.
4. **Moved (`moved`)**: Relocated or handed off to another workstream; the original filename is retained as a pointer redirect.

### Editorial Standards
Deliverables must maintain strict separation between statutory obligations and voluntary recommendations: binding legal requirements must cite the precise statute, whereas RFC 2119 keywords (`MUST`, `SHALL`, `SHOULD`) are restricted strictly to normative technical requirements [^evt-wg-governance-risk-and-regulatory-file-7a84413abf98-0f2cd100].

# References

- [`working-groups/governance-risk-and-regulatory`](../working-groups/governance-risk-and-regulatory.md)

[^evt-wg-governance-risk-and-regulatory-file-7a84413abf98-0f2cd100]: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/AGENTS.md
