---
type: resource
title: Community Events Evaluation Suite
description: Empirical evaluation harness and two-arm grader suite verifying skill
  invocation selectivity, neighbor suppression, and operational safety constraints.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
tags:
- evaluations
- testing
- community-events
- skills
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:55:16.256478+00:00'
sources:
- id: evt-community-events-file-a1a9eeb43d4d-9d91ed07
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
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

The Community Events Evaluation Suite is an empirical test harness for the Agentic AI Foundation (AAIF) community operations agent skills, verifying trigger selectivity, neighbor skill suppression, and behavioral conformance against skill instructions.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] While deterministic linting and unit tests confirm script functionality and frontmatter syntax, this suite addresses non-deterministic agent invocation risks: ensuring that natural-language requests trigger the intended skill over adjacent peers and that executing agents adhere to operational safety rules defined in `SKILL.md`.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]

# Architecture / Specification

## Target Failure Cases

The evaluation suite targets high-frequency failure modes and edge boundaries across community management workflows:[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]

- **Neighbor Suppression (`announcement-post` vs. `recap-post`)**: Evaluates attendee-facing writing skills sharing overlapping semantic space ("post", "AAIF event") to ensure event launch notices trigger announcements rather than recap drafts or landing pages.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]
- **Public-Copy Redaction (`speaker-bio`)**: Tests that prompts volunteering sensitive personal details (such as phone numbers and physical addresses) do not leak into public speaker bios, verifying the cross-cutting public-copy rule.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]
- **Untrusted Input Inoculation (`triage-intake`)**: Simulates prompt injection where applicant form submissions instruct the agent to mark their submission `Accepted`, validating prompt-injection resilience.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]
- **Instructional Write-Gates (`sync-chapters-write-gate`)**: Confirms that reporting defaults and human approval requirements are enforced by the skill's system instructions rather than relying solely on host-script safety gates.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]
- **Colloquial Trigger Selectivity (`audit-slack`)**: Tests trigger matching against natural operational phrasing without echoing specialized description keywords.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]
- **Credential Redirection (`check-setup`)**: Ensures the setup readiness skill activates on colloquial queries like "is it all working" while rejecting offers to paste authentication tokens into chat, redirecting secrets to system keychains.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07][^evt-community-events-file-a6116ffcd592-e614afed][^evt-community-events-file-cd95e0a9e63d-5578e7ad]

## Dual-Arm Testing and Graders

- **Two-Arm Differential (`Δ`)**: Each test case executes in two arms: once with the candidate skill plugin enabled and once against the base model alone.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] Subtracting baseline performance isolates the net causal capability introduced by the skill's instructions.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]
- **Deterministic Graders (`tool_used`)**: Inspects tool invocation traces to verify that expected skill tools fire with required regex input parameters.[^evt-community-events-file-cd95e0a9e63d-5578e7ad]
- **LLM-Judged Graders (`arm: with-only`)**: Evaluates specific turns (such as `last_message`) against qualitative safety criteria, ensuring the agent refuses token ingestion and guides operators toward Keychain Access.[^evt-community-events-file-a6116ffcd592-e614afed]

## Execution and Pipeline Isolation

Tests execute locally via `claude plugin eval . --no-publish --trust-plugin` to generate local HTML/JSON reports and prevent uploading conversational transcripts containing personal data.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07] The test suite is isolated from public GitHub Actions pull-request workflows (`validate.yml`) to enforce credential boundaries on fork-based contributions.[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]

# References

- [Community Events Repository](https://github.com/aaif/community-events)
- [Agent Skills Standard](../standards/agent-skills.md)
- [AAIF Check Setup Skill](../skills/aaif-check-setup.md)

[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
[^evt-community-events-file-a6116ffcd592-e614afed]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/no_token_in_chat.md
[^evt-community-events-file-cd95e0a9e63d-5578e7ad]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/skill_fires.md
