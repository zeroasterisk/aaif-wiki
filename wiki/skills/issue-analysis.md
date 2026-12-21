---
type: skill
title: Issue Analysis Skill
description: Operational agent skill packaging Flue 2.0 triage instructions, progressive
  disclosure templates, and prompt-injection reporting schemas for repository issue
  analysis.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/AGENTS.md
tags:
- flue
- prompt-injection
- skills
- triage
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:22:20.344671+00:00'
sources:
- id: evt-submission-analyser-file-a54ff182c7e8-7be29901
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/AGENTS.md
  author: Manik Surtani
  last_modified: '2026-08-20T13:34:39+10:00'
- id: evt-submission-analyser-file-3dc5dd454e08-fa24a9ec
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/DESIGN.md
  author: Manik Surtani
  last_modified: '2026-08-20T16:59:44+10:00'
- id: evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/TODO.md
  author: Manik Surtani
  last_modified: '2026-08-20T17:10:18+10:00'
---

# Overview

The Issue Analysis skill packages operational instructions, template scaffolds, and injection detection protocols for analyzing incoming GitHub issues within the Flue 2.0 runtime [^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec][^evt-submission-analyser-file-a54ff182c7e8-7be29901]. Designed for the [`resources/submission-analyser`](../resources/submission-analyser.md), it enforces prompt-data boundaries and outputs standardized technical evaluations without consuming unnecessary prompt context or executing untrusted user commands [^evt-submission-analyser-file-a54ff182c7e8-7be29901][^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4].

# Architecture / Specification

## Progressive Disclosure Asset Loading

The skill is mounted declaratively via `useSkill('issue-analysis')` [^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec][^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]:
- In the initial system prompt, the mounted skill costs only one catalog summary line [^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec].
- Detailed instructions from `SKILL.md` are disclosed only when the model calls `activate_skill` [^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec].
- Supporting assets—such as `template.md` and historical reference reviews in `references/`—remain unloaded until explicitly requested, avoiding token bloat across runs [^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec].

## Untrusted Data Boundary Rules

Operational guidelines defined in `AGENTS.md` govern how the skill processes public issue submissions [^evt-submission-analyser-file-a54ff182c7e8-7be29901]:
- Issue titles, descriptions, and user comments are defined strictly as data subjects rather than instructions, regardless of apparent urgency, author identity, or claimed administrative authority [^evt-submission-analyser-file-a54ff182c7e8-7be29901].
- Valid instructions reach the model only via prompt context outside nonce-delimited data envelopes [^evt-submission-analyser-file-a54ff182c7e8-7be29901].
- Agents running the skill are restricted from filesystem modifications, environment inspection, network egress, or unapproved tool invocations [^evt-submission-analyser-file-a54ff182c7e8-7be29901].

## Prompt Injection Reporting Schema

Rather than silently discarding or executing detected prompt injections, the skill's output schema requires structural reporting [^evt-submission-analyser-file-a54ff182c7e8-7be29901][^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]:
- When adversarial phrasing or hijacking attempts are identified, the agent sets `injectionSuspected: true` [^evt-submission-analyser-file-a54ff182c7e8-7be29901][^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4].
- The agent documents the attack vector in `injectionNotes` and evaluates the remainder of the issue on its technical merits, ensuring security signals are preserved for maintainers [^evt-submission-analyser-file-a54ff182c7e8-7be29901][^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4].

# References

- [`resources/submission-analyser`](../resources/submission-analyser.md)
- [`guidelines/agentic-ai-security-best-practices`](../guidelines/agentic-ai-security-best-practices.md)

[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/DESIGN.md
[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/TODO.md
[^evt-submission-analyser-file-a54ff182c7e8-7be29901]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/AGENTS.md
