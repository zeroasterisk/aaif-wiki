---
type: resource
title: Tracing and Observability Reference Architecture Assessments
description: Bottom-up reference architecture framework evaluating tracing, profiling,
  and observability technologies across five infrastructure layers for AI agent workloads.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/README.md
tags:
- observability
- tracing
- profiling
- reference-architecture
- linux
- agentic-ai
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:16:51.548192+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-69d00b3de313-cc8ae721
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/README.md
  author: Matthew Khouzam
  last_modified: '2026-10-07T07:18:15+01:00'
---

# Overview
The Tracing and Observability Reference Architecture Assessments define a structured evaluation catalog developed by the [Observability & Traceability Working Group](../working-groups/observability-and-traceability.md) to benchmark telemetry, tracing, and profiling systems across AI agent infrastructure [^evt-wg-observability-and-traceability-file-69d00b3de313-cc8ae721]. Structured from disk encoding upward to runtime agent behavior, the framework analyzes where conventional observability tools succeed or fall short when observing non-deterministic autonomous agents [^evt-wg-observability-and-traceability-file-69d00b3de313-cc8ae721].

# Architecture / Specification
The reference collection organizes observability and tracing technologies into a bottom-up five-layer hierarchy [^evt-wg-observability-and-traceability-file-69d00b3de313-cc8ae721]:
1. **01 Foundations (Encoding & Analysis)**: Low-level binary representations and cross-domain correlation frameworks, including the [Common Trace Format](../resources/common-trace-format.md) for nanosecond-precision zero-copy tracing, comparative analysis of Linux tracers in [Linux Tracing Comparison](../resources/linux-tracing-comparison.md), and stateful timeline correlation in [Trace Compass](../resources/trace-compass.md).
2. **02 Kernel Tracing (Operating System Layer)**: Host kernel mechanisms capturing process boundaries, scheduler anomalies, and system interactions, including [FTrace](../resources/ftrace.md), [Linux perf](../resources/linux-perf.md), [LTTng Kernel](../resources/lttng-kernel.md), [LTTng-UST](../resources/lttng-ust.md), [Linux Driver Tracing](../resources/linux-driver-tracing.md), [Virtualization Tracing](../resources/virtualization-tracing.md), [Container Orchestration Tracing](../resources/container-orchestration-tracing.md), [Tracy](../resources/tracy.md), [Sysdig](../resources/sysdig.md), and [Falco](../resources/falco.md).
3. **03 Hardware Accelerators (Compute Substrates)**: Profiling tensor core dispatch, device memory transfers, and GPU scheduler pipelines via tools like [GPU AI Tracing](../resources/gpu-ai-tracing.md), [NVIDIA Nsight](../resources/nvidia-nsight.md), and [AMD ROCm Profiler](../resources/amd-rocprofiler.md).
4. **04 Network (Wire Protocols)**: Wire-level packet inspection, transport protocol validation, and proxy tracing via tools like [Wireshark](../resources/wireshark.md).
5. **05 AI Agent Observability (Runtime Telemetry)**: High-level agent execution tracing, session state tracking, and tool invocation monitoring using frameworks like [OpenTelemetry](../resources/opentelemetry.md), [Langfuse](../resources/langfuse.md), [Datadog](../resources/datadog.md), and [PostHog](../resources/posthog.md).

# Operational Significance
The multi-layer structure resolves observability blind spots unique to agent systems, such as hypervisor stolen time distorting reasoning latency, completely invisible cgroup CPU throttling during local inference, and unmonitored tool subprocess execution [^evt-wg-observability-and-traceability-file-69d00b3de313-cc8ae721]. Correlating low-level kernel events with high-level agent spans enables operators to verify whether performance degradation originates in model generation, runtime tool execution, or underlying container scheduling [^evt-wg-observability-and-traceability-file-69d00b3de313-cc8ae721].

[^evt-wg-observability-and-traceability-file-69d00b3de313-cc8ae721]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/README.md
