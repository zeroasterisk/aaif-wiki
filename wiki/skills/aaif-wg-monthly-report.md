---
type: skill
title: Working Group Monthly Report Skill
description: Procedural agent skill compiling evidence-based monthly working group
  reports aligned with charter milestones, KPIs, and governance reviews.
resource: https://github.com/aaif/working-group-chairs/pull/1
tags:
- skills
- governance
- reporting
- technical-committee
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:21:34.332144+00:00'
sources:
- id: evt-working-group-chairs-pr-1
  resource: https://github.com/aaif/working-group-chairs/pull/1
  author: 91pavan
  last_modified: '2026-10-12T09:43:40+00:00'
---

# Overview
The `aaif-wg-monthly-report` agent skill automates the compilation of evidence-based monthly working group reports for submission to the `../governance/technical-committee.md` [^evt-working-group-chairs-pr-1]. It synthesizes operational progress while enforcing foundation reporting standards [^evt-working-group-chairs-pr-1].

# Architecture / Specification
The skill executes against working group repository artifacts to generate reports tailored for asynchronous governance review [^evt-working-group-chairs-pr-1]:
- **Charter Alignment**: Reconciles recent activities and commits against charter objectives, active milestones, declared KPIs, and prior period commitments [^evt-working-group-chairs-pr-1].
- **Variance and Risk Tracking**: Identifies and highlights material variances from roadmap timelines, emerging technical risks, and pending governance decisions requiring Technical Committee intervention [^evt-working-group-chairs-pr-1].
- **Repository Template Preservation**: Respects each working group's repository-specific reporting templates, headers, and metadata conventions while enforcing foundation-wide structure [^evt-working-group-chairs-pr-1].

Cross-references include `../governance/technical-committee.md` and `../guidelines/working-group-reporting-template.md`.

[^evt-working-group-chairs-pr-1]: https://github.com/aaif/working-group-chairs/pull/1
