---
type: working-group
title: Observability and Traceability Working Group
description: Technical working group standardizing telemetry models, execution spans,
  lower-layer system tracing, and boundary observability across agentic runtimes.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/91b9b2a6d19736816db2d4511ec9c43ec83894d8/reporting/2026-10-report.md
tags:
- working-group
- observability
- traceability
- telemetry
- opentelemetry
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:14:04.350364+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/91b9b2a6d19736816db2d4511ec9c43ec83894d8/reporting/2026-10-report.md
  author: Matt Lee
  last_modified: '2026-12-01T09:15:04+00:00'
- id: evt-wg-observability-and-traceability-issue-79
  resource: https://github.com/aaif/wg-observability-and-traceability/issues/79
  author: github-actions[bot]
  last_modified: '2026-12-01T12:17:26+00:00'
- id: evt-wg-observability-and-traceability-pr-78
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/78
  author: 91pavan
  last_modified: '2026-12-01T09:27:04+00:00'
---

# Overview

The Observability and Traceability Working Group establishes standard telemetry conventions, trace data models, and cross-boundary monitoring frameworks for autonomous and semi-autonomous AI agents [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6]. Chaired by Pavan Sudheendra and Matthew Lee, the group connects agent-level execution tracking with underlying system instrumentation, gateways, and OpenTelemetry standards [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].

# Architecture / Specification

The group's core initiatives are structured across several specialized tracks [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6]:

- **Agent Behavior Trace Model**: Standardizes hierarchical spans, external effects, and agent turn lifecycles. In October 2026, the group delivered a baseline proposal formally defining a conversational and execution "turn" to the OpenTelemetry GenAI SIG [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].
- **OTel Gap Analysis**: Conducts empirical evaluations benchmarking agent telemetry output. The analysis compares eight coding runtimes (Claude Code, Codex, GitHub Copilot CLI, Qwen Code, Factory Droid, Mistral Vibe, OpenHands, and Goose) alongside three commercial SDKs against seven structural OpenTelemetry gaps [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].
- **Cross-Boundary Observability**: Maps semantic transitions across Model Context Protocol boundaries, host operating system interfaces, and upstream discovery protocols [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].

# Lifecycle History

In October 2026, the working group merged its observability guidance upstream into the Agentic Resource Discovery (ARD) specification and published its revised evidence-first trace execution strategy [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6]. Ongoing liaison work maintains bidirectional alignment with OpenTelemetry SIGs and external runtime projects [^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6].

[^evt-wg-observability-and-traceability-file-97645e09a3ef-723db6b6]: https://github.com/aaif/wg-observability-and-traceability/blob/91b9b2a6d19736816db2d4511ec9c43ec83894d8/reporting/2026-10-report.md
