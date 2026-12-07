---
type: resource
title: submission-analyser
description: Headless Flue 2.0 triage agent executing in GitHub Actions to evaluate
  public issue submissions under scoped GitHub Copilot credentials.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/probe-copilot.yml
tags:
- agent
- github-actions
- triage
- copilot
- flue
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T09:51:05.054759+00:00'
sources:
- id: evt-submission-analyser-file-31e1ac583aa4-9cc8bb73
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/probe-copilot.yml
  author: Manik Surtani
  last_modified: '2026-08-20T17:58:39+10:00'
- id: evt-submission-analyser-file-4a20043f76a6-7597f83c
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/models.md
  author: Manik Surtani
  last_modified: '2026-08-20T17:58:39+10:00'
---

# Overview
`submission-analyser` is a headless triage agent executing inside GitHub Actions workflows to classify and evaluate incoming public repository issue submissions [^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73]. Built on top of the Flue 2.0 framework, it runs automated issue evaluations while strictly locking model routing to GitHub Copilot to prevent unauthorized third-party vendor data exposure [^evt-submission-analyser-file-4a20043f76a6-7597f83c].

# Architecture / Specification
## Model Specifiers and Provider Guardrails
The agent environment enforces that all LLM calls route strictly through GitHub Copilot via programmatic checks in `requireModelCredential()` [^evt-submission-analyser-file-4a20043f76a6-7597f83c]. Model specifiers must follow the two-segment format `<provider-id>/<model-id>` with explicit dotted version numbering (for example, `github-copilot/claude-opus-4.7`) [^evt-submission-analyser-file-4a20043f76a6-7597f83c]. While maintainers configure the active model via the `FLUE_MODEL` repository variable, runtime guards prevent arbitrary fallback configurations from routing issue content to unauthorized third-party model providers [^evt-submission-analyser-file-4a20043f76a6-7597f83c].

## Authentication and Token Exchange
Copilot inference endpoints reject direct requests carrying GitHub Personal Access Tokens (PATs) or default GitHub App Server-to-Server tokens with HTTP 400 errors [^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73][^evt-submission-analyser-file-4a20043f76a6-7597f83c]. To authenticate cleanly in continuous integration, the runtime performs a two-tier authentication flow [^evt-submission-analyser-file-4a20043f76a6-7597f83c]:
1. Workflows request the `copilot-requests: write` and `contents: read` permissions, transforming the ambient `GITHUB_TOKEN` into an entitlement credential billed to the repository organization without granting write access to the repository [^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73].
2. The runtime exchanges the GitHub credential against `https://api.github.com/copilot_internal/v2/token` using standard Copilot editor headers to obtain a short-lived bearer token directed to the Copilot inference endpoints [^evt-submission-analyser-file-4a20043f76a6-7597f83c].

# Lifecycle History
The repository maintains non-billable diagnostic workflows (`probe-copilot.yml`) to test organizational billing policies, verify model endpoint reachability, and extract endpoint token exchange routes without invoking generative inference [^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73].

# References
- Triage skill definition: `../skills/issue-analysis.md`
- Agent harness control surface: `../standards/control-surfaces-for-agentic-harnesses.md`

[^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/probe-copilot.yml
[^evt-submission-analyser-file-4a20043f76a6-7597f83c]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/models.md
