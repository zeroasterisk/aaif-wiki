---
type: skill
title: Working Group Meeting Notes Skill
description: Procedural agent skill transforming meeting transcripts and AI summaries
  into standardized AAIF working group minutes.
resource: https://github.com/aaif/working-group-chairs/pull/2
tags:
- governance
- operations
- skills
- templates
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:35:36.862679+00:00'
sources:
- id: evt-working-group-chairs-pr-2
  resource: https://github.com/aaif/working-group-chairs/pull/2
  author: awfrazer
  last_modified: '2026-10-07T07:34:57+00:00'
---

# Overview
The `aaif-wg-meeting-notes` skill is a procedural automation workflow that synthesizes raw video conference transcripts and AI-generated summaries into standardized AAIF working group minutes[^evt-working-group-chairs-pr-2]. Generalized from prompt routines originally authored by the [`../working-groups/security-and-privacy.md`](../working-groups/security-and-privacy.md) working group, the skill provides a reusable packaging format for chairs across all Foundation bodies[^evt-working-group-chairs-pr-2].

# Architecture / Specification
Packaged in accordance with the [`../standards/agent-skills.md`](../standards/agent-skills.md) convention, the skill directory contains two core components[^evt-working-group-chairs-pr-2]:

- **`SKILL.md`**: Encapsulates operational guidance directing the agent to parse discussion transcripts, filter conversational tangents, and extract formal outcomes[^evt-working-group-chairs-pr-2].
- **`template.md`**: Enforces a rigid output schema requiring discrete sections for topics discussed, consensus decisions, reviewed deliverables, assigned action items, and canonical links to meeting recordings, summaries, and raw transcripts[^evt-working-group-chairs-pr-2].

Operationally, the skill relies on explicit progressive disclosure, remaining inactive until directly invoked by the chair or operator in prompt context (e.g., requesting notes generation by naming the skill explicitly)[^evt-working-group-chairs-pr-2].

# Lifecycle History
- **PR #2 (`aaif/working-group-chairs`)**: Submitted as a shared governance skill generalized from Security & Privacy WG operational prompts[^evt-working-group-chairs-pr-2].

[^evt-working-group-chairs-pr-2]: https://github.com/aaif/working-group-chairs/pull/2
