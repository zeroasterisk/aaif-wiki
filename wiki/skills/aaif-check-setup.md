---
type: skill
title: AAIF Check Setup
description: Read-only diagnostic skill validating Python environments, Google Workspace
  connection files, intake sheet permissions, Slack/Luma tokens, and runtime dependencies.
resource: https://github.com/aaif/community-events/pull/66
tags:
- community-events
- skills
- diagnostics
- credentials
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:05:28.077088+00:00'
sources:
- id: evt-community-events-pr-66
  resource: https://github.com/aaif/community-events/pull/66
  author: rparundekar
  last_modified: '2026-11-04T06:24:30+00:00'
- id: evt-community-events-file-06572a96a58d-8cb799a7
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/CHANGELOG.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:34:13-08:00'
---

# Overview
`aaif-check-setup` is a read-only operational diagnostic skill in the AAIF Community Events Toolkit that verifies local runtime configuration, credentials, and API access prior to running event management workflows [^evt-community-events-pr-66] [^evt-community-events-file-06572a96a58d-8cb799a7]. Built exclusively with the Python standard library, it can execute directly from standalone zip archives across both [Goose](../resources/goose.md) and Claude Desktop execution harnesses [^evt-community-events-file-06572a96a58d-8cb799a7].

The diagnostic reports pass/fail status across prerequisites, providing explicit, non-technical remediation steps whenever a configuration check fails [^evt-community-events-file-06572a96a58d-8cb799a7].

# Architecture / Specification
The skill inspects local and remote prerequisites across seven functional areas without mutating host state [^evt-community-events-pr-66] [^evt-community-events-file-06572a96a58d-8cb799a7]:
- **Python and Core Dependencies**: Verifies interpreter availability and standard library compatibility.
- **Google Workspace CLI (`gws`)**: Validates installation and checks for an authorized Google connection file provided by AAIF administrators, reporting missing connection configurations rather than prompting for unsupported interactive browser logins [^evt-community-events-pr-66] [^evt-community-events-file-06572a96a58d-8cb799a7].
- **Sheet Access**: Probes edit permissions against the central community intake sheet.
- **Slack Tokens**: Verifies existence and access scope of user or bot tokens, preventing erroneous requests for bot-only privileges such as `channels:join` on user credentials [^evt-community-events-pr-66].
- **Luma API Keys**: Ensures event management API credentials resolve successfully.
- **Browser Automation**: Verifies local Chrome binaries for headless automation components.

## Credential Hierarchy and Keychain Resolution
The credential resolution layer (`aaif_events.credentials`) follows a strict precedence model [^evt-community-events-file-06572a96a58d-8cb799a7]:
1. Active process shell environment variables.
2. Repository-root `.env` file configuration.
3. macOS Keychain entries (`aaif-slack-read-token`, `aaif-slack-write-token`, and `luma-api-key`).

Because packaged agent plugins execute without inherited shell environments and plugin updates overwrite local `.env` files, macOS Keychain integration provides durable token storage across operator sessions, caching lookups per execution to prevent repeated system permission prompts [^evt-community-events-file-06572a96a58d-8cb799a7].

# Lifecycle History
- **PR #66** decoupled setup instructions from technical 'helper' workflows, introducing dedicated documentation for first-time administrators and secondary operators while updating `aaif-check-setup` to validate administrative Google connection files [^evt-community-events-pr-66].
- **Unreleased Toolkit Update** added stdlib-only validation and pinned credential retrieval ordering across environment variables, `.env`, and macOS Keychain [^evt-community-events-file-06572a96a58d-8cb799a7].

[^evt-community-events-file-06572a96a58d-8cb799a7]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/CHANGELOG.md
[^evt-community-events-pr-66]: https://github.com/aaif/community-events/pull/66
