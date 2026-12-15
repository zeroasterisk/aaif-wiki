---
type: working-group
title: Workflows and Process Integration Working Group
description: Technical working group defining vendor-neutral workflow orchestration
  models, execution profiles, patterns, and reference architectures for AI agent operations.
resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
tags:
- working-groups
- workflows
- governance
- architecture
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:54:28.807039+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e
  resource: https://github.com/aaif/wg-workflows-and-process-integration/blob/774d4e09283835b4b0b5062ad389dc8dc48752b9/reporting/2026-09-report.md
  author: Yaron Schneider
  last_modified: '2026-11-05T08:38:51-08:00'
---

# Overview

The Workflows and Process Integration Working Group (WG Workflows & Process Integration) is an AAIF body chaired by Yaron Schneider (Diagrid) and Adam Seligman (Workato)[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. The working group establishes vendor-neutral standards, architectural patterns, and job-oriented reference architectures governing how agentic systems integrate into enterprise business workflows and durable execution runtimes[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

# Workstreams and Deliverables

### 1. Reference Architectures
Led by Mario and Zayne, this stream combines architectural patterns into reusable blueprints addressing concrete practitioner jobs[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]:
- [Single-Agent Process with Human Approval](../../architectures/single-agent-human-approval.md): Unanimously voted and merged as the group's second formal artifact on September 17, 2026[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].
- [Bounded Autonomous Remediation](../../architectures/bounded-autonomous-remediation.md): Merged on August 29, 2026, with validation records merged on September 15, 2026[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].
- Workflow Primitives: Defining atomic execution IDs (P01, P02) and separating structural topology from monolithic pull requests[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

### 2. Critical Use Cases
Led by Kevin and Jodee, this stream curates an empirical inventory of production agent deployments across industry verticals[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. To avoid confusion with prescriptive reference architecture patterns, the stream adopted the term "shape" (e.g., "workflow shape" and "HITL shape") to emphasize observational classifications[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

### 3. Taxonomy Alignment
Led by Sumanth with Gala serving as cross-WG liaison, the taxonomy workstream standardizes workflow primitives across the foundation[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]. Key developments include confirming [activity](../../taxonomy/activity.md) as the designated term for a workflow subunit and adopting "business task" as the provisional term for external requests entering a workflow[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e].

# References

- [Single-Agent Process with Human Approval](../../architectures/single-agent-human-approval.md)
- [Bounded Autonomous Remediation](../../architectures/bounded-autonomous-remediation.md)
- [Proposal/Execution Split](../../patterns/proposal-execution-split.md)
- [Bounded Convergence Loop](../../patterns/bounded-convergence-loop.md)
- [Deterministic Acceptance Gate](../../patterns/deterministic-acceptance-gate.md)
- [Activity Taxonomy](../../taxonomy/activity.md)

[^evt-wg-workflows-and-process-integration-file-60f28464dd94-4c7ddd9e]: Workflows & Process Integration Working Group Monthly Report (September 2026).
