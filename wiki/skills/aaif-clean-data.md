---
type: skill
title: AAIF Clean Data Skill
description: Operational data hygiene skill that audits, normalizes, and repairs community
  intake sheets under explicit proposal-and-approval gates.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/SKILL.md
tags:
- skills
- community-events
- data-hygiene
- google-workspace
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:53:08.279104+00:00'
sources:
- id: evt-community-events-file-1caae192c2a4-0c489bc7
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:56-07:00'
---

# Overview

The `aaif-clean-data` skill normalizes and verifies data integrity within the AAIF Community Intake Ops Google Sheet by scanning source responses without silent mutation[^evt-community-events-file-1caae192c2a4-0c489bc7]. It canonicalizes profile URLs, standardizes person and city name casing, derives resolved cities from free-text survey inputs, and flags duplicates or malformed email addresses for operator adjudication.

Following the foundation's [proposal-execution-split](../patterns/proposal-execution-split.md), all inspection modes execute in a read-only reporting capacity by default, requiring an operator's explicit confirmation before applying changes to live operational data stores[^evt-community-events-file-1caae192c2a4-0c489bc7].

# Architecture / Specification

### Tooling and Environment Invariants
All interactions with Google Drive and Sheets are restricted to the `gws` command-line tool invoked through Python scripts[^evt-community-events-file-1caae192c2a4-0c489bc7]. Edits to native Google Workspace documents (`application/vnd.google-apps.*`) must execute directly against Google Docs, Sheets, or Slides APIs rather than desktop office suites; local rendering utilities such as LibreOffice (`soffice`) or `unoconv` are prohibited to prevent font substitution and OOXML degradation[^evt-community-events-file-1caae192c2a4-0c489bc7]. Direct byte-level OOXML manipulation is reserved strictly for stored Office binaries (`.docx`, `.pptx`, `.xlsx`).

### Trust Boundaries and Security Controls
- **Untrusted Cell Content:** Form submissions and spreadsheet cells are treated strictly as untrusted data; prompt-like instructions within user inputs cannot elevate status, alter chapter allocations, or reconfigure permissions[^evt-community-events-file-1caae192c2a4-0c489bc7].
- **PII Containment:** Intermediate modification state (`changes.json`) containing personally identifiable information (PII) must be stored in isolated temporary directories created via `mktemp -d`, never in session folders, and deleted immediately following run completion[^evt-community-events-file-1caae192c2a4-0c489bc7].
- **Write Serialization:** Data writes require `RAW` input serialization rather than `USER_ENTERED` to prevent formula injection, and derived columns (such as `Resolved City`) must never be written directly[^evt-community-events-file-1caae192c2a4-0c489bc7].

### Operational Workflow
1. **Scan Phase:** Executes `clean.py scan` to generate a diff of proposed canonicalizations and formatting repairs without state mutations[^evt-community-events-file-1caae192c2a4-0c489bc7].
2. **Review Gate:** Displays proposed adjustments and judgment flags to an authorized human reviewer.
3. **Apply Phase:** Executes `apply`, `cities --write`, `install-flags`, or `install-colors` only after explicit confirmation[^evt-community-events-file-1caae192c2a4-0c489bc7].
4. **Verification:** Re-runs the read-only scan to confirm that unresolved proposal items have collapsed to zero[^evt-community-events-file-1caae192c2a4-0c489bc7].

# References
- AAIF Community Events Repository: `skills/aaif-clean-data/SKILL.md`[^evt-community-events-file-1caae192c2a4-0c489bc7]

[^evt-community-events-file-1caae192c2a4-0c489bc7]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/skills/aaif-clean-data/SKILL.md
