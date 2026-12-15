---
type: resource
title: Linux Driver Tracing Mechanisms
description: Kernel-level instrumentation and tracing architecture for Linux device
  drivers utilizing structured logging, dynamic debug, tracepoints, and hardware counters.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
tags:
- tracing
- linux
- kernel
- drivers
- hardware
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:02:42.998064+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview

Linux Driver Tracing represents a reference architecture evaluating kernel-level instrumentation and diagnostic layers designed for observing hardware-driver interactions [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]. Developed within the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md), this architecture demonstrates how Linux drivers expose deep runtime operational states across USB, NVMe, GPU (DRM), NIC, and I2C/SPI subsystems without requiring driver recompilation [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].

The observation model spans structured logging (`dev_dbg`), runtime dynamic debug (`dyndbg`), custom subsystem tracepoints (`TRACE_EVENT`), subsystem-specific tracers (`usbmon`, `blktrace`), `debugfs` inspection nodes, and crash state capture (`devcoredump`) [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].

# Architecture / Specification

### Observation Model and Primitives

Device driver observation operates distinctly from distributed span models, relying on point-in-time discrete events, hardware performance counters, and state snapshots [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]:

- **Structured Logging (`dev_dbg`, `dev_info`, `dev_err`):** Provides contextual kernel log emissions tied directly to `struct device` instances, exposing device bus IDs and subsystem hierarchy [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Dynamic Debug (`dyndbg`):** Controlled via `/sys/kernel/debug/dynamic_debug/control`, allowing operators to dynamically enable or disable debug callsites per module, file, function, or line number at runtime with near-zero overhead when disabled [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Tracepoints (`TRACE_EVENT`):** Statically compiled instrumentation points registered into `tracefs` (`/sys/kernel/tracing/events/`), consumed by `trace-cmd` or `perf` without context-switching into user space [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].
- **Hardware Counter and Snapshot Models:** Exposes hardware link state, NVMe controller registers, PCIe Advanced Error Reporting (AER) metrics, and GPU engine status via `sysfs` and `perf` sampling [^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1].

# References

- [Linux Tracing Comparison](../resources/linux-tracing-comparison.md)
- [Linux Perf](../resources/linux-perf.md)
- [Tracing Landscape](../resources/tracing-landscape.md)

[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
