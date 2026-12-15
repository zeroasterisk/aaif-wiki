---
type: taxonomy
title: Three-State Reconciliation
description: Evidence evaluation model resolving agent claims against independent
  observations into agreement, contradiction, or absent independent evidence.
resource: https://github.com/aaif/ws-taxonomy-landscape/issues/54
tags:
- taxonomy
- evidence
- reconciliation
- audit
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:19:54.738568+00:00'
sources:
- id: evt-ws-taxonomy-landscape-issue-54
  resource: https://github.com/aaif/ws-taxonomy-landscape/issues/54
  author: narko4u
  last_modified: '2026-09-20T02:33:08+00:00'
---

# Overview
Three-state reconciliation is an evidence evaluation methodology that compares an agent's self-reported claims against independent runtime observations [^evt-ws-taxonomy-landscape-issue-54]. Rather than collapsing results into binary pass/fail outcomes, it models missing independent evidence as an explicit third state to prevent unverified actions from silently defaulting to valid [^evt-ws-taxonomy-landscape-issue-54].

# Architecture / Specification
The evaluation compares an asserted agent claim against telemetry or boundary observations, returning one of three explicit outcomes [^evt-ws-taxonomy-landscape-issue-54]:
1. **Agreement**: The independent observation confirms the agent's claim [^evt-ws-taxonomy-landscape-issue-54].
2. **Contradiction**: The independent observation directly refutes or conflicts with the agent's claim [^evt-ws-taxonomy-landscape-issue-54].
3. **No Independent Evidence**: No independent witness or observation exists to corroborate or refute the claim [^evt-ws-taxonomy-landscape-issue-54].

By treating absent evidence as a distinct audit state, systems prevent silent assumptions of compliance during dispute resolution and security audits [^evt-ws-taxonomy-landscape-issue-54]. It is paired with custody and attestation classifications including [witness scope](witness-scope.md) and [evidence strength labels](evidence-strength-labels.md).

# Lifecycle History
- Originating in Observability & Traceability WG discussions on control-plane telemetry (issue #36), the term was formally proposed for taxonomy standardization under Issue #54 of the Taxonomy and Landscape Workstream [^evt-ws-taxonomy-landscape-issue-54].

# References
- Taxonomy Proposal Issue #54: Define: three-state reconciliation [^evt-ws-taxonomy-landscape-issue-54]

[^evt-ws-taxonomy-landscape-issue-54]: https://github.com/aaif/ws-taxonomy-landscape/issues/54
