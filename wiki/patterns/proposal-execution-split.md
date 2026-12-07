---
type: pattern
title: Proposal-Execution Split Pattern
description: Architectural governance pattern separating intent generation, authorization,
  and execution while requiring explicit principal identity inputs.
resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
tags:
- governance
- patterns
- workflows
- security
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:46:43.453972+00:00'
sources:
- id: evt-wg-workflows-and-process-integration-pr-66
  resource: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
  author: smcd
  last_modified: '2026-12-03T05:28:06+00:00'
---

# Overview

The Proposal-Execution Split pattern isolates the generation of an operational intent from its policy evaluation and downstream runtime execution [^evt-wg-workflows-and-process-integration-pr-66]. By establishing strict separation between agent planning and action dispatch, workflows ensure that proposed actions cannot be executed directly by the proposing agent without passing through an authorized policy decision point [^evt-wg-workflows-and-process-integration-pr-66].

Under proposed refinements, policy evaluation explicitly treats the parties for whom a run acts—specifically the accountable principal and the person or entity directing the agent—as required input parameters [^evt-wg-workflows-and-process-integration-pr-66]. Any evaluation where represented parties are missing or unresolved fails closed by default, preventing execution without valid delegated authority [^evt-wg-workflows-and-process-integration-pr-66].

# Architecture / Specification

The pattern introduces distinct boundaries between intent proposal, decisioning, and execution:

- **Intent Proposal**: The agent constructs a candidate payload detailing proposed actions and parameters without holding execution privileges.
- **Policy Evaluation**: An independent Policy Decision Point evaluates candidate proposals against versioned policies, evaluating required contextual inputs including the principal and the directing party [^evt-wg-workflows-and-process-integration-pr-66]. If any required authority or represented party is omitted, the decision fails closed [^evt-wg-workflows-and-process-integration-pr-66].
- **Execution Dispatch**: Upon successful verification, an execution runner triggers target systems using bounded credentials never exposed to the proposing agent.

# Lifecycle History

Originally framed as a foundational runtime pattern within the Workflows and Process Integration Working Group, PR #66 introduced explicit invariant requirements ensuring represented parties are mandatory decision inputs rather than defaulting to permissive execution [^evt-wg-workflows-and-process-integration-pr-66].

# References

- [../taxonomy/mandate.md](../taxonomy/mandate.md)
- [../taxonomy/principal.md](../taxonomy/principal.md)
- [../patterns/human-approval-gate.md](../patterns/human-approval-gate.md)
- [../working-groups/workflows-and-process-integration.md](../working-groups/workflows-and-process-integration.md)

[^evt-wg-workflows-and-process-integration-pr-66]: https://github.com/aaif/wg-workflows-and-process-integration/pull/66
