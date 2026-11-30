---
type: guideline
title: Agentic AI Security Best Practices
description: Implementation guidance and architectural controls covering secrets management,
  secure tool invocation, pre-deployment adversarial testing, and CI validation.
resource: https://github.com/aaif/wg-security-and-privacy/pull/51
tags:
- security
- guideline
- best-practices
- evaluation
- testing
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-11-30T10:38:55.340813+00:00'
sources:
- id: evt-wg-security-and-privacy-pr-51
  resource: https://github.com/aaif/wg-security-and-privacy/pull/51
  author: MatthewKhouzam
  last_modified: '2026-11-23T15:34:56+00:00'
- id: evt-wg-security-and-privacy-pr-52
  resource: https://github.com/aaif/wg-security-and-privacy/pull/52
  author: GeeksikhSecurity
  last_modified: '2026-11-24T14:07:51+00:00'
---

# Overview

The Agentic AI Security Best Practices guide establishes vendor-neutral baseline engineering controls, implementation guidance, and validation frameworks to safeguard autonomous agents across development, deployment, and operational lifecycles [^evt-wg-security-and-privacy-pr-51]. It translates threat landscape analyses into actionable controls covering credential management, tool invocation boundaries, sandbox environments, and capability-driven pre-deployment adversarial testing [^evt-wg-security-and-privacy-pr-52].

# Architecture / Specification

### Matrix Consistency and Automated Validation
To prevent documentation drift between the narrative best practices guide (`deliverables/DRAFT-agentic-ai-security-best-practices-guide.md`) and the operational feature matrix (`workstreams/best-practices/security-best-practices-feature-matrix.md`), an automated Python script (`scripts/check_best_practices_consistency.py`) runs in a non-blocking GitHub Actions workflow [^evt-wg-security-and-privacy-pr-51]:
- **Link and Anchor Integrity**: Verifies all relative links and heading anchors resolve cleanly [^evt-wg-security-and-privacy-pr-51].
- **Row Identifier Structure**: Mandates hierarchical `N.N.N` row IDs matching feature matrix sections [^evt-wg-security-and-privacy-pr-51].
- **Categorical Typings**: Enforces classification across `Technology`, `Process`, or `People` categories [^evt-wg-security-and-privacy-pr-51].
- **Term Cross-Referencing**: Ensures backticked terms, tool names, durations, numbers, and tier labels cited against `[SPAA-BP-Guide]` correspond to explicit text in the guide [^evt-wg-security-and-privacy-pr-51].
- **Coverage Parity**: Warns whenever leaf sections in the guide lack corresponding rows in the matrix [^evt-wg-security-and-privacy-pr-51].

### Capability-Driven Adversarial Evaluation
Pre-deployment security evaluation requires adversarial testing defined by required test capabilities rather than transient software brand names [^evt-wg-security-and-privacy-pr-52]:
- **Required Capabilities**: Automated evaluation suites must exercise indirect prompt injection via tool response payloads, adversarial input perturbation suites, out-of-boundary tool access attempts, and repeatable versioned regression runs [^evt-wg-security-and-privacy-pr-52].
- **Evaluation Scope**: Incorporates traditional human red-teaming as well as deterministic, automated test harnesses executing against continuous integration builds [^evt-wg-security-and-privacy-pr-52].
- **Dual-Use Classification**: Classifies tools strictly by capability and authorization scope. A tool or probe is adversarial in use when executed without explicit authorization from target system owners or outside applicable laws; the identical capability executed within an authorized administrative scope constitutes an evaluation control [^evt-wg-security-and-privacy-pr-52].

# Lifecycle History

Originated within the Security & Privacy Working Group (`aaif/wg-security-and-privacy`). Automated matrix verification tooling was introduced via PR #51 [^evt-wg-security-and-privacy-pr-51]. Adversarial evaluation definitions and capability criteria were introduced via PR #52 following working group deliberations on dual-use tools and regulatory boundaries [^evt-wg-security-and-privacy-pr-52].

[^evt-wg-security-and-privacy-pr-51]: https://github.com/aaif/wg-security-and-privacy/pull/51
[^evt-wg-security-and-privacy-pr-52]: https://github.com/aaif/wg-security-and-privacy/pull/52
