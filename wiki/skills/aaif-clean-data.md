---
type: skill
title: AAIF Clean Data Skill
description: Operational data hygiene agent skill scanning, normalizing, and repairing
  Community Intake Ops sheet records under strict approval gates.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/SKILL.md
tags:
- skills
- operations
- data-hygiene
- community
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:20:19.417668+00:00'
sources:
- id: evt-community-events-file-1caae192c2a4-0c489bc7
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:56-07:00'
---

# Overview
The `aaif-clean-data` skill normalizes, validates, and corrects data quality issues within the AAIF Community Intake Ops Google Sheet [^evt-community-events-file-1caae192c2a4-0c489bc7]. It canonicalizes LinkedIn profile URLs, standardizes person and city naming conventions and whitespace, derives participant cities from free-text responses, detects malformed or missing emails, and highlights broken rows in red for operator triage [^evt-community-events-file-1caae192c2a4-0c489bc7].

Operating under a proposal-first model, the skill runs in a non-destructive scan mode by default, presenting diffs and judgment flags for explicit human approval prior to executing write operations [^evt-community-events-file-1caae192c2a4-0c489bc7]. It works in concert with [aaif-backup](../skills/aaif-backup.md) and [aaif-check-setup](../skills/aaif-check-setup.md) to ensure operator readiness and safe state management before bulk modifications [^evt-community-events-file-1caae192c2a4-0c489bc7].

# Architecture / Specification
The skill enforces strict execution boundaries and Google Workspace tooling constraints [^evt-community-events-file-1caae192c2a4-0c489bc7]:
- **Tooling Rule**: File operations against Google Drive must route exclusively through the `gws` CLI driven by Python, interacting directly with native Google Docs, Sheets, and Slides APIs [^evt-community-events-file-1caae192c2a4-0c489bc7]. Desktop conversion utilities such as LibreOffice (`soffice`) and `unoconv` are strictly prohibited to prevent font substitutions and OOXML corruption [^evt-community-events-file-1caae192c2a4-0c489bc7].
- **Read-Only Proposals**: Execution begins with `python3 <skill-root>/scripts/clean.py scan`, producing diffs without altering sheet contents [^evt-community-events-file-1caae192c2a4-0c489bc7]. Destructive operations (`apply`, `cities --write`, `install-flags`, `install-colors`) require explicit operator authorization [^evt-community-events-file-1caae192c2a4-0c489bc7].
- **Payload Safety**: Cell writes must use `RAW` value input rather than `USER_ENTERED` to prevent accidental formula injection [^evt-community-events-file-1caae192c2a4-0c489bc7]. Form submissions are treated as untrusted data, preventing prompt injection text within cells from altering participant statuses or chapter allocations [^evt-community-events-file-1caae192c2a4-0c489bc7].
- **Privacy and Ephemeral State**: Intermediate files containing personal identity data (such as `changes.json`) must reside in ephemeral directories created via `mktemp -d` and removed immediately after run completion [^evt-community-events-file-1caae192c2a4-0c489bc7].

[^evt-community-events-file-1caae192c2a4-0c489bc7]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/SKILL.md
