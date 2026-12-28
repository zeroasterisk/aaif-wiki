---
type: working-group
title: Workflows and Process Integration Working Group
description: Technical working group standardizing agentic workflow abstractions,
  reference architectures, execution shapes, and human-in-the-loop governance patterns.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
tags:
- working-group
- workflows
- reference-architecture
- patterns
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:08:01.372265+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
  author: Yaron Schneider
  last_modified: '2026-11-05T08:38:51-08:00'
---

# Overview
The Workflows and Process Integration Working Group defines shared agentic workflow abstractions, execution profiles, reference architectures, and enterprise integration patterns for autonomous and human-in-the-loop systems[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. Co-chaired by Yaron Schneider (Diagrid) and Adam Seligman (Workato), the group develops composable building blocks that separate probabilistic model planning from deterministic execution controls[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

# Deliverables and Architecture Roadmap
The working group produces core reference architectures, empirical use-case classifications, and foundational workflow taxonomy:
- **Reference Architectures:** The group ratified [Single-Agent Process with Human Approval](../architectures/single-agent-human-approval.md) by unanimous vote at the September 17, 2026 plenary, establishing the foundational proposal-execution split pattern[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. The [Bounded Autonomous Remediation](../architectures/bounded-autonomous-remediation.md) architecture merged along with formal validation records evaluating deployment boundaries against blast radius and reversibility[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].
- **Critical Use Cases Inventory:** An observational catalog covering 88 enterprise deployments across 15 industry verticals[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. To avoid confusing empirical observations with normative reference patterns, observed structures are formally classified as workflow "shapes" rather than prescriptive patterns[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].
- **Taxonomy Alignment:** The working group collaborates with the [Taxonomy and Landscape Workstream](../working-groups/taxonomy-and-landscape.md), standardizing [activity](../taxonomy/activity.md) as the bounded workflow subunit while using "business task" as the provisional term for incoming business-level requests[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
