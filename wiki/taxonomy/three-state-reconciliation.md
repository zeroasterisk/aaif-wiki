---
type: taxonomy
title: Three-State Reconciliation
description: Evaluation model comparing an agent claim against independent observation
  across agreement, contradiction, and absence of independent evidence.
resource: https://github.com/aaif/ws-taxonomy-landscape/issues/54
tags:
- taxonomy
- evidence
- verification
- telemetry
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:02:29.790385+00:00'
sources:
- id: evt-ws-taxonomy-landscape-issue-54
  resource: https://github.com/aaif/ws-taxonomy-landscape/issues/54
  author: narko4u
  last_modified: '2026-09-20T02:33:08+00:00'
---

# Overview
Three-state reconciliation is an evaluation model that compares an agent claim against an independent observation and resolves into one of three explicit states: agreement, contradiction, or no independent evidence[^evt-ws-taxonomy-landscape-issue-54].

# Architecture / Specification
Standard two-state reconciliation models collapse outcomes into binary matched or unmatched categories, treating the lack of an observation as a silent default[^evt-ws-taxonomy-landscape-issue-54]. Three-state reconciliation treats the absence of independent evidence as an explicit, first-class outcome so auditors can distinguish between a claim verified as consistent versus a claim where nothing observed or checked it[^evt-ws-taxonomy-landscape-issue-54].

The model was formulated in the [Observability and Traceability Working Group](../working-groups/observability-and-traceability.md) in the context of using control-plane telemetry as an evidence source to reconcile agent action claims against independent boundary observations[^evt-ws-taxonomy-landscape-issue-54].

[^evt-ws-taxonomy-landscape-issue-54]: https://github.com/aaif/ws-taxonomy-landscape/issues/54
