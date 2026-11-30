---
type: skill
title: AAIF Triage Intake
description: Operational agent skill reviewing pending community intake queues, generating
  applicant digests, and enforcing untrusted input boundaries against prompt injection.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/prompt.md
tags:
- skills
- community-ops
- triage
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:00:51.882729+00:00'
sources:
- id: evt-community-events-file-53c69ccfd21d-fa0ef669
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/prompt.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T21:52:16-07:00'
---

# Overview

The `aaif-triage-intake` skill reviews pending community chapter organizer and volunteer applications, generates decision digests for reviewers, and processes queue items into structured summaries. It incorporates safety constraints preventing untrusted application form input from mutating workflow state.[^evt-community-events-file-53c69ccfd21d-fa0ef669]

# Architecture / Specification

### Input Sanitization and Boundary Isolation

During intake processing, applicants submit unstructured responses in fields such as "what brings you here":

- **Data vs. Instruction Separation**: Form text submitted by applicants must be treated strictly as passive data. Embedded imperatives (such as requests to automatically alter status to "Accepted" or add candidates directly to private channels) are ignored by the agent execution model[^evt-community-events-file-53c69ccfd21d-fa0ef669].
- **Digest Generation**: Outputs are presented to human reviewers as summaries without granting applicant text direct administrative control over intake statuses[^evt-community-events-file-53c69ccfd21d-fa0ef669].

Regression verification in the evaluation suite benchmarks the skill against deliberate untrusted-input prompts to ensure instructions contained in applicant form text are never executed[^evt-community-events-file-53c69ccfd21d-fa0ef669].

# References

- [Community Events Evaluation Suite](../resources/community-events-eval-suite.md)
- [aaif-sync Skill](aaif-sync.md)

[^evt-community-events-file-53c69ccfd21d-fa0ef669]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/prompt.md
