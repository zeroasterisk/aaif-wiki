---
type: resource
title: Prior Work in Agent Observability Landscape Survey
description: Comparative landscape survey analyzing open specifications, protocols,
  and control plane projects across agent observability, runtime tracing, and security
  telemetry.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/PRIOR-WORK.md
tags:
- observability
- telemetry
- landscape
- opentelemetry
- a2a
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:06:18.664647+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/PRIOR-WORK.md
  author: Pavan Sudheendra
  last_modified: '2026-09-26T04:52:07+01:00'
---

# Overview
The Prior Work in Agent Observability landscape survey is a living document maintained by the Observability and Traceability Working Group that catalogs existing specifications, protocols, platforms, and runtime instrumentation frameworks relevant to agent visibility and evaluation[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853]. First drafted in March 2026, the survey gives foundation members a baseline across industry initiatives to identify standardization gaps and prevent duplicative specification work.

# Architecture / Specification
The survey assesses agent observability across open standards bodies, protocol specifications, platform tooling, and environment-level instrumentation layers[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853]:

- **OpenTelemetry GenAI Semantic Conventions:** Transferred to the dedicated `open-telemetry/semantic-conventions-genai` repository, formalizing explicit span definitions for `create-agent`, `invoke-agent`, `invoke-workflow`, `execute-tool`, and `plan` operations, alongside Model Context Protocol (MCP) conventions[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **OWASP Agent Observability Standard (AOS):** Structured around Instrument, Trace, and Inspect specifications, mapping MCP and Agent-to-Agent (A2A) telemetry to OpenTelemetry, OCSF, and AgBOM inventories across CycloneDX, SPDX, and SWID[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Multi-Agent Interoperability and Protocols:** Covers the AGNTCY Observe SDK (`v1.0.43`) for cross-agent trace recomposition across A2A, SLIM, and MCP boundaries, as well as the Agent-to-Agent (A2A) protocol supporting signed agent cards and cross-agent traceability extensions[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Security Evidence Schemas:** The Open Cybersecurity Schema Framework (OCSF v1.9) introduces direct AI agent semantics encompassing AI Operation, AI Agent identity, Delegated Authority, and Record Integrity structures[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Environment-Derived Telemetry:** Integrates eBPF-derived signals such as OpenTelemetry BPF Instrumentation (OBI) to deliver kernel- and network-level truth independent of application-level self-reporting[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Code Attribution and Session Trajectories:** Analyzes Cursor Agent Trace (draft v0.1.0 AI code attribution RFC) and ATIF trajectory interchange proposals[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].

# Lifecycle History
The landscape survey was initially drafted in March 2026 and underwent a major refresh in August 2026 to incorporate the migration of OTel GenAI into a dedicated venue, OCSF 1.9 agent security profiles, and production rollout across A2A implementations[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].

Related concepts include [../working-groups/observability-and-traceability.md](../working-groups/observability-and-traceability.md), [agent-observability-use-cases.md](agent-observability-use-cases.md), and [../standards/agent-behavior-trace-model.md](../standards/agent-behavior-trace-model.md).

[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/PRIOR-WORK.md
