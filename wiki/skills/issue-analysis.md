---
type: skill
title: Issue Analysis Skill
description: Progressively disclosed agent skill guiding Flue 2.0 agents through structured
  issue evaluation against historical reference analyses and template constraints.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/DESIGN.md
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T09:49:25.998729+00:00'
sources:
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

The Issue Analysis Skill is a modular agent capability designed for the [Submission Analyser](../resources/submission-analyser.md) runner under Flue 2.0.[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec] Packaged in accordance with the [Agent Skills standard](../standards/agent-skills.md), the skill instructs LLM agents on how to evaluate newly opened repository issues, compare them against synthetic and historical issue reviews, and format findings into standard report templates.[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec][^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]

The skill operates via progressive disclosure: mounting it via `useSkill()` incurs a single summary catalog line in the model's system prompt, reserving full prompt instructions and reference files until the agent activates the skill and reads supporting assets on demand.[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec]

# Architecture / Specification

### Asset Structure

The skill is organized within `src/skills/issue-analysis/` containing:
- `SKILL.md`: Declarative metadata and operational instructions validated by `flue run` at load time before any model invocation occurs.[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]
- `template.md`: Normative Markdown schema dictating report sections, summary matrices, and risk classifications.[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]
- `references/`: Synthetic and curated historical analyses covering bug reports, feature proposals, and security vulnerability submissions used as few-shot baselines.[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]

### Context Management and Progressive Disclosure

To minimize token expenditure and avoid context window pollution:
1. The system prompt contains only the skill name and high-level description.[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec]
2. Upon invocation, the model emits an `activate_skill` tool call to retrieve procedural rules from `SKILL.md`.[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec]
3. Reference reviews in `references/` remain unloaded on disk until the agent explicitly issues file read operations for analogous problem domains.[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec]

### Output Schema and Injection Telemetry

The structured output emitted by the skill requires explicit injection handling fields:
- `injectionSuspected` (`boolean`): High-confidence indicator denoting that the issue body contained adversarial jailbreak or prompt injection patterns.[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]
- `injectionNotes` (`string`): Explanatory analysis characterizing observed adversarial instructions, converting silent hijacking into auditable triage evidence.[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]

# Lifecycle History

- **2026-07-31**: Transitioned from Flue 1.0 static agent definitions to Flue 2.0 explicit `useSkill()` mounting.[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec]
- **2026-08-19**: Integrated synthetic reference exemplars, schema-level injection tracking, and pre-run `SKILL.md` syntax validation.[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]

[^evt-submission-analyser-file-3dc5dd454e08-fa24a9ec]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/DESIGN.md
[^evt-submission-analyser-file-5c6a1301c6b5-a75aa6c4]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/TODO.md
