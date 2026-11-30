---
type: skill
title: AAIF Check Setup Skill
description: Read-only diagnostic agent skill verifying operator workstation readiness,
  credential isolation, and Google Workspace CLI connectivity without mutating state.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
tags:
- skill
- community
- operations
- setup
- diagnostics
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:29:42.284320+00:00'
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
The `aaif-check-setup` skill is a non-destructive diagnostic procedure designed to evaluate whether an operator's local environment is fully configured to run the AAIF community automation toolchain[^evt-community-events-file-3422d7005bbb-6740e451]. It interrogates installed runtime dependencies, validates authenticated CLI sessions against Google Workspace (`gws`), tests read permissions against the Community Intake Sheet, and verifies Slack and Luma API credentials while strictly suppressing sensitive secret leakage[^evt-community-events-file-3422d7005bbb-6740e451].

The skill acts as an onboarding and support companion across the [Community Event Operations](../skills/community-event-operations.md) suite[^evt-community-events-file-3422d7005bbb-6740e451].

# Architecture / Specification

## Tooling and Engine Constraints
The execution environment adheres to strict toolchain rules governing document processing[^evt-community-events-file-3422d7005bbb-6740e451]:
- **Native Google APIs via `gws`**: All Drive, Docs, Sheets, and Slides operations must execute through the `gws` command-line utility driven by Python scripts[^evt-community-events-file-3422d7005bbb-6740e451].
- **Prohibition on LibreOffice / `soffice`**: Headless suites such as LibreOffice, `soffice`, or `unoconv` are explicitly prohibited for editing, file conversion, or rendering previews[^evt-community-events-file-3422d7005bbb-6740e451]. Local office suites substitute system fonts for brand typography and strip unhandled OOXML elements[^evt-community-events-file-3422d7005bbb-6740e451]. Visual previews must be generated via Google's rendering APIs (e.g., `slides_export.render_slide_png` or temporary PDF exports via Drive API)[^evt-community-events-file-3422d7005bbb-6740e451].
- **OOXML ZIP Manipulation**: Direct manipulation of `.docx`, `.pptx`, or `.xlsx` files is restricted to byte-level ZIP surgery only when operating on native Microsoft Office formats to preserve embedded fonts[^evt-community-events-file-3422d7005bbb-6740e451]. Native Google Docs must never be round-tripped through `.docx`[^evt-community-events-file-3422d7005bbb-6740e451].

## Security and Credential Isolation Model
Operational security eliminates shared multi-user credentials in favor of per-operator credential isolation[^evt-community-events-pr-67]:
- **Independent Google Connection Files**: Internal OAuth clients do not cross organizational boundaries; each operator maintains an individual Google connection configuration[^evt-community-events-pr-67].
- **Personalized Slack and Luma Tokens**: Rather than distributing shared administrative tokens, administrators grant collaborator permissions (Drive folder access, Slack app collaborator role, Luma calendar administrator), and each operator generates individual tokens belonging to their identity[^evt-community-events-pr-67]. This prevents impersonation and access to private direct messages[^evt-community-events-pr-67].
- **Execution Invariant**: Diagnostic execution via `python3 <skill-root>/scripts/check_setup.py` returns exit code `0` for fully provisioned environments and `1` when missing dependencies or broken tokens are detected, while text generation jobs (announcements, bios, recaps) continue to function without credentials[^evt-community-events-file-3422d7005bbb-6740e451].

# Lifecycle History
Originally conceived with shared team credential bundles, the setup procedure was revised to eliminate security exposure from shared Slack user tokens and multi-tenant OAuth boundary failures[^evt-community-events-pr-67].

[^evt-community-events-file-3422d7005bbb-6740e451]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/skills/aaif-check-setup/SKILL.md
[^evt-community-events-pr-67]: https://github.com/aaif/community-events/pull/67
