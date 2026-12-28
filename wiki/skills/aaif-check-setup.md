---
type: skill
title: aaif-check-setup
description: Diagnostic agent skill validating local runtime prerequisites, Google
  Workspace credentials, Slack user tokens, and Luma API access for AAIF tooling.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
tags:
- skill
- diagnostics
- tooling
- google-workspace
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T21:08:01.372265+00:00'
sources:
- id: evt-community-events-file-3422d7005bbb-6740e451
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:44:51-08:00'
- id: evt-community-events-file-953dd2e86174-8ce1fa27
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/MAINTAINING.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:44:51-08:00'
- id: evt-community-events-pr-67
  resource: https://github.com/aaif/community-events/pull/67
  author: rparundekar
  last_modified: '2026-11-04T06:47:21+00:00'
---

# Overview
The `aaif-check-setup` skill is a read-only diagnostic capability that inspects an operator's host computer to verify all required dependencies, authentication tokens, and service permissions needed to execute the AAIF Community Events toolkit[^evt-community-events-file-3422d7005bbb-6740e451]. Designed for non-technical community operators, the skill verifies Python runtime compatibility, the Google Workspace (`gws`) CLI installation, edit access to the Community Intake sheet, Slack user tokens, Luma calendar keys, and headless Chrome for PDF reports[^evt-community-events-file-3422d7005bbb-6740e451].

# Architecture / Specification
The diagnostic check runs via `check_setup.py`, issuing read-only probes including Google Sheet metadata reads, Slack `auth.test`, and Luma `calendars/get`[^evt-community-events-file-3422d7005bbb-6740e451]. The skill enforces strict security and operational boundaries:
- **Token Masking and Privacy:** Secrets and tokens are never printed; output is limited to pass/fail readiness indicators and plain-language remediation instructions[^evt-community-events-file-3422d7005bbb-6740e451].
- **Individual Credential Isolation:** Operators generate individual credentials rather than sharing tokens. Each operator configures their own Google client connection and generates an individual Slack user token (`xoxp-`), preventing shared-token search access across private messages and ensuring auditability[^evt-community-events-file-953dd2e86174-8ce1fa27][^evt-community-events-pr-67].
- **Workspace Tooling Rules:** Drive operations are strictly mediated via Python driving `gws` on native Google formats (`application/vnd.google-apps.*`). Third-party suites such as LibreOffice are prohibited to prevent font substitutions and OOXML corruption[^evt-community-events-file-3422d7005bbb-6740e451].

[^evt-community-events-file-3422d7005bbb-6740e451]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
[^evt-community-events-file-953dd2e86174-8ce1fa27]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/MAINTAINING.md
[^evt-community-events-pr-67]: https://github.com/aaif/community-events/pull/67
