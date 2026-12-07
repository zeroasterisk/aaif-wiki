---
type: skill
title: Community Event Operations
description: Portable agent skill suite and operational toolchain automating AAIF
  chapter lifecycles, event planning, and intake workflows under strict privacy controls.
resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/CHANGELOG.md
tags:
- aaif
- skills
- community
- operations
- events
- agent-plugins
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:36:52.739770+00:00'
sources:
- id: evt-community-events-file-06572a96a58d-8cb799a7
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/CHANGELOG.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:34:13-08:00'
- id: evt-community-events-file-a54ff182c7e8-b01e6de9
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/AGENTS.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:34:13-08:00'
- id: evt-community-events-file-953dd2e86174-8ce1fa27
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/MAINTAINING.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:44:51-08:00'
- id: evt-community-events-file-b33563055168-23a10754
  resource: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/README.md
  author: Rahul Parundekar
  last_modified: '2026-11-03T22:44:51-08:00'
---

# Overview
Community Event Operations is a suite of procedural and operational agent skills that automates chapter provisioning, intake triage, and event marketing workflows for the Agentic AI Foundation (AAIF)[^evt-community-events-file-b33563055168-23a10754]. Packaged as an open [Agent Plugin](../standards/agent-plugins.md) adhering to the [Agent Skills](../standards/agent-skills.md) specification, the toolkit allows non-technical community operators to execute event management tasks in natural language via agent harnesses like [Goose](../resources/goose.md), Claude Desktop, Claude Code, Codex, and Cursor[^evt-community-events-file-953dd2e86174-8ce1fa27].

# Architecture / Specification
The toolkit segments capabilities into two distinct execution tiers based on permissions and infrastructure boundaries[^evt-community-events-file-953dd2e86174-8ce1fa27]:

## Functional Tiers
- **Content Skills**: Read-only text and copy generation skills (e.g., [LinkedIn announcement](../skills/aaif-announcement-post.md), [Luma descriptions](../skills/aaif-create-event.md), [carousel copy](../skills/aaif-carousel-copy.md), speaker invites, [speaker bios](../skills/aaif-speaker-bio.md), [day-of presentation slides](../skills/aaif-dayof-slides.md), [attendee reminders](../skills/aaif-attendee-reminder.md), and [recap posts](../skills/aaif-recap-post.md))[^evt-community-events-file-b33563055168-23a10754]. These require no external credentials or Google Workspace access and mandate human approval before publishing[^evt-community-events-file-b33563055168-23a10754].
- **Operations Skills**: State-modifying operational workflows interacting with external systems via Google Workspace (`gws`), Slack APIs, and Luma calendars[^evt-community-events-file-953dd2e86174-8ce1fa27]. Operations include intake queue triage, intake sheet hygiene, chapter template provisioning, and recurring monthly chapter synchronization across Slack, Drive, and CRM records[^evt-community-events-file-b33563055168-23a10754].

## Security, Secrets, and Privacy Invariants
- **Credential Isolation**: Secrets are resolved through a tiered fallback order: process environment variables, repository `.env`, and the local macOS Keychain (`aaif-slack-read-token`, `aaif-slack-write-token`, `luma-api-key`)[^evt-community-events-file-06572a96a58d-8cb799a7]. Slack write access utilizes scoped user tokens (`xoxp-`) rather than bot tokens to ensure channels reflect operator identity and prevent unattended channel presence[^evt-community-events-file-953dd2e86174-8ce1fa27].
- **Strict PII Protection**: Because the repository and CI logs are public, committing personally identifiable information (PII) is strictly prohibited[^evt-community-events-file-a54ff182c7e8-b01e6de9]. Audit logs and scratch exports are restricted to `.gitignore` paths or temporary directories (`mktemp -d`), while tests enforce synthetic fixture data and date/shape assertions rather than live operational records[^evt-community-events-file-a54ff182c7e8-b01e6de9].
- **Diagnostic Preflight**: The `aaif-check-setup` diagnostic tool performs non-destructive read-only checks across Python versions, Google sign-in status, intake sheet write permissions, Slack tokens, and Luma API connectivity[^evt-community-events-file-06572a96a58d-8cb799a7].

# References
- Toolkit Repository: `aaif/community-events`[^evt-community-events-file-b33563055168-23a10754]
- Architecture & Maintenance: `MAINTAINING.md`[^evt-community-events-file-953dd2e86174-8ce1fa27]
- Operator Guidance: `README.md`[^evt-community-events-file-b33563055168-23a10754]
- Engineering & Agent Conventions: `AGENTS.md`[^evt-community-events-file-a54ff182c7e8-b01e6de9]

[^evt-community-events-file-06572a96a58d-8cb799a7]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/CHANGELOG.md
[^evt-community-events-file-953dd2e86174-8ce1fa27]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/MAINTAINING.md
[^evt-community-events-file-a54ff182c7e8-b01e6de9]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/AGENTS.md
[^evt-community-events-file-b33563055168-23a10754]: https://github.com/aaif/community-events/blob/f46c3425e92d63c336889819e21e8af88cc4abff/README.md
