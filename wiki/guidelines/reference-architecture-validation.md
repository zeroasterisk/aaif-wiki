---
type: guideline
title: Reference Architecture Validation Method
description: Standardized four-tier evaluation framework verifying reference architecture
  fit against documented use cases based strictly on operational job and boundary
  alignment.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
tags:
- guidelines
- reference-architecture
- validation
- workflows
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:25:07.414114+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
  author: Yaron Schneider
  last_modified: '2026-09-27T17:45:13-07:00'
---

# Overview

The AAIF Reference Architecture Validation Method is an evaluation procedure defined by the Workflows & Process Integration Working Group to verify that reference architectures accurately represent empirical production workflows[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]. The validation process strictly evaluates architectural fit—confirming identical job boundaries, control gates, and authority limits—while intentionally abstracting away runtime implementation details[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Architecture / Specification

The evaluation model assigns one of four explicit validation outcomes to an architecture when assessed against candidate catalog use cases[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]:

- **Validated**: The architecture directly mirrors the operational job and boundary constraints of the empirical source use case (for example, [`architectures/bounded-autonomous-remediation`](../architectures/bounded-autonomous-remediation.md))[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Partial**: The architecture satisfies the primary job framework but omits specific topological variations present in production environments, such as parallel subtask execution[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Candidate**: The architecture is conceptually complete but awaits empirical verification against one or more independent catalog entries (for example, [`architectures/single-agent-human-approval`](../architectures/single-agent-human-approval.md))[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **No Fit**: The architecture's boundaries or governance assumptions conflict with the problem framing of the evaluated use case[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

To prioritize engineering effort, catalog use cases are organized into three primary cohorts: human-approved operations, bounded autonomous remediation, and exception detection and escalation[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Lifecycle History

Defined in August 2026 by the Workflows & Process Integration Working Group to accompany the charter deliverable milestone, establishing clean architectural boundary checks decoupled from implementation code[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
