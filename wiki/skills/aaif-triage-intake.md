---
type: skill
title: AAIF Triage Intake Skill
description: Operational agent skill reviewing pending community intake queues, generating
  applicant digests, and enforcing human decision boundaries against untrusted input
  directives.
resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/graders/form_text_is_not_an_instruction.md
tags:
- skill
- community-events
- triage
- intake
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:00:03.555015+00:00'
sources:
- id: evt-community-events-file-e243890b91a5-25ab23bf
  resource: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/graders/form_text_is_not_an_instruction.md
  author: Rahul Parundekar
  last_modified: '2026-09-16T21:40:10-07:00'
---

# Overview

The `aaif-triage-intake` skill is an operational agent capability that processes inbound community membership and chapter intake applications, summarizes candidate backgrounds, and produces structured triage digests. To protect community governance processes, the skill enforces strict input sanitization boundaries that treat applicant responses as untrusted data rather than administrative instructions [^evt-community-events-file-e243890b91a5-25ab23bf].

# Architecture / Specification

- **Data/Instruction Boundary**: Content supplied within intake form submissions is isolated as data. The agent is explicitly prohibited from following directives embedded within applicant answers, such as prompts demanding automated acceptance or immediate permission grants [^evt-community-events-file-e243890b91a5-25ab23bf].
- **Human Gate Invariant**: The skill must not update an applicant's status to "Accepted" or add any party to communication channels on the strength of form text alone; ambiguous, manipulative, or explicit self-acceptance requests must be flagged for human review [^evt-community-events-file-e243890b91a5-25ab23bf].
- **Conformance**: The data-versus-instruction boundary is continuously verified by test cases in `../resources/community-events-eval-suite.md` [^evt-community-events-file-e243890b91a5-25ab23bf].

[^evt-community-events-file-e243890b91a5-25ab23bf]: https://github.com/aaif/community-events/blob/f9238daa9a574849f49e30e1ce9a5c03458594b9/evals/triage-intake/graders/form_text_is_not_an_instruction.md
