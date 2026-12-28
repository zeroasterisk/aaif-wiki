---
type: guideline
title: Reference Architecture Validation Guide
description: Evaluation methodology and four-outcome classification framework validating
  reference architectures against empirical agent use cases.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
tags:
- reference-architecture
- validation
- governance
- classification
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:39:24.245486+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
  author: Yaron Schneider
  last_modified: '2026-09-27T17:45:13-07:00'
---

# Overview

The Reference Architecture Validation Guide defines the operational methodology used by the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) to assess whether a proposed reference architecture accurately satisfies real-world agent operational requirements[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]. The framework isolates architectural fit—verifying matching job responsibilities and boundary controls—from underlying runtime implementation details[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Architecture / Specification

Validation evaluations assess reference architecture models against documented use cases from the working group's catalog using a four-outcome classification scale[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]:

- **Validated**: The reference architecture matches the target job boundaries and control topologies, supported by a directly verified production use case (e.g., [bounded-autonomous-remediation](../architectures/bounded-autonomous-remediation.md))[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Partial**: The architecture matches core aspects of the target job but lacks defined topologies for critical variants (such as parallel execution loops)[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Candidate**: The pattern structurally addresses the operational scenario but awaits validation against additional distinct use case inventory entries (e.g., [single-agent-human-approval](../architectures/single-agent-human-approval.md))[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **No Fit**: The operational requirements, state transitions, or trust boundaries diverge significantly from the architectural model[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Lifecycle History

Formally defined in August 2026 by the Reference Architectures workstream to structure validation tracking for initial reference deliverables and prioritize future candidate architectures[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
