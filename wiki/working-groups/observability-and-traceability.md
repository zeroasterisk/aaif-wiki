---
type: working-group
title: Observability and Traceability Working Group
description: AAIF technical working group standardizing vendor-neutral telemetry,
  semantic conventions, protocol boundary tracing, and runtime observability across
  agentic infrastructure.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
tags:
- governance
- observability
- traceability
- telemetry
- working-group
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:20:17.624612+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
  author: Pavan Sudheendra
  last_modified: '2026-12-10T11:41:43+00:00'
---

# Overview
The Observability and Traceability Working Group standardizes vendor-neutral telemetry models, distributed tracing conventions, and evaluation pipelines capturing agent reasoning steps, tool calls, and state transitions.[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1] The group coordinates with foundation workstreams to consolidate cross-working-group technical deliverables and align runtime telemetry with infrastructure-layer specifications.[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]

# Architecture / Specification
Active initiatives and architectural responsibilities include:
- **Infrastructure Layer Telemetry**: Expanding agentic observability models into the infrastructure layer across 6 to 10 designated operational categories in the shared taxonomy.[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]
- **Attestation Boundary Separation**: Maintaining an explicit operational boundary where Observability and Traceability governs trace and telemetry format submission, whereas the [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md) verifies and attests those records for external auditors.[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]
- **Security Observatory and Contribution Policy**: Developing specialized observability pipelines for CVE remediation workflows and drafting contribution guidelines mandating explicit disclosure when AI agents or tools generate pull requests.[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]

# Lifecycle History
The working group holds biweekly technical meetings, coordinates workstream delivery through GitHub pull requests, and collaborates with peer open-source foundations such as the CNCF landscape team for architectural mapping.[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]

# References
- [Observability and Traceability Working Group Minutes (2026-12-10)](https://github.com/aaif/wg-observability-and-traceability/blob/main/meeting-minutes/2026-12-10.md)

[^evt-wg-observability-and-traceability-file-e91b26dc054a-5945b5d1]: https://github.com/aaif/wg-observability-and-traceability/blob/d91ef3db5aa8d8ca448393224af0ad1b906db949/meeting-minutes/2026-12-10.md
