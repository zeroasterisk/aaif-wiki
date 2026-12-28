---
type: resource
title: Submission Analyser
description: Headless GitHub Actions triage agent built on Flue 2.0 enforcing cross-repository
  isolation, dry-run canary verification, and multi-model fallback resilience.
resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
tags:
- github-actions
- triage
- automation
- testing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-28T20:40:54.452027+00:00'
sources:
- id: evt-submission-analyser-file-4b56c7c159ef-381bcc10
  resource: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
  author: Manik Surtani
  last_modified: '2026-09-29T10:55:53+10:00'
---

# Overview
Submission Analyser is a headless GitHub Actions triage and review agent built on the Flue 2.0 runtime that evaluates inbound community submissions against Foundation guidelines and policies.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10] Designed to operate securely across repository boundaries, it isolates untrusted issue payloads from privileged publishing operations through strict token scoping and dry-run execution pipelines.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]

# Architecture / Specification
The runtime architecture combines autonomous issue analysis with defensive CI/CD controls and active health validation:[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]

- **Model Canary Workflow**: A scheduled and dispatchable canary pipeline executes the full agent loop against fixed historical issues to detect upstream model provider drifts, endpoint contract changes, and entitlement revocations before real triage workflows fail.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]
- **Dual-Leg Matrix and Fallback Testing**: The verification harness runs an independent matrix leg for both the primary model (`github-copilot/claude-opus-4.7`) and fallback model (`github-copilot/gpt-5.4`) with `fail-fast: false`, ensuring fallback paths are continuously exercised rather than failing silently when the primary provider encounters outages.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]
- **Scoped Least-Privilege Entitlements**: Canary executions run with strict read-only repository permissions (`contents: read`, `issues: read`) and request inference via `copilot-requests: write` on GitHub's built-in workflow token rather than persistent Personal Access Tokens (PATs).[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]
- **Dry-Run Containment**: Testing runs enforce `DRY_RUN=1`, which renders and validates triage decisions while omitting outbound Google Drive, Discord, and GitHub commenting credentials, minimizing exposure windows during automated verification runs.[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]

[^evt-submission-analyser-file-4b56c7c159ef-381bcc10]: https://github.com/aaif/submission-analyser/blob/df50b968b54196c39fa1037cf2e90f359f1ea7ab/.github/workflows/canary.yml
