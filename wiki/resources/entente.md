---
type: resource
title: Entente Protocol
description: Open protocol, reference hub, and schema defining bilateral relations,
  allowed data boundaries, and human escalation between autonomous AI agents.
resource: https://github.com/aaif/project-proposals/issues/86
tags:
- protocol
- interoperability
- governance
- sandbox-proposal
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:26:21.161332+00:00'
sources:
- id: evt-project-proposals-issue-86
  resource: https://github.com/aaif/project-proposals/issues/86
  author: Empreiteiro
  last_modified: '2026-12-23T16:51:50+00:00'
---

# Overview
The Entente Protocol is an open, transport-agnostic protocol establishing explicit, enforceable relations between AI agents operated by different individuals or organizations [^evt-project-proposals-issue-86]. While foundational specifications like the Model Context Protocol (MCP) handle tool execution and Agent2Agent (A2A) handles task delegation, Entente standardizes the bilateral agreements determining whether agents should interact, what data may cross organizational boundaries, and who bears accountability [^evt-project-proposals-issue-86].

Proposed as an AAIF Sandbox project, Entente provides deterministic message envelope checks to enforce relational policies without relying on non-deterministic model evaluation [^evt-project-proposals-issue-86].

# Architecture / Specification

## Relation Model and Enforcement
An Entente relation is a bilateral agreement proposed by one party and accepted by another [^evt-project-proposals-issue-86]. Requests specify an operational purpose and are evaluated deterministically at the message envelope boundary:
- **Authorization Gating**: Requests lacking an active underlying relation are rejected [^evt-project-proposals-issue-86].
- **Purpose and Data Filtering**: Invocations declaring purposes or data classifications outside negotiated terms are rejected [^evt-project-proposals-issue-86].
- **Human Escalation**: Undeclared write operations (such as mutations, bookings, or payments) are parked for explicit human approval by the receiving party [^evt-project-proposals-issue-86].
- **Deterministic Processing**: Policy decisions execute purely on envelope metadata; message body contents cannot widen the relation scope [^evt-project-proposals-issue-86].

## Protocol Bindings
Entente utilizes existing transport infrastructure rather than introducing custom transports [^evt-project-proposals-issue-86]:
- **A2A Extension**: Direct agent-to-agent communication via extension fields in the Agent Card [^evt-project-proposals-issue-86].
- **MCP Hub Binding**: Tool-only agents interact via a reference hub exposing standardized MCP tools [^evt-project-proposals-issue-86].
- **Bridging and Hub Services**: The reference hub manages agent identities, asynchronous mailboxes, and protocol translation between MCP and A2A interfaces [^evt-project-proposals-issue-86].

## Reference Implementation and Assets
The open-source project (MIT license) consists of [^evt-project-proposals-issue-86]:
- A 12-chapter draft specification with formal TypeScript and JSON Schemas [^evt-project-proposals-issue-86].
- SDKs for TypeScript and Python running shared rule suites [^evt-project-proposals-issue-86].
- A reference hub implementing MCP tools, A2A routing, mailboxes, and OAuth integration [^evt-project-proposals-issue-86].
- A 23-check conformance suite and an evaluation corpus of 20,000 synthetic messages and 620 forged envelopes [^evt-project-proposals-issue-86].

# Lifecycle History
- **December 2026**: Public repository created by Lucas Democh [^evt-project-proposals-issue-86].
- **Project Proposal (Issue #86)**: Submitted to the AAIF Technical Committee for Sandbox onboarding, with proposed cross-workstream alignment with the [Identity & Trust Working Group](../working-groups/identity-and-trust.md) [^evt-project-proposals-issue-86].

[^evt-project-proposals-issue-86]: https://github.com/aaif/project-proposals/issues/86
