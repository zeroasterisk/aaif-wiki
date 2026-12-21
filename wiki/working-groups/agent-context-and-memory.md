---
type: working-group
title: Agent Context and Memory Working Group
description: AAIF technical working group establishing vendor-neutral specifications,
  interoperability patterns, and reference architectures for agent context and memory
  layers.
resource: https://github.com/aaif/wg-agent-context-and-memory/blob/f61678cc9cc5661669053d77c0656510e9fa2675/README.md
tags:
- aaif
- working-group
- context
- memory
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:22:28.855363+00:00'
sources:
- id: evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8
  resource: https://github.com/aaif/wg-agent-context-and-memory/blob/f61678cc9cc5661669053d77c0656510e9fa2675/README.md
  author: Dawn Wages
  last_modified: '2026-12-16T17:26:07-05:00'
---

# Overview
The Agent Context and Memory Working Group is an Agentic AI Foundation (AAIF) technical body dedicated to developing vendor-neutral guidance, open interoperability standards, and reference implementations for how autonomous agents acquire, organize, retrieve, retain, and share context and memory across tasks, sessions, and platforms [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8]. The group focuses specifically on the memory layer of the agent stack, standardizing cross-tool and cross-vendor persistence while coordinating with existing AAIF working groups on cross-cutting concerns like observability, security, reliability, and taxonomy [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8].

# Architecture / Specification
The working group establishes standard mechanisms for agents and execution harnesses to exchange state and memory assets across isolated runs:
- **Memory Lifecycle & Retrieval**: Managing the operational transition from short-term [session](../taxonomy/session.md) working [context](../taxonomy/context.md) to persistent, cross-session memory stores [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8].
- **Stack Boundary Coordination**: Isolating memory storage and context organization while interfacing with [../working-groups/observability-and-traceability.md](Observability & Traceability), [../working-groups/security-and-privacy.md](Security & Privacy), and [../working-groups/accuracy-and-reliability.md](Accuracy & Reliability) [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8].
- **Vendor Neutrality**: Defining open protocols and data structures that decouple agent runtimes from proprietary graph databases, vector stores, or bespoke memory engines [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8].

# Lifecycle History
Approved by the AAIF [../governance/technical-committee.md](Technical Committee) in December 2026, the group initiated operations under interim co-chairs Jeremy Adams (Neo4j) and Rongfeng (Jasper) Fu (OceanBase / Ant Group), with chair elections scheduled for early 2027 [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8].

# References
- Public mailing list: `wg-agent-context-memory@lists.aaif.io` [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8]
- Meeting recordings and summaries: Linux Foundation LFX platform [^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8]

[^evt-wg-agent-context-and-memory-file-b33563055168-4324d1e8]: https://github.com/aaif/wg-agent-context-and-memory/blob/f61678cc9cc5661669053d77c0656510e9fa2675/README.md
