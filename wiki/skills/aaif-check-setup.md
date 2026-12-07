---
type: skill
title: aaif-check-setup
description: Read-only diagnostic agent skill verifying operator environment prerequisites,
  CLI credentials, API connections, and configuration files for community tools.
resource: https://github.com/aaif/community-events/pull/66
tags:
- community
- operations
- skills
- diagnostics
- setup
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:35:50.893348+00:00'
sources:
- id: evt-community-events-pr-66
  resource: https://github.com/aaif/community-events/pull/66
  author: rparundekar
  last_modified: '2026-11-04T06:24:30+00:00'
---

# Overview
The `aaif-check-setup` skill executes environment diagnostics and configuration checks across Google Workspace (`gws`), Slack, and Luma integrations used in AAIF community operations[^evt-community-events-pr-66]. It validates credentials, local configuration files, and API reachability before dependent workflows like [aaif-create-chapter](aaif-create-chapter.md) or channel provisioning run.

# Architecture / Specification

## Diagnostic Verification Model
The diagnostic suite evaluates the following runtime requirements without performing external state mutations[^evt-community-events-pr-66]:
- **Google Workspace CLI (`gws`):** Confirms CLI binary availability and checks for an active Google connection file in the operator's configuration path. Rather than triggering interactive authentication flows that fail in headless or delegated execution, it reports missing connection files directly for administrative remediation.
- **Slack API Configuration:** Verifies token presence and permission boundaries. Operators utilize shared workspace credentials or individual read-only CLI tickets (`/slackauthticket`). Diagnostic rules avoid checking user tokens for bot-restricted scopes such as `channels:join`.
- **Luma Integration:** Confirms API keys and network accessibility for event tracker synchronization.

# Lifecycle History
Historically, configuration documentation referenced manual helper intermediaries. Maintenance updates consolidated the onboarding path into separate initial-setup and subsequent-operator runbooks, adjusted diagnostic error reporting for missing connection files, and corrected scope expectations for Slack user versus bot tokens[^evt-community-events-pr-66].

[^evt-community-events-pr-66]: https://github.com/aaif/community-events/pull/66
