---
type: resource
title: Security and Privacy Design Patterns Catalog
description: Architectural catalog documenting reusable security and privacy patterns
  across runtime governance, attestation, and agent control planes.
resource: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
tags:
- design-patterns
- security
- privacy
- architecture
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:17:39.410204+00:00'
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
The Security and Privacy Design Patterns Catalog is an architectural repository maintained by the [Security and Privacy Working Group](../working-groups/security-and-privacy.md) that formalizes reusable, battle-tested patterns for building secure autonomous agent systems [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]. Co-led by Dan Kommatas and Sagar Dashora, the catalog establishes standard structural templates and runtime requirements for agent isolation, authorization boundaries, and control planes [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

The catalog's initial cohort of foundational patterns merged on 2026-09-30 under `workstreams/design-patterns/`, establishing a normative pattern template and runtime pattern specifications [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

# Architecture / Specification
The catalog mandates a standardized architectural pattern template covering intent, threat context, structural participants, invariants, and implementation trade-offs [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]. Initial merged pattern entries include:
- **[Approval Checkpoint](../patterns/approval-checkpoint.md)**: Runtime governance pattern binding execution proposals to human or policy sign-offs before downstream execution [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]. Follow-up PR #28 by Rul1an represents the first proposed refinement against the checkpoint model [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].
- **[Kill Switch](../patterns/kill-switch.md)**: Architectural pattern establishing independent out-of-band containment loops to interrupt or terminate rogue or failing agent executions [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].
- **[Attested Isolated Runtime](../patterns/attested-isolated-runtime.md)**: Hardware-enforced isolation pattern safeguarding policy evaluation and cryptographic signing logic from agent execution contexts (originated under PR #11 and consolidated into PR #26) [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].
- **Memory Patterns**: Subsequent pattern development roadmap targets memory-specific isolation and privacy mechanisms [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

# Lifecycle History
- **2026-07**: Overall catalog structure completed within the workstream [^evt-wg-security-and-privacy-file-440eb159591a-c575359e].
- **2026-09-30**: PR #26 merged with landing page, mandatory pattern template, and the initial three pattern drafts (Approval Checkpoint, Kill Switch, Attested Isolated Runtime) reviewed by Aditya Gidh and Rul1an [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].
- **2026-09-30**: Follow-up PR #28 opened against the Approval Checkpoint pattern, marking the first public amendment proposed against the catalog [^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1].

[^evt-wg-security-and-privacy-file-60f28464dd94-24e4fdf1]: https://github.com/aaif/wg-security-and-privacy/blob/22c3f9a2cdac4fcf092502fa06154b08b4df09b8/reporting/2026-09-report.md
