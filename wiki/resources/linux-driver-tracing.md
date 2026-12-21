---
type: resource
title: Linux Driver Tracing Reference Architecture
description: Kernel-level instrumentation and tracing reference architecture for Linux
  device drivers utilizing structured device logging, dynamic debug, custom tracepoints,
  and debugfs.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/linux-driver-tracing.md
tags:
- linux-kernel
- driver-tracing
- dyndbg
- tracepoints
- debugfs
- observability
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:21:33.183479+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-633832607329-9b56d321
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/linux-driver-tracing.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview
Linux Driver Tracing establishes the reference instrumentation and observability architecture for device drivers across subsystems such as USB, network, block, GPU/DRM, and I2C/SPI[^evt-wg-observability-and-traceability-file-633832607329-9b56d321]. It bridges generic kernel tracing infrastructures like FTrace and [LTTng](../resources/lttng-kernel.md) with driver-level debugging surfaces, dynamic debug (`dyndbg`), custom tracepoints, and debugfs controls[^evt-wg-observability-and-traceability-file-633832607329-9b56d321].

# Architecture / Specification
The driver tracing surface operates at the system layer and is governed by kernel configuration flags including `CONFIG_DYNAMIC_DEBUG=y`, `CONFIG_DEBUG_FS=y`, and `CONFIG_TRACEPOINTS=y`[^evt-wg-observability-and-traceability-file-633832607329-9b56d321].

## Instrumentation Mechanisms
- **Structured Device Logging**: Standardized macros (`dev_dbg`, `dev_info`, `dev_err`, `dev_warn`) bind log events to specific `struct device` instances, routing output through the kernel printk ring buffer and journald[^evt-wg-observability-and-traceability-file-633832607329-9b56d321].
- **Dynamic Debug (`dyndbg`)**: Provides zero-overhead, runtime call-site activation queryable via `/sys/kernel/debug/dynamic_debug/control`, enabling selective logging by module, function, file, or line number[^evt-wg-observability-and-traceability-file-633832607329-9b56d321].
- **Static Tracepoints (`TRACE_EVENT`)**: Compiles typed probe hooks into driver paths, enabling low-overhead event collection through `tracefs` (`/sys/kernel/tracing/`) and CLI tools such as [Linux perf](../resources/linux-perf.md) or `trace-cmd`[^evt-wg-observability-and-traceability-file-633832607329-9b56d321].
- **Bus and Subsystem Monitors**: Specialized monitoring interfaces including `usbmon` for USB packet analysis via [Wireshark](../resources/wireshark.md) and `blktrace` for block I/O profiling[^evt-wg-observability-and-traceability-file-633832607329-9b56d321].

# References
- [Linux Tracing Comparison](../resources/linux-tracing-comparison.md)
- [FTrace](../resources/ftrace.md)
- [Wireshark](../resources/wireshark.md)
- [Tracing Landscape](../resources/tracing-landscape.md)

[^evt-wg-observability-and-traceability-file-633832607329-9b56d321]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/linux-driver-tracing.md
