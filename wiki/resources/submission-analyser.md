---
type: resource
title: Submission Analyser
description: Headless GitHub Actions triage agent built on Flue 2.0 that analyzes
  issue proposals via GitHub Copilot without repository write access.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/secrets.md
tags:
- tooling
- ci-cd
- github-actions
- copilot
- triage
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T19:22:53.241770+00:00'
sources:
- id: evt-submission-analyser-file-973b5680342c-d651657e
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/secrets.md
  author: Manik Surtani
  last_modified: '2026-08-20T17:10:18+10:00'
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
Submission Analyser is an automated, headless GitHub Actions triage agent designed to evaluate project proposals and community issue submissions across repositories using Flue 2.0 and GitHub Copilot inference[^evt-submission-analyser-file-973b5680342c-d651657e]. Running strictly with read-only repository permissions (`contents: read`), the agent processes issue content, writes analysis reports directly to Google Docs, and posts notifications via Discord webhooks without retaining write access to target repositories[^evt-submission-analyser-file-973b5680342c-d651657e].

# Architecture / Specification
The agent operates an inference pipeline restricted exclusively to the GitHub Copilot provider[^evt-submission-analyser-file-4a20043f76a6-7597f83c]. All configured models follow the `<provider-id>/<model-id>` specifier format, typically configuring `github-copilot/claude-opus-4.7` as the primary model and `github-copilot/gpt-5.4` as fallback[^evt-submission-analyser-file-973b5680342c-d651657e][^evt-submission-analyser-file-4a20043f76a6-7597f83c]. Environment assertions reject non-Copilot providers at startup, preventing arbitrary external API routing and ensuring compliance with organizational data handling bounds[^evt-submission-analyser-file-4a20043f76a6-7597f83c].

Model invocation within GitHub Actions workflows utilizes an ephemeral `GITHUB_TOKEN` minted with `copilot-requests: write` permissions[^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73]. Copilot inference endpoints do not accept raw personal access tokens (PATs) or GitHub App server-to-server tokens directly, rejecting them with 400 Bad Request errors; the runtime conducts a short-lived token exchange against `https://api.github.com/copilot_internal/v2/token` presenting specific editor headers[^evt-submission-analyser-file-4a20043f76a6-7597f83c]. The automated probe suite (`probe-copilot.yml`) validates the workflow token's Copilot entitlement via non-billing read requests prior to execution[^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73].

Cross-repository analysis is governed through the `TARGET_REPOSITORY` variable, ensuring the analyzer processes designated upstream repositories rather than inferring scope from the runner's host repository[^evt-submission-analyser-file-973b5680342c-d651657e].

# Lifecycle History
Maintained under active development in the `aaif/submission-analyser` repository as an operational triage utility, demonstrating secure credential minimization and token exchange handling within CI/CD automation[^evt-submission-analyser-file-973b5680342c-d651657e][^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73].

# References
- Triage runtime: Flue 2.0
- Credential reference: `docs/secrets.md` and `docs/models.md` in `aaif/submission-analyser`

[^evt-submission-analyser-file-31e1ac583aa4-9cc8bb73]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/probe-copilot.yml
[^evt-submission-analyser-file-4a20043f76a6-7597f83c]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/models.md
[^evt-submission-analyser-file-973b5680342c-d651657e]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/docs/secrets.md
