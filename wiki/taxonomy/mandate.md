---
type: taxonomy
title: Mandate
description: Explicit authorization defining an agent's delegated authority, commercial
  constraints, and operational bounds on behalf of a principal.
resource: https://github.com/aaif/ws-taxonomy-landscape/pull/77
tags:
- taxonomy
- commerce
- authorization
- governance
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:54:45.273618+00:00'
sources:
- id: evt-ws-taxonomy-landscape-pr-77
  resource: https://github.com/aaif/ws-taxonomy-landscape/pull/77
  author: galesky-a
  last_modified: '2026-10-12T03:07:32+00:00'
---

# Overview
In agentic architectures and Agentic Commerce, a Mandate is the explicit authorization granted to an agent defining its bounded authority to execute transactions or operational actions on behalf of a principal [^evt-ws-taxonomy-landscape-pr-77]. It establishes the permissible scope, financial limits, verification constraints, and operational boundaries governing autonomous or semi-autonomous execution [^evt-ws-taxonomy-landscape-pr-77].

# Architecture / Specification
### Scope in Agentic Commerce
Within the Agentic Commerce taxonomy, a mandate governs commercial interactions such as [Agent-Initiated Transactions](../taxonomy/agent-initiated-transaction.md), [Agent-in-the-Loop Transactions](../taxonomy/agent-in-the-loop-transaction.md), and [Delegated Payment](../taxonomy/delegated-payment.md) [^evt-ws-taxonomy-landscape-pr-77]:
- **Principal Binding**: Establishes cryptographic or verifiable links back to the authorizing [Principal](../taxonomy/principal.md).
- **Execution Boundaries**: Constrains parameters such as spending caps, merchant allowlists, expiration timestamps, and required acceptance criteria.
- **Verification Invariants**: Provides verifiable proof to external counterparties and gateways that the agent acts within legitimate delegated power.

# References
- Taxonomy: [Principal](../taxonomy/principal.md)
- Taxonomy: [Delegated Payment](../taxonomy/delegated-payment.md)
- Working Group: [Agentic Commerce](../working-groups/agentic-commerce.md)
- Working Group: [Taxonomy and Landscape](../working-groups/taxonomy-and-landscape.md)

[^evt-ws-taxonomy-landscape-pr-77]: https://github.com/aaif/ws-taxonomy-landscape/pull/77
