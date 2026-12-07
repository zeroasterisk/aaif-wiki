---
type: resource
title: nono Runtime Security Architecture
description: Open-source agent runtime security tool providing kernel-enforced sandboxing,
  credential isolation, and audit logging evaluated under the SAF-M-74 class.
resource: https://github.com/aaif/wg-observability-and-traceability/pull/52
tags:
- security
- runtime
- sandbox
- observability
- reference-architecture
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:05:19.975114+00:00'
sources:
- id: evt-wg-observability-and-traceability-pr-52
  resource: https://github.com/aaif/wg-observability-and-traceability/pull/52
  author: Salkimmich
  last_modified: '2026-09-24T03:32:21+00:00'
---

# Overview
nono is an open-source agent runtime security environment developed to enforce hardware- and kernel-level sandboxing, process confinement, and verifiable audit logging around autonomous agent workflows [^evt-wg-observability-and-traceability-pr-52]. Within the AAIF observability and security landscape, nono serves as a primary reference implementation for the SAF-M-74 runtime class [^evt-wg-observability-and-traceability-pr-52].

# Architecture / Specification
Under the cross-boundary observability and runtime mapping evaluated by the Observability and Traceability Working Group, nono isolates agent execution below L7 using Linux kernel containment mechanisms [^evt-wg-observability-and-traceability-pr-52]:
- **Kernel-Enforced Isolation**: Confinement is anchored in kernel primitives (such as seccomp-bpf, namespaces, and cgroups) rather than user-space or proxy-based guardrails alone [^evt-wg-observability-and-traceability-pr-52].
- **Deterministic Audit Logging**: Emits cryptographically structured session event records whose hashes verify against nono's alpha verification scheme and golden test vectors [^evt-wg-observability-and-traceability-pr-52].
- **Boundary Mediation**: Maps interactions across Agent-to-Gateway, Agent-to-Runtime, and Agent-to-Human (HITL) boundaries, enforcing provenance tracking on external tool invocation [^evt-wg-observability-and-traceability-pr-52].
- **Observability Constraints**: Architectural evaluations note that current nono implementations do not automatically propagate W3C distributed trace context (`traceparent`, `tracestate`, `baggage`) into the sandboxed agent process, requiring an explicit environment variable allow-list and OTLP exporter integration to bridge agent traces with host audit events [^evt-wg-observability-and-traceability-pr-52].

# Related Concepts
- `../patterns/attested-isolated-runtime.md`
- `../resources/cross-boundary-observability-model.md`
- `../working-groups/observability-and-traceability.md`
- `../working-groups/security-and-privacy.md`

[^evt-wg-observability-and-traceability-pr-52]: https://github.com/aaif/wg-observability-and-traceability/pull/52
