---
type: standard
title: Agent Trajectory Interchange Format (ATIF V2)
description: Interchange and storage specification capturing streaming, non-linear,
  and multi-agent execution trajectories across heterogeneous agent harnesses.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/981e6519c255466d0e4a8bf39968464f11a900e4/meeting-minutes/2026-11-25.md
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:16:22.226207+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/981e6519c255466d0e4a8bf39968464f11a900e4/meeting-minutes/2026-11-25.md
  author: Pavan Sudheendra
  last_modified: '2026-11-26T14:06:45+00:00'
---

# Overview

The Agent Trajectory Interchange Format (ATIF V2) is an emerging specification and storage format designed to record agent execution histories, intermediate reasoning steps, tool calls, and state transitions[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775]. Developed collaboratively between Google, Harbor, and the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), ATIF V2 extends linear trajectory logging to natively support streaming event output, branching non-linear workflows, and multi-agent collaboration structures[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].

ATIF V2 is structured to complement [OpenTelemetry](../resources/opentelemetry.md), positioning standard distributed traces as wire transport while serving as a standardized storage and post-hoc evaluation representation[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].

# Architecture / Specification

The format defines structured serialization schemas and operational capabilities tailored to agentic workflows:

- **Streaming and Asynchronous Emission**: Enables harnesses to stream trajectory increments during generation rather than buffering entire multi-turn interactions until session completion[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].
- **Non-Linear and Multi-Agent Lineage**: Encodes directed acyclic graphs representing branched subagent spawning, parallel tool dispatch, and iterative rollback loops[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].
- **OpenTelemetry Telemetry Mapping**: Establishes bi-directional mappings between OpenTelemetry GenAI semantic convention events (such as turns and sessions) and ATIF trajectory records[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].
- **Attestation Readiness**: Evaluates requirements for canonical byte representations and stable cryptographic digests across trajectory payloads to support independent tamper-evidence and attestation verification[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].

# Lifecycle History

Introduced in November 2026 by representatives from Google and Harbor during the Observability and Traceability Working Group meeting, the ATIF V2 initiative was reviewed for broad industry alignment and home repository placement across the Harbor project, OTel GenAI SIG, and AAIF[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775].

[^evt-wg-observability-and-traceability-file-b5bce42dadbc-2da73775]: https://github.com/aaif/wg-observability-and-traceability/blob/981e6519c255466d0e4a8bf39968464f11a900e4/meeting-minutes/2026-11-25.md
