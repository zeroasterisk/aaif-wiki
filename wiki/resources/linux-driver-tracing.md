---
type: resource
title: Linux Driver Tracing Reference Architecture
description: Kernel-level instrumentation and tracing architecture for Linux device
  drivers utilizing structured logging, dynamic debug, custom tracepoints, and debugfs.
resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/linux-driver-tracing.md
tags:
- kernel
- tracing
- observability
- linux
- drivers
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:49:33.856522+00:00'
sources:
- id: evt-wg-observability-and-traceability-file-633832607329-9b56d321
  resource: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/linux-driver-tracing.md
  author: Matthew Khouzam
  last_modified: '2026-08-19T20:04:48+01:00'
---

# Overview

The Linux Driver Tracing reference architecture establishes the observability surface exposed by and for device drivers within the Linux kernel [^evt-wg-observability-and-traceability-file-633832607329-9b56d321]. Operating at the system and driver subsystem layer, it defines the mechanisms through which kernel developers and administrators trace, observe, and diagnose hardware driver interactions [^evt-wg-observability-and-traceability-file-633832607329-9b56d321].

# Architecture / Specification

The architecture spans instrumentation points configured within drivers and dynamic control planes exposed through kernel virtual filesystems [^evt-wg-observability-and-traceability-file-633832607329-9b56d321]:

- **Prerequisites & Kernel Flags**: Requires `CONFIG_DYNAMIC_DEBUG=y`, `CONFIG_DEBUG_FS=y`, and `CONFIG_TRACEPOINTS=y` on Linux kernel versions >= 4.19 (6.x recommended) with mounted `debugfs` (`/sys/kernel/debug/`) and `tracefs` (`/sys/kernel/tracing/`) [^evt-wg-observability-and-traceability-file-633832607329-9b56d321].
- **Structured Device Logging**: Standardized macros (`dev_dbg`, `dev_info`, `dev_err`, `dev_warn`) emitting driver-attributed logs through `printk` into the kernel ring buffer [^evt-wg-observability-and-traceability-file-633832607329-9b56d321].
- **Dynamic Debug (`dyndbg`)**: Runtime queryable control allowing selective activation of debug messages by module, function, file, or line without recompiling the kernel [^evt-wg-observability-and-traceability-file-633832607329-9b56d321].
- **Custom Tracepoints**: Driver-embedded `TRACE_EVENT()` macros providing low-overhead, typed binary event generation consumable by tools like `trace-cmd`, `perf`, and [LTTng](../resources/lttng-kernel.md) [^evt-wg-observability-and-traceability-file-633832607329-9b56d321].
- **Subsystem Diagnostics**: Bus-specific tracing tools including `usbmon` (with Wireshark capture support) and `blktrace` for block storage devices [^evt-wg-observability-and-traceability-file-633832607329-9b56d321].

# References

- [Linux Device Driver Documentation](https://www.kernel.org/doc/html/latest/driver-api/basics.html)
- Working Group on [Observability and Traceability](../working-groups/observability-and-traceability.md)

[^evt-wg-observability-and-traceability-file-633832607329-9b56d321]: https://github.com/aaif/wg-observability-and-traceability/blob/ecdd24bcbb59140ce89b608a8ddf815a38140a2b/tracing_landscape/02-kernel-tracing/linux-driver-tracing.md
