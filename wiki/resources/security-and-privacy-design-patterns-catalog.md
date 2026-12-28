---
type: resource
title: Security and Privacy Design Patterns Catalog
description: Curated catalog of reusable architectural patterns addressing runtime
  governance, isolation, and containment for autonomous agents.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
tags:
- resource
- design-patterns
- security
- architecture
- containment
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:52:21.926171+00:00'
sources:
- id: evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1
  resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
  author: Alex Frazer
  last_modified: '2026-10-09T08:54:25-06:00'
- id: evt-wg-security-and-privacy-pr-25
  resource: https://github.com/aaif/wg-security-and-privacy/pull/25
  author: awfrazer
  last_modified: '2026-10-09T14:54:26+00:00'
---

# Overview
The Security and Privacy Design Patterns Catalog is a curated repository of architectural patterns and runtime safety mechanisms authored by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md).[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1] Led by Dan Kommatas and Sagar Dashora, the catalog provides standardized structural blueprints and control invariants to mitigate agent autonomy risks across multi-tenant and autonomous deployments.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]

# Architecture / Specification
The catalog establishes a normative pattern template and curates verified architectural patterns:
- **Pattern Structure**: Every entry adheres to a standardized template specifying operational context, threat models, architectural invariants, failure modes, and runtime mappings.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]
- **Initial Pattern Set**: The initial landing via PR #26 on September 30, 2026 published the foundational catalog structure alongside three primary architectural patterns:
  - [Approval Checkpoint](../patterns/approval-checkpoint.md): Binding authorization tokens to deterministic execution payloads.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]
  - [Kill Switch](../patterns/kill-switch.md): Providing out-of-band operational containment loops to disable compromised agent processes.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]
  - [Attested Isolated Runtime](../patterns/attested-isolated-runtime.md): Enforcing hardware-rooted isolation and cryptographic attestation for policy validation.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]

# Lifecycle History
The catalog structure was established in July 2026 and refined through workstream pattern reviews in August and September.[^evt-wg-security-and-privacy-file-440eb159591a-c575359e] PR #26 merged on September 30, 2026, incorporating the first four documents and absorbing prior pattern work from PR #11.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1] Subsequent work expanded to review revisions on Approval Checkpoint (PR #28) and develop memory-related security patterns.[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]

# References
- [Security and Privacy Working Group](../working-groups/security-and-privacy.md)
- [Approval Checkpoint](../patterns/approval-checkpoint.md)
- [Kill Switch](../patterns/kill-switch.md)
- [Attested Isolated Runtime](../patterns/attested-isolated-runtime.md)

[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
