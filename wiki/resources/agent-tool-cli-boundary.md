---
type: resource
title: Agent-Tool CLI Boundary Observability Model
description: Observability matrix and telemetry propagation model mapping the semantic
  Agent-to-Tool boundary across local process and CLI execution surfaces.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/agent-tool-cli-boundary-deep-dive.md
tags:
- observability
- telemetry
- cli
- opentelemetry
- process-boundary
- tracing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:28:09.586122+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-1699fc75df72-8956556b
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/working-documents/agent-tool-cli-boundary-deep-dive.md
  author: Me1iodas
  last_modified: '2026-09-10T12:16:43+01:00'
---

# Overview

The Agent-Tool CLI Boundary Observability Model defines telemetry propagation semantics and causality guarantees where an AI agent invokes an external tool realized as a direct local command-line interface (CLI) subprocess [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]. In agentic runtimes, such as automated coding agents, tools are frequently launched directly via shell or process-execution wrappers without intermediary services. This crosses two distinct but connected planes: the semantic **Agent → Tool** relationship where the model selects an action and produces arguments, and the operational **Agent Runtime → Local Process** boundary where the host OS resolves executables and spawns finite child processes [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

Because local subprocesses lack HTTP headers or RPC metadata carriers, context propagation must cross during operating system process invocation. If runtime instrumentation relies solely on post-exit execution transcripts, child spans cannot resolve the parent tool call span, breaking the causal chain [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

# Architecture / Specification

## Reference Execution Hierarchy

The canonical trace hierarchy models tool execution as follows [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]:

```text
optional upstream caller
  └── agent turn / invocation
      └── tool execution span              ← Agent → Tool semantic boundary
          └── [optional CLI caller span]
              └── local CLI execution span ← Agent Runtime → Local Process boundary
                  └── CLI sub-operations and downstream calls
```

## Six-Dimensional Boundary Matrix

The working group's matrix analyzes cross-boundary observability across six core dimensions [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]:

1. **Identity:** Binds agent/turn identity, `gen_ai.tool.name`, `gen_ai.tool.call.id`, resolved executable binary path, process ID (PID), and executing principal. Current gap: no uniform cross-runtime identity binds agent intent to the exact cryptographic digest or version of the binary executed.
2. **Context:** Carries active W3C Trace Context and Baggage along with execution constraints, sanitized arguments, working directory, and budget. For local subprocesses, environment-variable carriers standardized in OpenTelemetry serve as the primary transport plane.
3. **Relationship:** Maps parent-child causality between governing agent turns, tool invocations, and child operations. Detached or background tasks utilize OpenTelemetry Span Links to avoid misstating lifecycle ownership.
4. **Lifecycle:** Tracks state across transitions: `selected` → `authorized` → `context prepared` → `spawn requested` → `process started` → `running` → `exited/errored/timed out`. Current gap: queue time, approval pauses, and transcript reconciliation are not unified.
5. **Outcome:** Records process exit codes, structured outputs, side-effect manifests, and partial failures. Successful exit codes (`0`) do not inherently capture filesystem or API modifications.
6. **Provenance:** Captures tool schema source, dispatching skill/runtime, instrumentation version, and observer evidence class to detect divergence caused by shell expansion or script aliasing.

## Implementation Pattern: Pre-Execution Context Reservation

Empirical validation from the LoongSuite Pilot reference implementation establishes that causal integrity requires pre-execution context reservation [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]. Before initiating process spawn, the agent harness generates and injects explicit trace context into the child environment block (`TRACEPARENT`, `TRACESTATE`, and `OTEL_RESOURCE_ATTRIBUTES`). This ensures that if the child CLI or downstream subcommands emit telemetry, their spans attach directly under the active tool execution span prior to transcript reconciliation [^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b].

# References

[^evt-wg-observability-and-traceability-file-1699fc75df72-8956556b]: AAIF Observability and Traceability Working Group, *Agent → Tool Boundary Deep-Dive: Local CLI Realization* (`working-documents/agent-tool-cli-boundary-deep-dive.md`).
