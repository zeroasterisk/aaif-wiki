---
type: standard
title: Agent Identity Primitives
description: Specification defining agent identity attestation models, evidence layers,
  and delegation chain semantics.
resource: https://github.com/aaif/wg-identity-and-trust/issues/26
tags:
- identity
- attestation
- delegation
- aaif-standard
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:08:03.147180+00:00'
sources:
- id: evt-wg-identity-and-trust-issue-26
  resource: https://github.com/aaif/wg-identity-and-trust/issues/26
  author: tejaduggaraju
  last_modified: '2026-11-12T00:46:14+00:00'
- id: evt-wg-identity-and-trust-issue-28
  resource: https://github.com/aaif/wg-identity-and-trust/issues/28
  author: tejaduggaraju
  last_modified: '2026-11-12T00:42:56+00:00'
---

# Overview
The Agent Identity Primitives specification establishes vendor-neutral standards, attestation structures, and delegation semantics tailored to autonomous AI agents and dynamic delegation chains. Unlike static service identities or direct human sessions, agent identity must account for runtime reasoning paths, automated subagent creation, and variable operating authority across heterogeneous trust domains.

# Architecture / Specification

## Attestation Types and Evidence Layering
The primitive defines six core attestation classifications that support an agent's operational claims [^evt-wg-identity-and-trust-issue-26]:
1. **Identity Attestation**: The foundational credential presented by an agent to authenticate against relying parties, signed by an authority traceable to a trust anchor.
2. **Provenance Attestation**: Cryptographic assertions establishing the origin, build lineage, and source material of the agent artifact.
3. **Software Attestation**: Measurement verifying that the currently executing agent binary or harness matches the approved provenance baseline.
4. **Environment and Hardware Attestation**: Hardware-rooted measurements establishing platform authenticity and execution isolation.
5. **Approval Attestation**: Records of explicit decisions granted by authorized human principals or policies for designated operations.
6. **Intervention Attestation**: Historical logs recording direct configuration updates, operational overrides, or human-in-the-loop intercessions.

Working group deliberations model provenance, software, and hardware attestations as cumulative input evidence evaluated by an issuer prior to granting an identity attestation [^evt-wg-identity-and-trust-issue-26]. In contrast, approval and intervention attestations function as runtime behavioral records rather than inputs to identity issuance [^evt-wg-identity-and-trust-issue-26].

## Agentic Gaps in Delegation Standards
Standard delegation mechanisms (such as RFC 8693 token exchange) exhibit vulnerabilities that are amplified by agentic execution characteristics [^evt-wg-identity-and-trust-issue-28]:
- **Chain Length and Depth**: Autonomous agents instantiate [subagents](../taxonomy/subagent.md) and invoke remote agents, generating delegation chains significantly longer than conventional client-service models.
- **Dynamic Runtime Trajectories**: Delegation paths are formed nondeterministically during autonomous task execution rather than statically verified at design time.
- **Zero Human Oversight Latency**: Autonomous workflows operate without human intervention gates, meaning windows between revocation signals and execution must be minimized to prevent irreversible side effects.
- **Unpredictable Tool and Resource Consumption**: An agent's accessed resources cannot be predicted from code inspections alone, requiring verifiable authority boundaries and verifiable runtime provenance.

# Lifecycle History
- **Draft v0.1**: Initial primitives draft established six attestation classifications and baseline delegation gap analysis.
- **Working Group Inquiries**: Open issues raised by the [Identity and Trust Working Group](../working-groups/identity-and-trust.md) address pre-issuance evidence requirements, attestation layering [^evt-wg-identity-and-trust-issue-26], and agent-specific amplification of delegation gaps [^evt-wg-identity-and-trust-issue-28].

[^evt-wg-identity-and-trust-issue-26]: aaif/wg-identity-and-trust issue #26, "Attestation: where does the evidence for an identity attestation come from, and how do the six types relate?".
[^evt-wg-identity-and-trust-issue-28]: aaif/wg-identity-and-trust issue #28, "Suggestion: highlight why the Section 4 gaps are more urgent for agents".
