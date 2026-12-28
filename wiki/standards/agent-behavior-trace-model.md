---
type: standard
title: Agent Behavior Trace Model
description: Vendor-neutral telemetry specification defining agent turns, steps, and
  semantic trace conventions bridging OpenTelemetry spans with agent trajectory formats.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/42e2b81f3de6120743bf52ac31de5c63cda920a2/meeting-minutes/2026-11-11.md
tags:
- telemetry
- opentelemetry
- observability
- traces
- atif
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:09:37.925910+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/42e2b81f3de6120743bf52ac31de5c63cda920a2/meeting-minutes/2026-11-11.md
  author: Pavan Sudheendra
  last_modified: '2026-11-12T10:26:18+00:00'
---

# Overview
The Agent Behavior Trace Model defines semantic conventions and hierarchical trace structures for recording agent execution lifecycles, structured reasoning turns, and tool invocation steps across heterogeneous execution harnesses.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5] Maintained under the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), the specification bridges low-level distributed tracing via [OpenTelemetry](../resources/opentelemetry.md) with offline evaluation trajectories.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]

# Architecture / Specification
The specification maps probabilistic, non-deterministic agent workflows into structured, machine-readable telemetry spans and events:
- **Turn and Step Semantics**: Defines normative boundaries distinguishing multi-turn conversational reasoning from discrete tool execution steps, aligning runtime execution with universal taxonomy definitions.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]
- **OpenTelemetry GenAI SIG Alignment**: Establishes vendor-neutral span attributes and event conventions capturing model prompts, completions, and tool calls across distributed spans.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]
- **ATIF v2 Trajectory Harmonization**: Coordinates data models with the Agent Trajectory Interchange Format (ATIF v2) to ensure seamless translation between live OTLP telemetry and benchmark evaluation trajectories.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]
- **Attestation Signature Compatibility**: Evaluates data signing schemes enabling cryptographic attestation of behavior traces without invalidating span payloads during transport and export.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]

# Lifecycle History
- **2026-11-11**: Working group confirmed positive reception from OpenTelemetry GenAI SIG, initiated joint trajectory standardization with ATIF v2, and scheduled taxonomy definitions for agent turns and steps.[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]

# References
- OpenTelemetry GenAI Semantic Conventions
- Agent Trajectory Interchange Format (ATIF v2)

[^evt-wg-observability-and-traceability-file-a09ec8b0fa09-bfbbd7a5]: https://github.com/aaif/wg-observability-and-traceability/blob/42e2b81f3de6120743bf52ac31de5c63cda920a2/meeting-minutes/2026-11-11.md
