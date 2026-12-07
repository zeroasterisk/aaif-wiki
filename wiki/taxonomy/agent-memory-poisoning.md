---
type: taxonomy
title: Agent Memory Poisoning
description: Vulnerability where an attacker injects fraudulent records into persistent
  storage to manipulate future agent sessions.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/111
tags:
- taxonomy
- security
- memory
- storage
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:43:42.562082+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-111
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/111
  author: nickfujita
  last_modified: '2026-12-01T08:36:30+00:00'
---

# Overview
Agent memory poisoning is an integrity vulnerability where an attacker injects malicious or false records—such as fabricated user preferences, forged past interactions, or altered profile parameters—into an agent's long-term or persistent memory substrate[^evt-ws-taxonomy-landscape-pr-111]. Because the contaminated state persists across distinct runtime sessions, clearing conversational context fails to neutralize the attack, allowing the corrupted record to resurface in subsequent agent executions[^evt-ws-taxonomy-landscape-pr-111].

# Architecture / Specification
Agent memory poisoning targets the persistence boundary of cognitive agent systems:

- **Cross-Session Persistence**: Unlike prompt injection confined to an active session context, memory poisoning embeds state in external stores (e.g., vector stores, graph databases, or key-value caches)[^evt-ws-taxonomy-landscape-pr-111]. When a future session initializes, memory retrieval mechanisms inject the poisoned records directly into the agent's context window[^evt-ws-taxonomy-landscape-pr-111].
- **Remediation & Forensic Traceability**: Remediating memory poisoning requires locating and deleting or invalidating the stored record within the persistence layer[^evt-ws-taxonomy-landscape-pr-111]. Observability and traceability systems are required to audit historical memory reads and establish whether other active or completed sessions retrieved the poisoned state prior to correction[^evt-ws-taxonomy-landscape-pr-111].

# Lifecycle History
- **November 2026**: Proposed in Taxonomy & Landscape PR #111 following Security & Privacy WG discussions to differentiate long-term storage poisoning from active session context pollution[^evt-ws-taxonomy-landscape-pr-111].

# References
- Session: [`../taxonomy/session.md`](../taxonomy/session.md)
- Context: [`../taxonomy/context.md`](../taxonomy/context.md)
- Observability and Traceability: [`../working-groups/observability-and-traceability.md`](../working-groups/observability-and-traceability.md)
- Security and Privacy: [`../working-groups/security-and-privacy.md`](../working-groups/security-and-privacy.md)

[^evt-ws-taxonomy-landscape-pr-111]: https://github.com/aaif/ws-taxonomy-landscape/pull/111
