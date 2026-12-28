---
type: taxonomy
title: Workflow
description: A structured composition of activities executed with a defined goal,
  coordinated lifecycle logic, and operational boundary controls.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
tags:
- taxonomy
- workflow
- composition
- orchestration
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

A workflow is a structured composition of one or more [activities](../taxonomy/activity.md) organized to achieve a specific goal through explicit coordination logic and operational boundaries[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]. Formally voted into the Phase One Core Terms by the [Workflows and Process Integration Working Group](../working-groups/workflows-and-process-integration.md) in August 2026, the definition resolves earlier circularity concerns by defining workflows entirely in terms of pre-defined activities[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Architecture / Specification

In the AAIF workflow taxonomy, a workflow is characterized by:

- **Activity Composition**: Composed strictly of bounded [activities](../taxonomy/activity.md), each carrying explicit inputs, outputs, and execution roles[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Lifecycle Coordination**: Replaces generic execution engines with explicit lifecycle management, tracking progression through state transitions, escalation limits, and completion states[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].
- **Boundary Separation**: Excludes embedded policy gate, compliance check, or evaluation nomenclature, which belong to the domains of Security, Observability, and Accuracy & Reliability[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

# Lifecycle History

Approved at the August 2026 plenary as part of WG Workflows & Process Integration's first delivered asset, marking the formal resolution of the circular dependency between workflow and activity concepts[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7].

[^evt-wg-workflows-and-process-integration-file-922f59c26329-f75096f7]: https://github.com/aaif/wg-workflows-and-process-integration/blob/3b4d645499620b10b313297e7f365148fa6d0ee1/reporting/2026-08-report.md
