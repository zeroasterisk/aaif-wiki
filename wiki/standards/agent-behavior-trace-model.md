---
type: standard
title: Agent Behavior Trace Model
description: Vendor-neutral telemetry specification standardizing execution spans,
  delegation boundaries, and agent trajectories.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/42e2b81f3de6120743bf52ac31de5c63cda920a2/meeting-minutes/2026-11-11.md
tags:
- telemetry
- tracing
- opentelemetry
- trajectories
- standards
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:56:20.227792+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/42e2b81f3de6120743bf52ac31de5c63cda920a2/meeting-minutes/2026-11-11.md
  author: Pavan Sudheendra
  last_modified: '2026-11-12T10:26:18+00:00'
---

# Overview
The Agent Behavior Trace Model is a vendor-neutral telemetry specification standardizing execution spans, delegation boundaries, and behavioral trajectories across autonomous agent workflows.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5] Developed by the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), the model defines runtime spans, step boundaries, and interaction semantics aligned with OpenTelemetry GenAI standards.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]

# Architecture / Specification
The specification addresses structural gaps in telemetry by mapping hierarchical agent lifecycles across turns, steps, and tool execution boundaries:[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]

- Trajectory Semantics: Standardized definitions for execution trajectories and interaction history, developed in alignment with Agent Trajectory Interchange Format (ATIF v2) efforts.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]
- OpenTelemetry Mapping: Direct translation mechanisms converting OTLP traces into standardized agent trajectories and behavioral graphs without data loss.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]
- Attestation Signing: Profiles for cryptographically signing execution spans and payload references without corrupting underlying trace structures.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]

# Lifecycle History
The proposal was presented to the OpenTelemetry GenAI Special Interest Group (SIG) and the [Taxonomy and Landscape Working Group](../working-groups/taxonomy-and-landscape.md), receiving consensus to harmonize terminology around turns and steps while coordinating cross-industry trajectory definitions.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]

[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]: https://github.com/aaif/wg-observability-and-traceability/blob/42e2b81f3de6120743bf52ac31de5c63cda920a2/meeting-minutes/2026-11-11.md
