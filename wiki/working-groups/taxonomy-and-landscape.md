---
type: working-group
title: Taxonomy & Landscape Workstream
description: Cross-cutting AAIF workstream curating a unified agentic AI vocabulary
  and ecosystem landscape across all Technical Working Groups.
resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/charter/charter.md
tags:
- aaif
- governance
- working-group
- taxonomy
- landscape
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:25:31.663784+00:00'
sources:
- id: evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/charter/charter.md
  author: leonardog
  last_modified: '2026-10-26T08:52:39-07:00'
- id: evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3
  resource: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/AGENTS.md
  author: leonardog
  last_modified: '2026-10-26T08:52:39-07:00'
---

# Overview
The Taxonomy & Landscape Workstream (`ws-taxonomy-landscape`) operates as the cross-cutting horizontal architectural bridge uniting the Agentic AI Foundation's vertical Technical Working Groups into a cohesive, shared conceptual vocabulary and ecosystem map[^evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5]. Chaired by Junjie Bu (Google) and Gala Malbasic (Bloomberg), the workstream was formally chartered on June 21, 2026, to eliminate siloed, conflicting terminology (such as divergent interpretations of *Agent*, *Attestation*, or *Autonomy*) and prevent duplicate ecosystem research across vertical domains[^evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5][^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3].

# Architecture / Specification
The workstream operates under strict architectural and governance guardrails designed to respect domain sovereignty across vertical working groups[^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3]:

- **Horizontal Index Principle (Consolidation over Creation):** The workstream does not author specialized domain definitions or execution protocols from scratch. Instead, it ingests, standardizes, and harmonizes glossaries supplied by vertical Technical Working Groups into a centralized SKOS-Lite index (`taxonomy/taxonomy.json`)[^evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5][^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3]. Specialized domain payloads—such as regulatory compliance whitepapers or wire protocol schemas—remain strictly under vertical WG ownership[^evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5].
- **Federated Domain Editor Model:** Curation is steered by nominated working group delegates ("Domain Editors") who represent vertical WGs in weekly synchronization calls and pull request reviews, ensuring terminology is never altered or admitted in isolation[^evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5][^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3].
- **Paired Contrast Disambiguation Protocol:** When cross-cutting terms intersect or resemble look-alike concepts (such as [Skill](../taxonomy/skill.md) vs. [Tool](../taxonomy/tool.md)), the workstream prohibits folding them into ambiguous shared notes. True synonyms are placed in an `aliases` array, whereas adjacent contrasting concepts require explicit counterpart disambiguation in definitions and bidirectional SKOS links via `relatedTerms` or `contrastsWith`[^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3].
- **Anti-Erasure Guardrails:** No existing term may be deleted or collapsed into an alias without explicit written sign-off from the owning working group's Domain Editor[^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3].
- **Success Metrics (KPIs):** Progress is evaluated against falsifiable indicators: automated citation counts across AAIF specifications, corporate contribution diversity (no single vendor authoring $> 50\%$ of entries), ecosystem breadth ($\\ge 10$ reviewed terms per active WG), and arbitration velocity ensuring cross-WG disputes resolve within a quarterly cycle[^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3].

# Lifecycle History
The workstream charter was approved on June 21, 2026, establishing weekly 30-minute meetings and cross-workstream coordination via `ws-taxonomy-landscape@lists.aaif.io` and the `#ws-taxonomy-landscape` Discord channel[^evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5]. In July 2026, the workstream adopted an agile phased rollout admitting terms first while deferring broader hierarchical classification and full definitions to prevent premature structural rigidity[^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3].

[^evt-ws-taxonomy-landscape-file-a54ff182c7e8-65b1abe3]: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/AGENTS.md
[^evt-ws-taxonomy-landscape-file-b41aaf03f7ac-e6083ea5]: https://github.com/aaif/ws-taxonomy-landscape/blob/719905a88f11ab6846080313dfe4b8c423411235/charter/charter.md
