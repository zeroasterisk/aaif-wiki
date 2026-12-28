---
type: pattern
title: Kill Switch
description: Architectural control plane pattern establishing out-of-band containment
  through credential revocation, session termination, or lapsed leases.
resource: https://github.com/aaif/wg-security-and-privacy/issues/69
tags:
- security
- governance
- containment
- runtime
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:29:20.586196+00:00'
sources:
- id: evt-wg-security-and-privacy-issue-69
  resource: https://github.com/aaif/wg-security-and-privacy/issues/69
  author: lumirosh
  last_modified: '2026-12-28T11:52:40+00:00'
- id: evt-wg-security-and-privacy-pr-66
  resource: https://github.com/aaif/wg-security-and-privacy/pull/66
  author: awfrazer
  last_modified: '2026-12-28T08:01:44+00:00'
---

# Overview
The Kill Switch pattern establishes an out-of-band architectural control plane mechanism to immediately halt, quarantine, or revoke capabilities from an autonomous agent system during anomalous execution or policy violations[^evt-wg-security-and-privacy-pr-66]. It ensures that administrative containment actions operate independently of the agent's internal reasoning loop or probabilistic control plane.

Empirical testing demonstrates that credential revocation alone is insufficient to stop execution on pre-existing open connections such as persistent SSH sessions or pooled database connections, requiring explicit server-side session termination or per-action authorization checks[^evt-wg-security-and-privacy-issue-69].

# Architecture / Specification
A comprehensive kill switch architecture operates across multiple enforcement layers and mandates strict operational sequencing:

## Sequencing and Connection Persistence
1. **Revocation Before Termination**: Credential revocation must execute prior to terminating active sessions; severing connections before removing authorization keys allows agents or subagents to immediately reconnect[^evt-wg-security-and-privacy-issue-69].
2. **Session Severing vs. Continuous Authorization**: In protocols maintaining persistent sessions (such as OpenSSH), invalidating authorization keys leaves established sessions intact and capable of state modifications until the host process actively terminates the connection[^evt-wg-security-and-privacy-issue-69]. In contrast, systems with per-statement or per-action permission checks (such as PostgreSQL statement evaluations) stop unauthorized actions immediately upon role revocation even over open connections[^evt-wg-security-and-privacy-issue-69].
3. **Refusal Verification**: Validation of containment requires testing both new connection attempts and writes over pre-existing connections, verifying target rejection rather than client-side timeouts[^evt-wg-security-and-privacy-issue-69].

## Tripartite Containment Mechanisms
Working group consensus delineates three distinct architectural mechanisms for agent containment:
- **Credential Revocation**: Invalidates agent authentication keys and API tokens[^evt-wg-security-and-privacy-pr-66].
- **Runtime Quarantine or Halt**: Forcibly suspends container, process, or sandbox execution and isolates networking[^evt-wg-security-and-privacy-pr-66].
- **Lapsed Authority (Dead Man's Switch)**: Requires continuous cryptographic lease renewal, causing agent authority to expire automatically if not actively renewed[^evt-wg-security-and-privacy-pr-66].

# Lifecycle History
- **2026-12**: Working group discussions and test findings clarified gaps in credential revocation for open connections and split kill switch mechanics into revocation, quarantine, and lease expiration[^evt-wg-security-and-privacy-pr-66][^evt-wg-security-and-privacy-issue-69].

[^evt-wg-security-and-privacy-issue-69]: https://github.com/aaif/wg-security-and-privacy/issues/69
[^evt-wg-security-and-privacy-pr-66]: https://github.com/aaif/wg-security-and-privacy/pull/66
