---
type: resource
title: Ambit Action-Receipt Specification and Verification Framework
description: Open action-receipt specification, offline verification SDK, and test
  suite binding pre-action policy decisions to connected tool actions and observable
  outcomes.
resource: https://github.com/aaif/project-proposals/issues/81
tags:
- security
- attestation
- evidence
- tools
- mcp
- verification
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:22:33.486151+00:00'
sources:
- id: evt-project-proposals-issue-81
  resource: https://github.com/aaif/project-proposals/issues/81
  author: jw-ond
  last_modified: '2026-12-14T14:46:04+00:00'
---

# Overview
Ambit is an open action-receipt specification and verification framework originating at Ond and submitted to the Agentic AI Foundation as a Sandbox project proposal [^evt-project-proposals-issue-81]. Ambit defines tamper-evident receipts for actions executed across connected tool paths, cryptographically binding a pre-action decision (allow, deny, or route for approval) to the specific tool action considered [^evt-project-proposals-issue-81].

A central design principle of Ambit is the explicit separation of dispatch evidence from outcome evidence: proving that a tool call was issued does not imply that the target action succeeded or produced an observed state change [^evt-project-proposals-issue-81]. When execution consequences cannot be confirmed, Ambit receipts record an explicitly unknown outcome rather than assuming success [^evt-project-proposals-issue-81].

# Architecture / Specification

## Action-Receipt Model
Ambit structures action verification into distinct, verifiable phases [^evt-project-proposals-issue-81]:
- **Pre-Action Binding**: Associates policy decisions (allow, deny, human escalation) directly with the tool target, arguments, and context before dispatch.
- **Dispatch vs. Outcome Discrimination**: Emits distinct evidence records for tool invocation dispatch versus verified external system outcomes, supporting offline reconciliation.
- **Explicit Unknown States**: Encodes unverified or indeterminable post-action states directly into the receipt payload, preventing systems from treating dispatch logs as proof of effect.
- **Offline Verifiability**: Enables downstream verifiers and evidence recipients to independently evaluate receipt integrity and policy compliance using local trust anchors without querying live runtime infrastructure.

## Component Ecosystem and Test Suite
The Ambit codebase comprises several core repositories [^evt-project-proposals-issue-81]:
- `Action-Effect-Spec`: Hosts the normative receipt specification, JSON schema, and synthetic test vectors for action-effect verification [^evt-project-proposals-issue-81].
- `osuite-sdk`: Provides the standalone offline verifier reference implementation and cryptographic validation logic [^evt-project-proposals-issue-81].
- `Action-Effect-Bench`: Conformance test suite providing reproducible verification scenarios, synthetic refund cases, and release digest assertions [^evt-project-proposals-issue-81].

## Protocol and Control Plane Interoperability
Ambit defines interoperability pathways across complementary AAIF technologies [^evt-project-proposals-issue-81]:
- **Model Context Protocol**: Associates Ambit receipts directly with [Agent Plugins and Model Context Protocol](../standards/agent-plugins.md) tool invocations [^evt-project-proposals-issue-81].
- **Agent-to-Agent (A2A)**: Transports receipt references inside A2A task artifacts to maintain audit trails across distributed subagents [^evt-project-proposals-issue-81].
- **Traffic Interception**: Coordinates with proxies such as [agentgateway](../resources/agentgateway.md) to record pre-action decisions and sign dispatch records at mediation boundaries [^evt-project-proposals-issue-81].

# Lifecycle History
Ambit originated under an MIT license and was proposed for Sandbox incubation under the [Technical Committee](../governance/technical-committee.md) and Linux Foundation governance, transitioning to an Apache-2.0 license with a community Technical Steering Committee (TSC) [^evt-project-proposals-issue-81].

# References
- [Action-Effect-Spec Repository](https://github.com/OndCo/Action-Effect-Spec)
- [agentgateway](../resources/agentgateway.md)
- [Proposal-Execution Split](../patterns/proposal-execution-split.md)
- [Attestation and Evidence Working Group](../working-groups/attestation-and-evidence.md)

[^evt-project-proposals-issue-81]: https://github.com/aaif/project-proposals/issues/81
