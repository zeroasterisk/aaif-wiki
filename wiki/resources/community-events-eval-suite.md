---
type: resource
title: Community Events Evaluation Suite
description: Evaluation harness and testbed benchmarking triggering accuracy, skill
  document adherence, and safety boundaries across community operations skills.
resource: https://github.com/aaif/community-events/pull/47
tags:
- evals
- skills
- testing
- benchmarks
- community-events
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:01:37.641549+00:00'
sources:
- id: evt-community-events-pr-47
  resource: https://github.com/aaif/community-events/pull/47
  author: rparundekar
  last_modified: '2026-09-17T05:27:45+00:00'
- id: evt-community-events-file-95e86f9d14bc-9418ea76
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/announcement-post/graders/skill_fires.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T22:07:16-07:00'
- id: evt-community-events-file-fa8f546a26bb-2adc4759
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/audit-slack/graders/skill_fires.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T22:07:16-07:00'
---

# Overview

The Community Events Evaluation Suite is an automated evaluation harness and testing framework in the `aaif/community-events` repository that validates prompt triggering accuracy, tool invocation boundaries, and operational safety baselines for community skills[^evt-community-events-pr-47][^evt-community-events-file-95e86f9d14bc-9418ea76]. It prevents activation regression among semantically adjacent skills and enforces strict data protection rules across operational scripts[^evt-community-events-pr-47].

# Architecture / Specification

The suite incorporates multi-faceted evaluation graders and structural linters:

- **Skill Trigger Graders:** Uses declarative markdown graders (such as `skill_fires.md`) to assert that specific skills trigger under realistic conversational prompts[^evt-community-events-file-95e86f9d14bc-9418ea76][^evt-community-events-file-fa8f546a26bb-2adc4759]. For instance, it verifies that [aaif-announcement-post](../skills/aaif-announcement-post.md) triggers for RSVP-opening scenarios without colliding into [aaif-recap-post](../skills/aaif-recap-post.md)[^evt-community-events-file-95e86f9d14bc-9418ea76], and tests that compressed descriptions like [aaif-audit-slack](../skills/aaif-audit-slack.md) preserve accurate triggering against colloquial phrasing[^evt-community-events-file-fa8f546a26bb-2adc4759].
- **PII and Redaction Drift Guards:** Enforces centralized redaction logic (`redact.py`) paired with an AST linter (`check_no_local_redaction.py`) to prevent individual skills from carrying independent or drifting email and address masking routines[^evt-community-events-pr-47].
- **Specification Banner Invariants:** Enforces byte-identical legal and operational header banners across all standalone `SKILL.md` documents to ensure policy governance travels with skills exported to external hosts[^evt-community-events-pr-47].

# Lifecycle History

Expanded in pull request #47 to eliminate duplicate utility scripts, repair Google Workspace API retry failure modes, and establish standardized evaluation graders across the foundation's event automation repository[^evt-community-events-pr-47].

[^evt-community-events-file-95e86f9d14bc-9418ea76]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/announcement-post/graders/skill_fires.md
[^evt-community-events-file-fa8f546a26bb-2adc4759]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/audit-slack/graders/skill_fires.md
[^evt-community-events-pr-47]: https://github.com/aaif/community-events/pull/47
