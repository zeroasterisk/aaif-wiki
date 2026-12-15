---
type: working-group
title: Observability and Traceability Working Group
description: Technical working group standardizing vendor-neutral telemetry models,
  execution tracing, cross-boundary causal propagation, and operational state monitoring
  across agentic runtimes.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
tags:
- observability
- traceability
- telemetry
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T08:07:01.089064+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
  author: Pavan Sudheendra
  last_modified: '2026-12-10T11:41:43+00:00'
---

# Overview

The Observability and Traceability Working Group standardizes vendor-neutral telemetry schemas, causal trace propagation protocols, and cross-boundary execution monitoring for AI agents and multi-agent systems [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]. The group coordinates across industry partners to ensure that autonomous runtime decisions, tool dispatches, and inter-agent dialogues remain observable, debuggable, and auditable across distributed infrastructure layers.

Key interfaces intersect with [../working-groups/attestation-and-evidence.md](attestation-and-evidence), [../working-groups/security-and-privacy.md](security-and-privacy), and [../working-groups/taxonomy-and-landscape.md](taxonomy-and-landscape).

# Architecture / Specification

### Cross-Working-Group Boundaries
During coordination reviews in late 2026, the working group demarcated its core scope from the [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md): Traceability standardizes what runtime agents and harnesses emit in specific telemetry and span formats, whereas Attestation governs how external parties, auditors, and verifiers validate and corroborate those records cryptographically [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1].

### Technical Workstreams
- **Infrastructure Layer Telemetry**: Expanding agentic telemetry taxonomies to encompass 6-10 dedicated infrastructure-layer domains, including runtime security observatories for CVE remediation [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1].
- **State and Context Focus Group**: Developing unified deliverables defining agent state transitions, context graphs, and causal links between tool calls and subsequent decision states [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1].
- **Community and Workshop Initiatives**: Driving hands-on evaluation workshops and agent trajectory sessions in alignment with Foundation milestones such as Agentic AI Week [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1].

# Lifecycle History

- **2026-12-10**: Meeting established functional separation between runtime trace emission and independent attestation verification, initiated infrastructure taxonomy expansions, and aligned workstream tracking on GitHub [^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1].

[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
