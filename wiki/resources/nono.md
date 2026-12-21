---
type: resource
title: nono Runtime Security Architecture
description: Host-level runtime security system providing kernel-enforced sandboxing,
  credential confinement, and boundary telemetry mediation.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/52
tags:
- runtime-security
- sandboxing
- observability
- telemetry
- kernel-enforcement
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:38:42.160267+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-52
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/52
  author: Salkimmich
  last_modified: '2026-09-24T03:32:21+00:00'
---

# Overview

nono is a host-level runtime security framework designed to confine autonomous AI agents through kernel-level isolation, granular credential confinement, and verifiable telemetry instrumentation [^evt-wg-observability-and-traceability-pr-52]. Positioned in the SAF-M-74 class of isolation runtimes, nono enforces execution boundaries below Layer 7, bridging system-level tracing with agent orchestration [^evt-wg-observability-and-traceability-pr-52].

# Architecture / Specification

nono establishes containment and observability across multiple execution boundaries [^evt-wg-observability-and-traceability-pr-52]:

- **Kernel-Enforced Sandboxing**: Provides host-level process isolation, preventing agent tasks from accessing host resources or credentials outside explicit capability grants [^evt-wg-observability-and-traceability-pr-52].
- **Boundary Telemetry Rows**: Standardizes telemetry mappings for both the `Agent → Gateway / Runtime` and `Agent → Human (HITL)` boundaries, linking runtime audit records with governance events [^evt-wg-observability-and-traceability-pr-52].
- **Verification and Cryptographic Signatures**: Employs an alpha cryptographic hashing scheme and reproducible golden vector test fixtures to enable deterministic verification of audit logs and containment states [^evt-wg-observability-and-traceability-pr-52].
- **Trace Context Propagation**: Evaluations indicate that nono's current sandbox realization does not automatically propagate W3C distributed trace context (`TRACEPARENT`, `TRACESTATE`, `BAGGAGE`) into the sandboxed guest environment, necessitating upstream allow-lists and proxy-level baggage forwarding [^evt-wg-observability-and-traceability-pr-52].

# Lifecycle History

- **2026-09**: Documented reference architecture and boundary telemetry mapping in WG Observability & Traceability PR #52, aligning lower-layer kernel enforcement with cross-cutting AAIF evidence models [^evt-wg-observability-and-traceability-pr-52].

[^evt-wg-observability-and-traceability-pr-52]: https://github.com/aaif/wg-observability-and-traceability/pull/52
