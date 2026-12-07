---
type: resource
title: Goose Reference Architecture
description: Open-source general-purpose autonomous AI agent runtime providing tool
  execution, session persistence, security scanning, and native OpenTelemetry/Langfuse
  export.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-GOOSE.md
tags:
- agent-runtime
- observability
- mcp
- acp
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:49:33.856522+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-GOOSE.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview

Goose is an open-source, general-purpose autonomous AI agent framework and local runtime that executes LLM-driven tool calling with built-in security screening, permission inspection, and protocol interoperability [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c]. Donated to the Agentic AI Foundation (AAIF), it operates as a client-server system binding desktop and terminal sessions to language model providers and local tools [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].

# Architecture / Specification

Goose exposes a multi-tiered architecture structured around user clients, an Axum-based HTTP/SSE server daemon (`goosed`), and an agent execution loop [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c]:

- **Client Interfaces**: Supported via the `goose` CLI, an Electron desktop UI, and editor integrations using the Agent Client Protocol (ACP) over stdio [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **Server (`goosed`)**: Provides REST endpoints for session management, dynamic configuration, recipe scheduling, SSE event streaming, and proxy routing across Model Context Protocol ([MCP](../standards/agent-plugins.md)) tools [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **Agent Core & Guardrails**: Manages multi-turn model interaction via a provider abstraction layer, enforced by a permission inspector and a dual-stage security manager combining pattern and ML-based scanners [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **Storage & State**: Embedded SQLite persistence via `sqlx` tracking session message trees, tool parameters, and execution state [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].
- **Telemetry**: Native OpenTelemetry exporter supporting standard OTLP over HTTP/protobuf (port 4318) and Langfuse integration, publishing nested trace hierarchies covering `agent_reply`, `provider_chat`, and `tool_execution` spans [^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c].

# References

- [Goose Repository](https://github.com/aaif-goose/goose)
- Working Group on [Observability and Traceability](../working-groups/observability-and-traceability.md)

[^evt-wg-observability-and-traceability-file-ebe69a7a8f5d-31c4429c]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/05-ai-agent-observability/AAIF-REF-ARCH-GOOSE.md
