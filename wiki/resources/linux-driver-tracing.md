---
type: resource
title: Linux Driver Tracing Reference Architecture
description: Layered kernel observability and debugging reference architecture defining
  structured logging, dynamic debug (dyndbg), tracepoints, and hardware counter observation.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
tags:
- observability
- kernel
- linux
- tracing
- hardware
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:48:37.455445+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview

Linux Driver Tracing represents a layered set of kernel tracing, debugging, and observability mechanisms designed specifically for hardware device drivers [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]. It enables developers and operators to inspect driver-hardware interactions, monitor I/O request lifecycles across subsystems, and capture crash state without modifying or recompiling kernel code [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].

# Architecture / Specification

### Observation Layers and Primitives
The architecture organizes driver observability across progressive abstraction levels [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]:
- **Structured Device Logging**: Kernel APIs (`dev_dbg`, `dev_info`, `dev_err`) prefix messages with device and subsystem metadata [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Dynamic Debug (`dyndbg`)**: Runtime-configurable debug logging enabled selectively per file, function, line, or module via `debugfs` (`/sys/kernel/debug/dynamic_debug/control`) with zero overhead when dormant [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Static Tracepoints (`TRACE_EVENT`)**: Kernel instrumentation exposed via `tracefs` (`/sys/kernel/tracing/`) consumed by FTrace, `trace-cmd`, or `perf` [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Subsystem-Specific Tracers**: Specialized event tracers such as `usbmon` (USB request blocks) and `blktrace` (block device I/O queuing and completion) [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Hardware Performance Counters & State Snapshots**: Direct exposure of physical device metrics (PCIe AER error counters, NVMe stats via sysfs, GPU engine status, thermal zones) [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Post-Mortem Dumps**: Automated crash and memory capture via `devcoredump` when device controllers hang [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].

### Relevance to Agent Systems
Low-level driver tracing provides visibility into underlying accelerator and compute infrastructure (e.g. GPU memory transfer bottlenecks, NVMe queue latency, network I/O stalls) executing agent model workloads [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].

# Lifecycle History

- Formalized as a reference architecture in `tracing_landscape/02-kernel-tracing/driver-tracing.md` by the Observability and Traceability Working Group [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].

[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
