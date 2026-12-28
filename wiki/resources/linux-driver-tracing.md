---
type: resource
title: Linux Driver Tracing Reference Architecture
description: Reference architecture analyzing Linux kernel device driver observability
  mechanisms across structured logging, dynamic debug, tracepoints, debugfs, and crash
  dumps.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
tags:
- tracing
- kernel
- linux
- driver
- observability
- reference-architecture
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:24:03.366091+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview
The Linux Driver Tracing Reference Architecture documents kernel-level instrumentation and observation mechanisms designed for device drivers without modifying or recompiling kernel source code.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1] Operating at the system layer, it defines how device drivers interact with hardware peripherals (e.g., USB, NVMe, GPU, NIC, and I2C/SPI sensors) and how I/O requests transit through driver subsystem layers.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]

Related observability frameworks include [Linux Tracing Comparison](../resources/linux-tracing-comparison.md), [Linux perf](../resources/linux-perf.md), and [ftrace](../resources/ftrace.md).

# Architecture / Specification
Driver tracing mechanisms in Linux are structured across several runtime layers:[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]

- **Structured Device Logging**: Utilizes `dev_dbg()`, `dev_info()`, and `dev_err()` macros to associate log entries with exact device instances via `struct device` hierarchy attributes.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]
- **Dynamic Debug (`dyndbg`)**: Controls debug log verbosity at runtime through `/sys/kernel/debug/dynamic_debug/control`, allowing targeted callsite activation by module, function, file, or line without runtime overhead when disabled.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]
- **Tracepoints (`TRACE_EVENT`)**: Exposes static kernel tracepoints inside driver callbacks for low-overhead binary event capture via `tracefs` and tools like `perf` or `trace-cmd`.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]
- **Subsystem-Specific Tracers**: Specialized tracing utilities such as `usbmon` for USB request blocks (URBs) and `blktrace` for block layer I/O queues.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]
- **State Inspection & Post-Mortem**: Dynamic `/sys/kernel/debug` attribute files for hardware register state and `devcoredump` for capturing device crash dumps when catastrophic failures occur.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]

Hardware counters and registers are polled or captured via sysfs and performance monitoring units (PMUs), capturing PCI AER errors, DMA transfer statistics, and subsystem thermal states.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]

# Lifecycle History
Integrated into the AAIF Observability and Traceability Working Group's Tracing Landscape repository under the kernel tracing track.[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]

[^evt-wg-observability-and-traceability-file-8cb302c8ed1b-a2ffbef1]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/driver-tracing.md
