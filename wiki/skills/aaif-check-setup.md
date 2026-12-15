---
type: skill
title: AAIF Check Setup Skill
description: Read-only diagnostic agent skill verifying operator prerequisites across
  Python, Google Workspace CLI authentication, Slack user tokens, and Luma calendar
  credentials.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
tags:
- community
- operations
- setup
- diagnostics
- cli
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:53:39.401086+00:00'
sources:
- id: evt-community-events-file-3422d7005bbb-6740e451
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:44:51-08:00'
- id: evt-community-events-pr-67
  resource: https://github.com/aaif/community-events/pull/67
  author: rparundekar
  last_modified: '2026-11-04T06:47:21+00:00'
---

# Overview

The `aaif-check-setup` skill is a read-only operational diagnostic tool that verifies whether a local workstation is properly configured to run the AAIF community automation toolkit.[^evt-community-events-file-3422d7005bbb-6740e451] It inspects local Python runtimes, plugin installations, Google Workspace (`gws`) CLI authentication and scope permissions, community intake spreadsheet access, individual Slack user tokens, Luma API keys, and Chrome dependencies for PDF report generation, providing plain-language remediation instructions when prerequisites are missing.[^evt-community-events-file-3422d7005bbb-6740e451]

# Architecture / Specification

## Diagnostic Verification Suite

The skill executes `scripts/check_setup.py` in read-only mode without logging or outputting raw secrets:[^evt-community-events-file-3422d7005bbb-6740e451]

- **Google Workspace (`gws`)**: Verifies sign-in and OAuth scope permissions by inspecting metadata on the Community Intake sheet. It mandates using `gws` with explicit scopes, handling macOS keychain key-naming constraints under `$USER`.[^evt-community-events-file-3422d7005bbb-6740e451]
- **Slack API**: Verifies connectivity and token validity via `auth.test` against the community workspace.[^evt-community-events-file-3422d7005bbb-6740e451]
- **Luma API**: Validates read and write access to event calendars via `calendars/get`.[^evt-community-events-file-3422d7005bbb-6740e451]
- **Rendering Dependencies**: Detects Google Chrome availability for headless HTML-to-PDF report rendering.[^evt-community-events-file-3422d7005bbb-6740e451]

## Credential and Identity Segregation

Each operator manages their own credential chain rather than sharing centralized tokens:[^evt-community-events-pr-67]

- **Per-Operator Google Connection Files**: Because Internal Google OAuth clients only operate within a single organization domain, each operator creates an independent connection file rather than relying on shared secrets across organizational boundaries.[^evt-community-events-pr-67]
- **Individual Slack User Tokens**: Prohibits shared Slack tokens to preserve authorization boundaries; Slack user tokens operate under the principal identity of the authorizer, preventing operators from accessing private direct messages or impersonating other administrators.[^evt-community-events-pr-67]
- **Individual Luma Keys**: Operators request calendar admin access and provision their own API credentials.[^evt-community-events-pr-67]

## Native Document Formatting Constraints

The toolkit enforces a strict tooling rule: all Google Drive interactions must occur through the `gws` CLI driven by Python, prioritizing native Google Workspace MIME types (`application/vnd.google-apps.*`).[^evt-community-events-file-3422d7005bbb-6740e451] Local rendering and conversion tools such as LibreOffice, `soffice`, or `unoconv` are explicitly prohibited due to font substitutions and loss of OOXML structures; previews must be rendered through native Google APIs (e.g., Google Doc to PDF export or PNG slide rendering).[^evt-community-events-file-3422d7005bbb-6740e451]

# Lifecycle History

- **Token Model Overhaul (November 2026)**: Retired the single-shared-token model in favor of individual operator keys for Google, Slack, and Luma, updating diagnostic remediation steps to direct operators through personal key generation flows.[^evt-community-events-pr-67]
- **Read-Only Independence**: Writing and drafting tasks (e.g., announcement posts, event reminders, bios) function without local API credentials by processing pasted text inputs directly.[^evt-community-events-file-3422d7005bbb-6740e451]

# References

- Skill specification in `aaif/community-events/skills/aaif-check-setup/SKILL.md`.[^evt-community-events-file-3422d7005bbb-6740e451]
- Setup workflow and credential isolation in `aaif/community-events` PR #67.[^evt-community-events-pr-67]

[^evt-community-events-file-3422d7005bbb-6740e451]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
[^evt-community-events-pr-67]: https://github.com/aaif/community-events/pull/67
