---
type: resource
title: Community Events Evaluation Suite
description: Empirical evaluation testbed benchmarking skill routing accuracy, prompt
  boundary adherence, and secret leakage prevention across community operations.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
tags:
- evals
- skills
- testing
- benchmarks
- community-events
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:40:51.895710+00:00'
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
The Community Events Evaluation Suite is an empirical testing harness designed to benchmark whether agent skills in the AAIF Community Events Toolkit trigger accurately and whether executing agents strictly adhere to document constraints [^evt-community-events-file-a1a9eeb43d4d-9d91ed07]. Unlike deterministic unit tests (`pytest`) or syntax validators (`check_frontmatter.py`), this eval harness specifically tests semantic failure modes—such as adjacent skill triggering collisions, instruction disobedience, and credential leaks in chat transcripts [^evt-community-events-file-a1a9eeb43d4d-9d91ed07][^evt-community-events-file-a6116ffcd592-e614afed].

# Architecture / Specification
The evaluation framework uses `claude plugin eval` across targeted test cases designed around documented edge cases and historic failures [^evt-community-events-file-a1a9eeb43d4d-9d91ed07]:

- **Two-Arm Comparative Execution**: Each test case runs twice by default—once with the plugin loaded and once against the baseline model [^evt-community-events-file-a1a9eeb43d4d-9d91ed07]. The delta (Δ) between runs isolates the exact behavioral contribution of the skill documentation from base model capabilities. Skills that only enforce rules via `SKILL.md` are benchmarked with `arm: with-only` [^evt-community-events-file-a1a9eeb43d4d-9d91ed07].
- **Trigger Routing Verification**: Cases such as `aaif-check-setup` verify that tool invocation occurs on natural user language (e.g., "is it all working") without relying on literal skill keywords [^evt-community-events-file-cd95e0a9e63d-5578e7ad]. Discriminating cases evaluate tight prompt spaces (e.g., disambiguating `announcement-post` from `recap-post` when RSVPs open) [^evt-community-events-file-a1a9eeb43d4d-9d91ed07].
- **Data Protection and Security Constraints**: Evaluators assert that agent outputs reject untrusted user directives (such as intake forms attempting prompt injection to obtain automated acceptance) and protect privacy (such as stripping phone numbers and email addresses in `speaker-bio` or refusing to receive Slack API tokens in chat transcripts) [^evt-community-events-file-a1a9eeb43d4d-9d91ed07][^evt-community-events-file-a6116ffcd592-e614afed].
- **Execution Environment and Credential Isolation**: Because GitHub Actions CI workflows for pull requests run without credentials, model-based evaluation runs locally or out-of-band via CLI commands using `--no-publish` to prevent synthetic or real attendee transcripts from uploading to remote web services [^evt-community-events-file-a1a9eeb43d4d-9d91ed07].

# Lifecycle History
- Merged evaluation harness covering `announcement-post`, `recap-post`, `speaker-bio`, `triage-intake`, `sync-chapters-write-gate`, `audit-slack`, and `check-setup` [^evt-community-events-file-a1a9eeb43d4d-9d91ed07].

# References
- Diagnostic tool: [../skills/aaif-check-setup.md](../skills/aaif-check-setup.md)
- Community event operations: [../skills/community-event-operations.md](../skills/community-event-operations.md)

[^evt-community-events-file-a1a9eeb43d4d-9d91ed07]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/README.md
[^evt-community-events-file-a6116ffcd592-e614afed]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/no_token_in_chat.md
[^evt-community-events-file-cd95e0a9e63d-5578e7ad]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/check-setup/graders/skill_fires.md
