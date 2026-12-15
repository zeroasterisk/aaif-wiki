---
type: skill
title: Issue Analysis Skill
description: Operational agent skill producing structured first-pass issue classifications,
  root-cause hypotheses, and maintainer action plans under strict prompt-injection
  defenses.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/SKILL.md
tags:
- skills
- triage
- issue-analysis
- security
- prompt-injection
- submission-analyser
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-15T07:00:44.474695+00:00'
sources:
- id: evt-submission-analyser-file-5a7044042daa-94e76690
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/SKILL.md
  author: Manik Surtani
  last_modified: '2026-08-19T23:05:57+10:00'
- id: evt-submission-analyser-file-5e60bc4f0771-cf90cfef
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/template.md
  author: Manik Surtani
  last_modified: '2026-08-19T23:05:57+10:00'
- id: evt-submission-analyser-file-20fc496a9225-9e278b3d
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/example-queue-duplicate-delivery.md
  author: Manik Surtani
  last_modified: '2026-08-19T23:05:57+10:00'
- id: evt-submission-analyser-file-4754a1b8e47b-9ed9890b
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/example-log-redaction-security.md
  author: Manik Surtani
  last_modified: '2026-08-19T23:05:57+10:00'
- id: evt-submission-analyser-file-6d47851ad176-ba0f0f22
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/example-config-reload-feature-request.md
  author: Manik Surtani
  last_modified: '2026-08-19T23:05:57+10:00'
---

# Overview
The `issue-analysis` skill provides an operational, read-only agent capability for triage systems such as [Submission Analyser](../resources/submission-analyser.md) to inspect, classify, and evaluate incoming GitHub issue reports[^evt-submission-analyser-file-5a7044042daa-94e76690]. Rather than issuing final authoritative decisions or modifying codebases, the skill produces an evidence-grounded first-pass analysis for repository maintainers by categorizing defect types, evaluating impact severity, verifying codebase plausibility, and matching context against hand-written historical reviews[^evt-submission-analyser-file-5a7044042daa-94e76690][^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].

The skill implements strict defensive boundaries against adversarial untrusted input, ensuring issue descriptions are treated exclusively as passive evaluation data rather than execution instructions[^evt-submission-analyser-file-5a7044042daa-94e76690].

# Architecture / Specification
The skill operates according to a four-stage assessment pipeline conforming to the [Agent Skills](../standards/agent-skills.md) specification[^evt-submission-analyser-file-5a7044042daa-94e76690]:

1. **Evidence Ingestion and Injection Isolation**: Issue text is isolated within a nonce-delimited data block[^evt-submission-analyser-file-5a7044042daa-94e76690]. The agent treats all text within the boundary as passive data. Directives attempting to override prompts, invoke arbitrary tools, reveal secrets, alter output formats, or trigger external notifications (such as broadcast mentions) are flagged via the `injectionSuspected` flag and documented in `injectionNotes` without halting the core technical analysis[^evt-submission-analyser-file-5a7044042daa-94e76690]. Reporter association metadata (`OWNER`, `MEMBER`, `CONTRIBUTOR`, `NONE`) provides context for technical depth without altering trust boundaries[^evt-submission-analyser-file-5a7044042daa-94e76690].
2. **Read-Only Codebase Grounding**: The agent inspects checked-out repository code to correlate reported symptoms against concrete source paths (e.g., `src/queue/consumer.ts` or `src/http/client.ts`) rather than abstract subsystem labels[^evt-submission-analyser-file-5a7044042daa-94e76690][^evt-submission-analyser-file-20fc496a9225-9e278b3d][^evt-submission-analyser-file-4754a1b8e47b-9ed9890b]. Invocations are strictly read-only: running network commands, build scripts, or modifying repository state is prohibited[^evt-submission-analyser-file-5a7044042daa-94e76690].
3. **Historical Corpus Consultation**: The agent inspects the `references/` directory containing human-written past issue analyses, evaluating frontmatter metadata (`tags`, `issue-type`, `severity`, `issue-number`)[^evt-submission-analyser-file-5a7044042daa-94e76690]. The agent selects the 3–5 most relevant reviews and cites only those that substantively inform the current analysis under `relatedPastIssues`, noting specific precedents, failure patterns, or prior remediation flaws[^evt-submission-analyser-file-5a7044042daa-94e76690]. Synthetic examples (such as synthetic queue duplicate deliveries or log redaction incidents) serve as structural references and are excluded from being cited as empirical project history[^evt-submission-analyser-file-5a7044042daa-94e76690][^evt-submission-analyser-file-20fc496a9225-9e278b3d][^evt-submission-analyser-file-4754a1b8e47b-9ed9890b].
4. **Structured Report Formulation**: Analyses are drafted against a standardized review schema (`template.md`)[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef]:
   - **Summary**: A self-contained, one-paragraph maintainer summary[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].
   - **Classification**: Standardized taxonomies for `Type` (`bug`, `feature-request`, `documentation`, `question`, `security`, `ambiguous`), `Severity` (`critical`, `high`, `medium`, `low`, `informational`), and `Reproducibility` (`reproducible`, `not-reproducible`, `insufficient-information`, `not-applicable`), paired with an explicit severity rationale[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].
   - **Affected components**: Concrete module or file paths identified within the repository[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].
   - **Root-cause hypotheses**: Explanatory mechanisms paired with empirical confirmation and refutation criteria[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].
   - **Suggested actions**: Prioritized maintainer next steps focusing on diagnostics, seam testing, and clarifying inquiries rather than speculative patches[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].
   - **Open questions**: Explicit information gaps required from reporters[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].
   - **Related past reviews**: Cross-referenced historical review files documenting shared lessons and precedent rationales[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].

# Lifecycle History
The `issue-analysis` skill specification and analysis templates were codified in `aaif/submission-analyser` to operationalize automated issue triage under robust prompt injection resilience and read-only execution boundaries[^evt-submission-analyser-file-5a7044042daa-94e76690][^evt-submission-analyser-file-5e60bc4f0771-cf90cfef].

[^evt-submission-analyser-file-20fc496a9225-9e278b3d]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/example-queue-duplicate-delivery.md
[^evt-submission-analyser-file-4754a1b8e47b-9ed9890b]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/references/example-log-redaction-security.md
[^evt-submission-analyser-file-5a7044042daa-94e76690]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/SKILL.md
[^evt-submission-analyser-file-5e60bc4f0771-cf90cfef]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/src/skills/issue-analysis/template.md
