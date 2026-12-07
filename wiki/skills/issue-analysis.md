---
type: skill
title: GitHub Issue Analysis Skill
description: Triage agent skill executing issue evaluations through frontmatter-matched
  few-shot corpus retrieval and prompt injection detection.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/README.md
tags:
- skills
- triage
- prompt-injection
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:49:33.856522+00:00'
sources:
- id: evt-submission-analyser-file-562ca4e251fc-8c9734e5
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/README.md
  author: Manik Surtani
  last_modified: '2026-08-20T13:34:39+10:00'
---

# Overview

The Issue Analysis skill provides automated, first-pass evaluation of incoming GitHub repository issues and community proposals [^evt-submission-analyser-file-562ca4e251fc-8c9734e5]. It reads frontmatter metadata across a corpus of past reference analyses to match 3–5 relevant historical records and inform its evaluation against project-specific criteria [^evt-submission-analyser-file-562ca4e251fc-8c9734e5].

# Architecture / Specification

- **Corpus Retrieval**: The skill inspects the YAML frontmatter (`tags` and `components`) of past analyses in `src/skills/issue-analysis/references/` to identify the most relevant cases for the issue under examination before loading their complete contents into context [^evt-submission-analyser-file-562ca4e251fc-8c9734e5].
- **Synthetic vs. Authoritative Precedents**: Synthetic sample analyses carry `example: true` frontmatter flags and warning banners, guiding format validation during cold-start phases while prohibiting the model from treating them as binding precedent [^evt-submission-analyser-file-562ca4e251fc-8c9734e5].
- **Context Sanitization & Privacy Auditing**: Reference entries require explicit contributor audits to prevent leaking credentials, internal infrastructure hostnames, customer identifiers, or embargoed security vulnerability data into public analysis summaries [^evt-submission-analyser-file-562ca4e251fc-8c9734e5].
- **Prompt Injection Defense**: Evaluates issue bodies within isolated prompt boundaries to counter adversarial authority emulation, delimiter escaping, and urgency manipulation.

# References

- [Submission Analyser](../resources/submission-analyser.md)

[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/README.md
