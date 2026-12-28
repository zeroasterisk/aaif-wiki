---
type: guideline
title: Governance, Risk, and Regulatory Deliverable Template
description: Standardized document structure, metadata schema, and section requirements
  governing deliverables produced by the Governance, Risk, and Regulatory Working
  Group.
resource: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/_TEMPLATE-deliverable.md
tags:
- governance
- templates
- grra
- deliverables
- standards
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:22:33.486151+00:00'
sources:
- id: evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0
  resource: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/_TEMPLATE-deliverable.md
  author: Sriram Natarajan
  last_modified: '2026-12-14T05:10:09+00:00'
---

# Overview
The Governance, Risk, and Regulatory Deliverable Template establishes the standardized document architecture, metadata schema, and editorial constraints for all formal deliverables published by the Governance, Risk, and Regulatory Working Group [^evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0]. Designed to bridge legal, compliance, GRC, and platform engineering domains, the template ensures consistency across normative specifications, informational guidance, and working reports while maintaining strict neutrality per Foundation policies [^evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0].

All deliverables authored under this template must release under the Creative Commons Attribution 4.0 International (CC-BY-4.0) license and disclaim commercial endorsements and formal legal advice [^evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0].

# Architecture / Specification

## Frontmatter Schema
Deliverables must begin with a standardized YAML frontmatter block declaring routing, lifecycle stage, authorship, and review parameters [^evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0]:

- `status`: Lifecycle maturity state, restricted to `draft`, `incubating`, `final`, or `moved`.
- `route`: Document classification, indicating `specification`, `guidance`, `report`, or `working-document`.
- `version`: Semantic version string (e.g., `0.1`).
- `editors`: List of lead authors with their organizational affiliations.
- `working_group`: Working group slug, specifically `governance-risk-and-regulatory`.
- `last_updated`: ISO-formatted date string (`YYYY-MM-DD`).
- `description`: Single-sentence summary intended for deliverable indexing.
- `endorsement`: Official working group endorsement status statement.
- `feedback`: Issue tracker URL for technical and editorial feedback.
- `incubation_started`: ISO date string marking incubation commencement (required for incubating specifications).
- `next_review`: ISO date string targeting subsequent lifecycle evaluation (required for incubating specifications).

## Document Structure and Required Headings
Deliverables follow an ATX heading structure organized into five mandatory sections [^evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0]:

1. **Leads / Editors and Contributors**: Tabular rosters recording author names and institutional affiliations.
2. **Purpose & Scope**: A concise 2–4 sentence definition specifying the target audience (legal, compliance, GRC, platform engineering), addressable operational problems, and explicit non-goals (e.g., exclusion of legal advice and vendor endorsements).
3. **Summary**: Executive synthesis of key findings, technical specifications, or compliance controls.
4. **Core Content**: Modular narrative and technical analysis using `##` and `###` headings. Authors must explicitly distinguish between **mandatory statutory obligations** (citing specific legal jurisdictions and regulatory instruments) and **recommended technical and operational practices**.
5. **References & Related AAIF Workstreams**: Cross-references linking related working group deliverables, external compliance standards (such as NIST AI RMF, ISO/IEC 42001, and the EU AI Act), and foundational technical workstreams across the [Governance, Risk, and Regulatory Working Group](../working-groups/governance-risk-and-regulatory.md).

# Lifecycle History
The deliverable template was formalized in repository file `deliverables/_TEMPLATE-deliverable.md` as the authoritative baseline for Phase 2 working group reports and guidance deliverables [^evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0].

# References
- [Governance, Risk, and Regulatory Working Group](../working-groups/governance-risk-and-regulatory.md)
- [Working Group Lifecycle Policy](../policies/working-group-lifecycle-policy.md)
- [Governance Deliverable Template Repository File](https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/_TEMPLATE-deliverable.md)

[^evt-wg-governance-risk-and-regulatory-file-1c3f5a7b8382-a5179ca0]: https://github.com/aaif/wg-governance-risk-and-regulatory/blob/c7aac13b595ac96de3bf860862868ab560f2c3a5/deliverables/_TEMPLATE-deliverable.md
