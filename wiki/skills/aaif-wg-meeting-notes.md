---
type: skill
title: AAIF Working Group Meeting Notes Skill
description: Agent skill transforming raw meeting summaries and transcripts into standardized
  AAIF working group meeting records.
resource: https://github.com/aaif/working-group-chairs/pull/2
tags:
- skills
- working-groups
- governance
- meeting-notes
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:15:03.793497+00:00'
sources:
- id: evt-working-group-chairs-pr-2
  resource: https://github.com/aaif/working-group-chairs/pull/2
  author: awfrazer
  last_modified: '2026-10-07T07:34:57+00:00'
---

# Overview
The `aaif-wg-meeting-notes` skill transforms automated meeting summaries and transcripts into standardized AAIF working group meeting records capturing discussions, formal decisions, deliverable statuses, and action items [^evt-working-group-chairs-pr-2].

# Architecture / Specification
The skill is packaged as an on-demand agent skill consisting of an instruction file (`SKILL.md`) and a target schema template (`template.md`) [^evt-working-group-chairs-pr-2]. Designed for deployment across developer agents such as Claude Code or Cursor, it loads only when explicitly referenced by the operator [^evt-working-group-chairs-pr-2].

The skill extracts and structures meeting outputs into standardized markdown sections:
- Topics discussed during the session
- Formal working group decisions
- Deliverable and specification progress
- Assigned action items and responsible owners
- Provenance links to external meeting assets, including raw AI summaries, transcripts, and official session recordings [^evt-working-group-chairs-pr-2].

# Lifecycle History
Originally developed as operational prompts within the [Security & Privacy Working Group](../working-groups/security-and-privacy.md), the skill was generalized across all foundation working groups in PR #2 of `aaif/working-group-chairs` [^evt-working-group-chairs-pr-2].

[^evt-working-group-chairs-pr-2]: https://github.com/aaif/working-group-chairs/pull/2
