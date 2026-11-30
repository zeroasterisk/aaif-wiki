---
type: working-group
title: Observability and Traceability Working Group
description: AAIF technical working group standardizing vendor-neutral telemetry models,
  causal execution tracing, trajectory formats, and observability best practices.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/981e6519c255466d0e4a8bf39968464f11a900e4/meeting-minutes/2026-11-25.md
tags:
- telemetry
- opentelemetry
- tracing
- observability
- trajectories
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:40:39.255608+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/981e6519c255466d0e4a8bf39968464f11a900e4/meeting-minutes/2026-11-25.md
  author: Pavan Sudheendra
  last_modified: '2026-11-26T14:06:45+00:00'
- id: evt-wg-observability-and-traceability-pr-77
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/77
  author: 91pavan
  last_modified: '2026-11-25T13:48:53+00:00'
---

# Overview
The Observability and Traceability Working Group is an AAIF technical body establishing vendor-neutral telemetry models, causal execution tracing conventions, and trajectory interchange specifications across agent harnesses and tool boundaries [^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].

# Architecture / Specification
The working group focuses on several core technical deliverables and architectural boundaries:
- **Telemetry and Trajectory Integration**: Standardizing the operational relationship between OpenTelemetry (OTel) traces as a wire interchange format and specialized trajectory formats for long-term storage and visualization [^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].
- **ATIF V2 Trajectory Format**: Developing next-generation agent trajectory representations supporting streaming event emission, causal lineage tracking, non-linear multi-agent paths, and stable cryptographic digests for downstream attestation [^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].
- **Outcome-Oriented Observability**: Defining standards that prioritize verifiable outcomes and external side effects over opaque internal computational states [^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].
- **Best Practices White Paper**: Formulating comprehensive industry guidance with worked examples, preparing an RFC-style deliverable for submission to broader standards bodies including the IETF [^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775] [^evt-wg-observability-and-traceability-pr-77].

# Lifecycle History
The working group conducts joint cross-group synchronization with related groups such as [Agentic Commerce](./agentic-commerce.md) and [Attestation and Evidence](./attestation-and-evidence.md), aligning with the emerging Agent Harness workstream on common runtime lifecycle interfaces [^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].

[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775]: https://github.com/aaif/wg-observability-and-traceability/blob/981e6519c255466d0e4a8bf39968464f11a900e4/meeting-minutes/2026-11-25.md
[^evt-wg-observability-and-traceability-pr-77]: https://github.com/aaif/wg-observability-and-traceability/pull/77
