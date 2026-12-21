---
type: skill
title: AAIF Working Group Monthly Report Generation Skill
description: Procedural agent skill compiling evidence-based monthly Technical Committee
  progress reports aligned with charter milestones, KPIs, and PR conventions.
resource: https://github.com/aaif/working-group-chairs/pull/1
tags:
- skill
- reporting
- governance
- working-groups
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:54:45.273618+00:00'
sources:
- id: evt-working-group-chairs-pr-1
  resource: https://github.com/aaif/working-group-chairs/pull/1
  author: 91pavan
  last_modified: '2026-10-12T09:43:40+00:00'
- id: evt-wg-observability-and-traceability-pr-62
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/62
  author: mr-lee
  last_modified: '2026-10-12T02:55:00+00:00'
---

# Overview
The `aaif-wg-monthly-report` skill is a reusable operational agent skill that automates the generation of evidence-based monthly progress reports for Agentic AI Foundation (AAIF) working groups [^evt-working-group-chairs-pr-1]. It synthesizes working group activities, aligns deliverables against charter objectives, highlights governance risks, and structures pull requests according to Technical Committee guidelines [^evt-working-group-chairs-pr-1, ^evt-wg-observability-and-traceability-pr-62].

# Architecture / Specification
### Core Responsibilities
The report generation skill performs structured analysis of monthly working group activity [^evt-working-group-chairs-pr-1]:
- **Charter Alignment**: Maps ongoing tasks, PRs, and issues against active charter objectives, milestones, and predefined KPIs [^evt-working-group-chairs-pr-1].
- **Commitment and Variance Tracking**: Assesses status against commitments made in preceding reporting cycles, identifying delays, scope shifts, or material risks [^evt-working-group-chairs-pr-1].
- **Governance Decision Surfacing**: Isolates items requiring formal Technical Committee review, approvals, or cross-working-group escalation [^evt-working-group-chairs-pr-1].
- **Template and Convention Preservation**: Respects individual working group repository reporting templates while enforcing Foundation-wide submission requirements [^evt-working-group-chairs-pr-1].

### Pull Request and Formatting Constraints
To ensure automated indexability by the Technical Committee:
- Formats pull request titles strictly as `[Report] <YYYY-MM>` [^evt-wg-observability-and-traceability-pr-62].
- Applies the mandatory `monthly-report` label [^evt-wg-observability-and-traceability-pr-62].
- Maintains case-sensitive file naming conventions within working group repositories [^evt-wg-observability-and-traceability-pr-62].

# References
- Guideline: [Working Group Reporting Template](../guidelines/working-group-reporting-template.md)
- Governance: [Technical Committee](../governance/technical-committee.md)

[^evt-wg-observability-and-traceability-pr-62]: https://github.com/aaif/wg-observability-and-traceability/pull/62
[^evt-working-group-chairs-pr-1]: https://github.com/aaif/working-group-chairs/pull/1
