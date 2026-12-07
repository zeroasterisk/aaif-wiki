---
type: resource
title: Fabric
description: Recovery layer for coding agents preserving job identity, workspace checkpoints,
  and attempt fencing across worker failures.
resource: https://github.com/aaif/project-proposals/issues/78
tags:
- recovery
- coding-agents
- checkpointing
- sandbox-proposal
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-07T10:47:47.691021+00:00'
sources:
- id: evt-project-proposals-issue-78
  resource: https://github.com/aaif/project-proposals/issues/78
  author: EfeDurmaz16
  last_modified: '2026-12-03T18:56:49+00:00'
---

# Overview
Fabric is an open-source recovery and persistence layer under the MIT license that maintains stable job identities and acknowledged workspace checkpoints across AI coding agent worker replacements and coordinator restarts [^evt-project-proposals-issue-78]. It ensures that retired agent execution attempts cannot publish conflicting updates to an execution target [^evt-project-proposals-issue-78].

# Architecture / Specification
Fabric decouples workspace state recovery and attempt fencing from underlying runtime harnesses [^evt-project-proposals-issue-78]:
- **Stable Job Identity**: Maintains persistent job references across process retries, coordinator restarts, and heterogeneous worker handoffs [^evt-project-proposals-issue-78].
- **Workspace State Checkpoints**: Captures and restores Git HEAD references, index states, worktrees, and untracked file bytes across isolated runner sandboxes [^evt-project-proposals-issue-78].
- **Publication Authority and Fencing**: Implements attempt-level fencing to reject stale or delayed results submitted by retired workers after a replacement worker has been spawned [^evt-project-proposals-issue-78].
- **Harness Integration**: Integrates with agent harnesses such as [goose](../resources/goose.md) via the [Agent Client Protocol](../standards/agent-client-protocol.md) (ACP), validating recovery separately from native session continuation [^evt-project-proposals-issue-78].

# Lifecycle History
Fabric submitted an application for AAIF Sandbox status in project-proposals issue #78 [^evt-project-proposals-issue-78].

[^evt-project-proposals-issue-78]: https://github.com/aaif/project-proposals/issues/78
