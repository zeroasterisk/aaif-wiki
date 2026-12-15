---
type: pattern
title: Kill Switch Pattern
description: Architectural control plane pattern establishing out-of-band containment
  loops and immediate authorization revocation across enterprise and open-network
  agent systems.
resource: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-10-27.md
tags:
- pattern
- security
- control-plane
- revocation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:59:43.383695+00:00'
sources:
- id: evt-wg-security-and-privacy-file-faf61688d774-40179adf
  resource: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-10-27.md
  author: Alex Frazer
  last_modified: '2026-11-16T11:50:26-05:00'
---

# Overview

The Kill Switch pattern provides an authoritative, out-of-band containment and revocation mechanism capable of immediately halting agent execution, invalidating runtime credentials, and preventing downstream side effects.[^evt-wg-security-and-privacy-file-faf61688d774-40179adf] It addresses situations where an autonomous agent exhibits anomalous behavior, policy violations, or compromised state, bypassing standard model-directed conversational controls.[^evt-wg-security-and-privacy-file-faf61688d774-40179adf]

# Architecture / Specification

Implementing an effective agent kill switch requires decoupling execution containment from probabilistic agent loop orchestration:

- **Revocation Triggers**: Trigger mechanisms can originate from local agent self-revocation, operator interventions through out-of-band administrative interfaces, or automated anomaly detection systems.[^evt-wg-security-and-privacy-file-faf61688d774-40179adf]
- **Credential Invalidation**: Revocation signals invalidate short-lived authorization tokens, access keys, or public verification credentials registered across external gateways or Model Context Protocol (MCP) endpoints.[^evt-wg-security-and-privacy-file-faf61688d774-40179adf]
- **Propagation Substrates**: Within enterprise environments, revocation leverages centralized identity providers or Continuous Access Evaluation Profile (CAEP) and Shared Signals Framework event buses; on the open internet, decentralized ledgers or cryptographic roots provide resilient, partition-tolerant propagation without relying on single identity provider availability.[^evt-wg-security-and-privacy-file-faf61688d774-40179adf]
- **Cascade Revocation**: A revocation issued against a parent identity or principal automatically cascades to revoke all delegated subagents, ephemeral sessions, and operational mandates.[^evt-wg-security-and-privacy-file-faf61688d774-40179adf]

# References

Related runtime controls and isolation boundaries are specified in [Approval Checkpoint](approval-checkpoint.md) and [Attested Isolated Runtime](attested-isolated-runtime.md).

[^evt-wg-security-and-privacy-file-faf61688d774-40179adf]: https://github.com/aaif/wg-security-and-privacy/blob/9fdce8acf3b6640e31a08498bcfaa66f53c9c53b/meeting-notes/2026-10-27.md
