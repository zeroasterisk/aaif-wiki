---
type: skill
title: Issue Analysis Skill
description: Procedural agent skill for GitHub issue triage enforcing untrusted data
  boundaries, selective reference corpus retrieval, and sanitized reporting.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/README.md
tags:
- skill
- triage
- github
- security
- reference-retrieval
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:24:03.366091+00:00'
sources:
- id: evt-submission-analyser-file-562ca4e251fc-8c9734e5
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/README.md
  author: Manik Surtani
  last_modified: '2026-08-20T13:34:39+10:00'
- id: evt-submission-analyser-file-6ae19f00f4c0-5634c5c6
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/threat-model.md
  author: Manik Surtani
  last_modified: '2026-08-20T13:34:39+10:00'
---

# Overview
The Issue Analysis skill guides automated triage agents in evaluating GitHub issue submissions against project requirements, historical precedent, and architectural constraints.[^evt-submission-analyser-file-562ca4e251fc-8c9734e5][^evt-submission-analyser-file-6ae19f00f4c0-5634c5c6] Operating within sandboxed runners, it evaluates untrusted issue titles, bodies, and comments while adhering to strict read-only constraints.[^evt-submission-analyser-file-6ae19f00f4c0-5634c5c6]

Related resources include the [Submission Analyser](../resources/submission-analyser.md).

# Architecture / Specification
The skill integrates project-specific context through an indexed reference corpus of historical issue analyses:[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]

- **Selective Context Retrieval**: Prior to analysis, the skill parses the YAML frontmatter of historical reference files, evaluating structured metadata fields (`issue-number`, `date`, `issue-type`, `severity`, `tags`, and `components`).[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]
- **Relevance Ranking**: The skill selects the 3 to 5 most relevant analyses based on component path and tag overlap, reading only those selected files in full into the model context to ground judgments in historical precedent.[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]
- **Synthetic Precedent Guardrails**: Reference files marked with `example: true` in their frontmatter serve as format templates for dry runs and are explicitly blocked from being cited as operational precedent.[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]
- **Confidentiality and Sanitization**: The skill enforces strict pre-commit audit requirements preventing customer names, internal network hostnames, credentials, unannounced roadmap items, or embargoed security details from entering the reference corpus, as model conclusions are quoted in external publishing sinks.[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]

# Lifecycle History
Authored and maintained as part of the `aaif/submission-analyser` agent skill suite.[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]

[^evt-submission-analyser-file-562ca4e251fc-8c9734e5]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/README.md
[^evt-submission-analyser-file-6ae19f00f4c0-5634c5c6]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/threat-model.md
