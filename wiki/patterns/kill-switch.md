---
type: pattern
title: Kill Switch
description: Architectural control plane pattern establishing an out-of-band containment
  loop to detect runaway agent behavior, sever execution loops, and revoke delegated
  credentials.
resource: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-11-10.md
tags:
- pattern
- security
- containment
- runtime
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:10:25.200155+00:00'
sources:
- id: evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f
  resource: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-11-10.md
  author: Alex Frazer
  last_modified: '2026-11-16T11:50:26-05:00'
---

# Overview
The Kill Switch pattern establishes an out-of-band containment mechanism capable of terminating an agent's execution loop, revoking runtime capabilities, and halting destructive side effects across external tools and systems.[^evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f] It provides operators and automated supervisors with an independent, non-bypassable channel to intercept probabilistic workflows when policy violations, cascading errors, or runaway behavior occur.[^evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f]

Within the AAIF architecture taxonomy, the pattern operates along two distinct planes: an authorization/access kill switch that invalidates tokens and delegations, and an environmental runtime kill switch implemented at the harness or sandbox boundary to freeze execution threads.[^evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f]

# Architecture / Specification
The Kill Switch decouples monitoring and intervention from the primary agent loop:

1. **Detection and Triggering**: Out-of-band signals originate from heartbeat monitors, policy enforcement points (PEPs), human supervisors, or anomaly detection systems.
2. **Signal Disconnection**: The control plane cuts the prompt/completion exchange between the language model and the agent orchestration loop, preventing further iterative reasoning steps.[^evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f]
3. **Capability Revocation**: Active bearer tokens, tool leases, and delegated permissions are immediately invalidated at identity and gateway layers.
4. **State Snapshotting**: The harness preserves memory buffers, tool logs, and execution state for post-mortem forensics before terminating sandbox containers or process worker threads.

# Lifecycle History
Governance discussions across [working-groups/security-and-privacy](../working-groups/security-and-privacy.md), [working-groups/identity-and-trust](../working-groups/identity-and-trust.md), and [working-groups/accuracy-and-reliability](../working-groups/accuracy-and-reliability.md) highlighted the kill switch as a critical cross-cutting architectural seam.[^evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f] Working group chairs noted that while credential and delegation revocation aligns with identity control planes, process termination and signal disconnection inherently reside inside the agent [taxonomy/harness](../taxonomy/harness.md), necessitating shared standardization in harness control surface profiles.[^evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f]

# References
- [AAIF WG Security and Privacy Meeting Notes (2026-11-10)](https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-11-10.md)

[^evt-wg-security-and-privacy-file-6623dd4920c0-d9c3520f]: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-11-10.md
