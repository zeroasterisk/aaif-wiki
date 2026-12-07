---
type: resource
title: URACE
description: Open-source P2P-first lifecycle control plane and runtime governing autonomous
  AI-assisted software evolution via qualification gates and cryptographic ledgers.
resource: https://github.com/aaif/project-proposals/issues/67
tags:
- runtime
- p2p
- governance
- audit-ledger
- cryptography
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:34:23.182652+00:00'
sources:
- id: evt-project-proposals-issue-67
  resource: https://github.com/aaif/project-proposals/issues/67
  author: joaoalbertocsjunior
  last_modified: '2026-11-02T05:25:01+00:00'
---

# Overview

URACE (Unified Runtime for Autonomous Collaborative Evolution) is an open-source, peer-to-peer lifecycle control plane and runtime for AI-assisted software engineering. It coordinates AI executors (such as LLMs or automated tools) across a decentralized network to discover, propose, qualify, and distribute software modifications without a centralized coordinator[^evt-project-proposals-issue-67].

# Architecture / Specification

URACE's runtime architecture bridges raw AI agent outputs and production code repositories through several core subsystems[^evt-project-proposals-issue-67]:

- **Governed Improvement Loop**: Enforces a strict operational cycle (objectives → executor plans → qualification gate → accepted operations → immutable audit trail). AI executors are strictly prevented from modifying governance policies, authority limits, or evaluation criteria.
- **Cryptographic Auditability**: Employs an HMAC-chained audit ledger that cryptographically logs objectives, execution plans, actions, and qualification evidence.
- **Security & Cryptography**: Uses hybrid post-quantum cryptography (ML-KEM-768 paired with classical TLS) and self-signed certificates for node identity and transport security.
- **P2P Feature Exchange Market**: Decentralized network exchange where verified software improvements are tokenized and shared among peers using reputation scoring based on Wilson lower bounds and physics-calibrated token mechanics resistant to Sybil attacks.
- **Executor Interface**: Provides machine-readable onboarding interfaces (e.g., `AGENTS.md`) allowing popular agent frameworks to execute within URACE governance boundaries.

# Lifecycle History

- **2026**: Submitted as an open project proposal to the Agentic AI Foundation requesting entry at the Growth lifecycle stage under the Apache 2.0 license[^evt-project-proposals-issue-67].

# References

- [Project Proposal Process](../policies/project-proposal-process.md)
- [Project Lifecycle Policy](../policies/project-lifecycle-policy.md)

[^evt-project-proposals-issue-67]: https://github.com/aaif/project-proposals/issues/67
