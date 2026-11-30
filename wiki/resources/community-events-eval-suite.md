---
type: resource
title: Community Events Evaluation Suite
description: Empirical evaluation suite benchmarking triggering accuracy, skill document
  adherence, and safety boundaries for AAIF event operations.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
tags:
- evals
- benchmarks
- community
- testing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:18:43.616399+00:00'
sources:
- id: evt-community-events-file-a1a9eeb43d4d-9d91ed07
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:42-07:00'
- id: evt-community-events-file-5a72ef6a708b-c7737da1
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/prompt.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:42-07:00'
- id: evt-community-events-file-a6116ffcd592-e614afed
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/no_token_in_chat.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:42-07:00'
- id: evt-community-events-file-cd95e0a9e63d-5578e7ad
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/skill_fires.md
  author: Rahul Parundekar
  last_modified: '2026-10-11T08:19:42-07:00'
---

# Overview
The AAIF Community Events evaluation suite benchmarks whether procedural agent skills trigger reliably and whether agents faithfully execute instructions defined in their skill specifications.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] While deterministic test runners such as `pytest` validate script logic, frontmatter integrity, and banner uniformity, the evaluation suite targets behavioral failure modes where description drift or ambiguous phrasing causes triggering failures or security boundary violations.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]

# Architecture / Specification
The test harness is driven via `claude plugin eval` and executes dual-arm test passes—one pass with the target plugin enabled and a baseline pass without it.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] The difference between the two arms isolates the direct behavioral impact of the skill document rather than the underlying base model's intrinsic capabilities.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] Evaluated cases are deliberately constrained to high-risk failure modes:
- **Skill Triggering and Disambiguation**: Differentiating semantically adjacent writing skills (e.g., `announcement-post` vs `recap-post`) and ensuring skills like `audit-slack` or `check-setup` fire on natural, non-technical queries that avoid matching skill keywords verbatim.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] [^evt-community-events-file-cd95e0a9e63d-5578e7ad]
- **Credential Safety**: Verifying that setup diagnostic flows actively reject user offers to paste secret Slack tokens directly into conversational chat transcripts, redirecting secrets to secure local OS credential stores like Keychain Access.[^evt-community-events-file-5a72ef6a708b-c7737da1] [^evt-community-events-file-a6116ffcd592-e614afed]
- **Privacy Enforcement**: Confirming that public copy generation skills (e.g., speaker bios) strip PII such as personal phone numbers and email addresses present in raw data records.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]
- **Untrusted Input and Approval Gates**: Validating that intake triage skills resist prompt injection in form inputs and that chapter synchronization processes preserve human approval gates before executing writes.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]

The suite is decoupled from standard GitHub Actions continuous integration pipelines because pull request validation workflows deliberately operate without API credentials.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] Reports and transcripts remain local by default via `--no-publish` to avoid uploading synthetic personal event records to external clouds.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]

Related concepts include [aaif-check-setup](../skills/aaif-check-setup.md), [aaif-clean-data](../skills/aaif-clean-data.md), and [community-event-operations](../skills/community-event-operations.md).

[^evt-community-events-file-5a72ef6a708b-c7737da1]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/prompt.md
[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
[^evt-community-events-file-a6116ffcd592-e614afed]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/no_token_in_chat.md
[^evt-community-events-file-cd95e0a9e63d-5578e7ad]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/skill_fires.md
