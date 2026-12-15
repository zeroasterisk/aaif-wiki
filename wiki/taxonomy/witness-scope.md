---
type: taxonomy
title: Witness Scope
description: Custody axis classification categorizing whether an evidence record about
  an agent action is attested by SELF, PEER, or EXTERNAL parties.
resource: https://github.com/aaif/ws-taxonomy-landscape/issues/53
tags:
- taxonomy
- attestation
- evidence
- witness-scope
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:19:54.738568+00:00'
sources:
- id: evt-ws-taxonomy-landscape-issue-53
  resource: https://github.com/aaif/ws-taxonomy-landscape/issues/53
  author: narko4u
  last_modified: '2026-09-20T02:32:57+00:00'
---

# Overview
Witness scope (`witness_scope`) is a taxonomy classification identifying the category of entity that holds or attests an execution record concerning an AI agent action [^evt-ws-taxonomy-landscape-issue-53]. It establishes custody boundaries independently from record forgeability [^evt-ws-taxonomy-landscape-issue-53].

# Architecture / Specification
Witness scope categorizes record holders into three distinct tiers [^evt-ws-taxonomy-landscape-issue-53]:
- **SELF**: The agent itself or its immediate local execution runtime [^evt-ws-taxonomy-landscape-issue-53].
- **PEER**: A direct counterparty participating in the same protocol agreement, session, or transaction [^evt-ws-taxonomy-landscape-issue-53].
- **EXTERNAL**: A third-party observer or independent verifier outside the direct bilateral relationship [^evt-ws-taxonomy-landscape-issue-53].

Witness scope explicitly isolates the custody axis from the verification basis (the forgeability axis) [^evt-ws-taxonomy-landscape-issue-53]. For instance, a record stored by an external party remains vulnerable to emitter tampering if the external custodian relies on symmetric keys re-signed by the emitter [^evt-ws-taxonomy-landscape-issue-53]. Verification across custody tiers is commonly evaluated via [three-state reconciliation](three-state-reconciliation.md).

# Lifecycle History
- Proposed in OWASP GenAI-Security-Project agent-control-standard milestone discussions (issue #33) and formally submitted to the AAIF Taxonomy and Landscape Workstream under Issue #53 [^evt-ws-taxonomy-landscape-issue-53].

# References
- Taxonomy Proposal Issue #53: Define: witness_scope [^evt-ws-taxonomy-landscape-issue-53]

[^evt-ws-taxonomy-landscape-issue-53]: https://github.com/aaif/ws-taxonomy-landscape/issues/53
