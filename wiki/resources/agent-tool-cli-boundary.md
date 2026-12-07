---
type: resource
title: Agent-to-Tool Local CLI Boundary Deep-Dive
description: Observability reference matrix and telemetry propagation specification
  mapping direct agent subprocess execution across operating system process boundaries.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/agent-tool-cli-boundary-deep-dive.md
tags:
- observability
- telemetry
- cli
- tools
- opentelemetry
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:54:33.784807+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-1699fc75df72-8956556b
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/agent-tool-cli-boundary-deep-dive.md
  author: Me1iodas
  last_modified: '2026-09-10T12:16:43+01:00'
---

# Overview
The Agent-to-Tool Local CLI Boundary Deep-Dive defines an observability reference model and telemetry propagation specification for autonomous agents that invoke command-line tools as direct operating system subprocesses without intermediary skills or protocol wrappers [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]. While semantic tool invocation is governed by runtime decision models, local CLI realization crosses into an operational process execution boundary where context must pass through process spawn mechanics rather than network headers [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

This boundary addresses a critical failure mode in distributed tracing: when an agent runtime observes tool execution only retrospectively through post-hoc transcript parsing, child processes cannot establish causal parentage with the initiating tool execution span [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

# Architecture / Specification

## Structural Boundary Model
The execution hierarchy across the local CLI realization separates semantic intent from operating-system mechanics [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]:
- **Upstream Caller / Turn**: The governing agent turn or prompt context.
- **Tool Execution Span (`Agent → Tool`)**: The semantic boundary where the model selects a tool, generating a tool call ID and arguments under runtime authorization.
- **CLI Caller / Execution Span (`Agent Runtime → Local Process`)**: The operational boundary where the runtime constructs arguments and environment variables, spawns the child process, tracks its PID, and monitors termination [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

## Observability Matrix
The working group classifies observability requirements across six core telemetry dimensions [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]:
1. **Identity**: Binds agent, principal, session, turn, `gen_ai.tool.name`, `gen_ai.tool.call.id`, resolved executable path, and operating system PID. Open gap: lack of a cross-runtime binding between tool invocation and cryptographic executable digest [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].
2. **Context**: Injects active W3C Trace Context and Baggage via normalized environment variable carriers prior to process creation. Open gap: filtering or sanitization of environment variables by host runtimes disrupts propagation [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].
3. **Relationship**: Establishes strict parent-child causality between `execute_tool` and the local CLI span. Detached or long-running background tasks require span links rather than blocking trees [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].
4. **Lifecycle**: Captures state progression (`selected → authorized → context_prepared → spawn_requested → running → exited/timed_out/canceled`).
5. **Outcome**: Records process exit codes, error classifications, partial output references, and observed side-effect manifests.
6. **Provenance**: Attributes telemetry to runtime scopes, tool definitions, shell wrappers, and instrumentation libraries [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

## Implementation Validation
The reference pattern has been validated through LoongSuite Pilot (PR #316) and Claude Code integration, demonstrating pre-execution trace context reservation and post-execution transcript reconciliation [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

# References
- Cross-Boundary Observability Model: `../resources/cross-boundary-observability-model.md`
- Working Group: `../working-groups/observability-and-traceability.md`

[^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/agent-tool-cli-boundary-deep-dive.md
