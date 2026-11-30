---
type: resource
title: Harmony Virtual Machine (HVM)
description: Proposed computational governance substrate enforcing human authority
  over non-deterministic outputs through cryptographic state canonicalization and
  append-only ledgers.
resource: https://github.com/aaif/project-proposals/issues/76
tags:
- governance
- architecture
- state-machine
- human-in-the-loop
- cryptography
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:40:56.913688+00:00'
sources:
- id: evt-project-proposals-issue-76
  resource: https://github.com/aaif/project-proposals/issues/76
  author: mhaines2-0
  last_modified: '2026-11-30T06:00:37+00:00'
---

# Overview

The Harmony Virtual Machine (HVM) is a proposed vendor-neutral computational governance architecture designed to enforce deterministic human authority over non-deterministic computational processes, such as generative models and agentic AI systems [^evt-project-proposals-issue-76]. Built on the principle that non-deterministic computation may propose authoritative state but cannot unilaterally confer authority upon it, HVM establishes clear boundaries between model generation and verified operational state [^evt-project-proposals-issue-76].

The project was submitted to the AAIF project proposals intake to seek technical evaluation and potential stewardship as an open specification, reference implementation, and conformance suite under Linux Foundation royalty-free terms [^evt-project-proposals-issue-76].

# Architecture / Specification

HVM separates deterministic governance from non-deterministic expansion across eight interdependent primitives [^evt-project-proposals-issue-76]:

1. **Deterministic Governance Substrate**: Independent control environment enforcing invariants across external models and agent harnesses.
2. **Cryptographically Sealed Bounded Context Frame**: Scoped assembly of context, rules, and historical state provided as inputs.
3. **Isolated Non-Deterministic Expansion Interface**: Demarcated boundary where model generation and exploratory agent actions occur.
4. **Suspended Provisional Artifact State**: Intermediary stage holding non-deterministic outputs before any authoritative status or downstream side effects are granted.
5. **Cryptographically Verified Affirmation Transition Function**: Mathematical transition mechanism verifying human approval signatures and policy invariants.
6. **Human-Affirmed Canonical State**: Authorized system state where human validation is a constitutive cryptographic element of identity.
7. **Append-Only Genealogical Ledger**: Audit log recording full state transitions and execution lineage.
8. **Cryptographic Reconstruction Function**: Verification pipeline enabling third parties to prove state lineage without re-executing non-deterministic AI models.

Within this model, HVM complements orchestration standards like [Model Context Protocol](../standards/agent-plugins.md) and governance workflows such as the [proposal-execution-split](../patterns/proposal-execution-split.md) and [human-approval-gate](../patterns/human-approval-gate.md) [^evt-project-proposals-issue-76].

# Lifecycle History

Submitted to `aaif/project-proposals` under Issue #76 as a proposed architecture subject to Australian Provisional Patent Application No. 2025906249, with commitments to royalty-free foundation licensing [^evt-project-proposals-issue-76].

[^evt-project-proposals-issue-76]: https://github.com/aaif/project-proposals/issues/76
