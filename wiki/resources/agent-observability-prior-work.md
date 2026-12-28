---
type: resource
title: Prior Work in Agent Observability
description: Comparative landscape survey analyzing open specifications, control planes,
  and boundary telemetry across the agent observability ecosystem.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/PRIOR-WORK.md
tags:
- observability
- telemetry
- opentelemetry
- standards
- landscape
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:38:21.371722+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/PRIOR-WORK.md
  author: Pavan Sudheendra
  last_modified: '2026-09-26T04:52:07+01:00'
---

# Overview
The agent observability landscape encompasses an expanding array of open specifications, runtime telemetry frameworks, industry data models, and specialized tracing systems curated by the AAIF Observability and Traceability Working Group [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853]. Formed under the Linux Foundation in December 2025, the Agentic AI Foundation serves as the home for core specifications and implementations including MCP, goose, AGENTS.md, [Agent Gateway](../resources/agentgateway.md), [AGNTCY](../resources/agntcy.md), and [A2A](../taxonomy/agent-to-agent.md), which joined AAIF in August 2026 [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853]. The landscape survey evaluates existing industry efforts to prevent duplicative work, identify standardization gaps, and establish interoperability across multi-agent environments [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].

# Architecture / Specification
The landscape survey categorizes agent observability efforts across several core technology domains and specification venues [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853]:

- **OpenTelemetry GenAI Semantic Conventions:** Maintained in the dedicated `open-telemetry/semantic-conventions-genai` repository, standardizing spans and events for agent workflows (`create-agent`, `invoke-agent`, `invoke-workflow`, `execute-tool`, and `plan`), tool executions, and MCP protocol operations [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **OWASP Agent Observability Standard (AOS):** Security- and compliance-focused framework delineating Instrument, Trace, and Inspect specifications, including trace mappings to [OpenTelemetry](../resources/opentelemetry.md) and OCSF, as well as AgBOM mappings to CycloneDX and SPDX [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Open Cybersecurity Schema Framework (OCSF):** Schema v1.9 defines normalized security telemetry for AI operations, agent identity, delegation trees, and record integrity [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Multi-Agent Interoperability and Propagation:** Includes [AGNTCY](../resources/agntcy.md) Observe SDK (protocol instrumentation for A2A, SLIM, and MCP with cross-agent trace recomposition) and A2A traceability extensions supporting nested step returns [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Execution and Kernel Tracing:** Integration of environment-derived telemetry, such as OpenTelemetry eBPF Instrumentation (OBI), capturing uninstrumented network calls and runtime execution signals to complement self-reported agent spans [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].
- **Code Attribution and Session Formats:** Specifications such as Cursor's [Agent Trace](../standards/agent-trace.md) RFC for AI code attribution and the ATIF trajectory format for session-level evaluation and replay [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].

# Lifecycle History
The survey was initially drafted in March 2026 and underwent a substantial refresh in August 2026 to track specifications moving from exploratory proposals to dedicated working repositories, such as OTel GenAI's dedicated repository migration and OCSF 1.9's agent semantics [^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853].

[^evt-wg-observability-and-traceability-file-dcf5c1ecc194-085a2853]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/PRIOR-WORK.md
