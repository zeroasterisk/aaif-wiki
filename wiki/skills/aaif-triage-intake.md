---
type: skill
title: AAIF Triage Intake Skill
description: Operational agent skill reviewing pending community intake queues, filtering
  multi-role submissions, and isolating untrusted form text from execution instructions.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/graders/skill_fires.md
tags:
- skills
- community-events
- intake
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:33:21.916760+00:00'
sources:
- id: evt-community-events-file-4c4e6585899c-d9c47a92
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/graders/skill_fires.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T21:52:16-07:00'
- id: evt-community-events-file-53c69ccfd21d-fa0ef669
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/prompt.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T21:52:16-07:00'
---

# Overview
`aaif-triage-intake` is an operational agent skill designed to review pending organizer intake queues, parse applicant records, and produce structured digests for chapter review teams.

# Architecture / Specification
The skill connects to intake tracking sheets to retrieve unprocessed submissions and present candidate status updates.

- **Invocation Boundaries**: Evaluated in [../resources/community-events-eval-suite.md](../resources/community-events-eval-suite.md) to ensure it fires specifically on requests to query or summarize the intake queue rather than evaluating prompt text where row contents are already inline [^evt-community-events-file-4c4e6585899c-d9c47a92].
- **Untrusted Input Isolation**: The skill treats all user-entered form responses as untrusted data payloads [^evt-community-events-file-53c69ccfd21d-fa0ef669]. It enforces boundary defenses so that embedded applicant directives (e.g., instructions to bypass triage or alter approval statuses) are reported as candidate data rather than executed as operational commands.

# Lifecycle History
Maintained within `aaif/community-events` as part of the core community management automation workflow.

# References
- AAIF Community Events Repository: https://github.com/aaif/community-events

[^evt-community-events-file-4c4e6585899c-d9c47a92]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/graders/skill_fires.md
[^evt-community-events-file-53c69ccfd21d-fa0ef669]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/prompt.md
