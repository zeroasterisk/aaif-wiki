---
type: guideline
title: Taxonomy Contribution Guide
description: Operational contribution workflow, approval rules, schema validation,
  and relational attributes governing the AAIF unified terminology catalog.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/119
tags:
- guideline
- taxonomy
- governance
- schema
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:25:09.013546+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-119
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/119
  author: julianna-ciq
  last_modified: '2026-12-21T16:58:11+00:00'
---

# Overview
The Taxonomy Contribution Guide defines the authoring standards, schema constraints, validation rules, and lifecycle procedures for submitting terms to the Agentic AI Foundation taxonomy catalog.[^evt-ws-taxonomy-landscape-pr-119] Maintained by the Taxonomy and Landscape workstream (../working-groups/taxonomy-and-landscape.md), the guide ensures consistent conceptual categorization across Foundation deliverables.[^evt-ws-taxonomy-landscape-pr-119]

# Architecture / Specification
Taxonomy submissions are validated against a formal JSON schema enforced via automated repository checks. Key metadata requirements include unique term identifiers, unambiguous definitions, authoritative domain classifications, and relational cross-references.[^evt-ws-taxonomy-landscape-pr-119]

### Relational Attributes
In addition to hierarchical mappings (`broader`, `narrower`) and related associations (`related`), the schema supports contrast definitions via the `contrastsWith` field:[^evt-ws-taxonomy-landscape-pr-119]
- **String Array Notation**: Declares simple polar or contrasting terms without narrative qualifiers.[^evt-ws-taxonomy-landscape-pr-119]
- **Object Array Notation**: Encodes structured contrast pairs containing both the target `term` identifier and an explicit `contrastDescription` detailing subtle semantic boundaries, such as distinguishing required operational intervention in Human-in-the-Loop from optional oversight in Human-on-the-Loop.[^evt-ws-taxonomy-landscape-pr-119]

# Lifecycle History
In late 2026, PR #119 introduced the enhanced `contrastsWith` union schema and viewer integration to clarify opposing terms and easily conflated concepts across working group boundaries.[^evt-ws-taxonomy-landscape-pr-119]

# References
- [WS Taxonomy Landscape PR #119: Define contrastsWith](https://github.com/aaif/ws-taxonomy-landscape/pull/119)

[^evt-ws-taxonomy-landscape-pr-119]: https://github.com/aaif/ws-taxonomy-landscape/pull/119
