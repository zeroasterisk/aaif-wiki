---
type: skill
title: Community Event Operations
description: Operational agent skill suite and runtime architecture managing AAIF
  chapter lifecycles, data directory synchronization, and event tracker workflows.
resource: https://github.com/aaif/community-events/pull/69
tags:
- community
- events
- operations
- skills
- automation
status: draft
generated:
  by: agent:aaif-wiki-curator/gemini-3.8-flash
  at: '2026-12-21T20:08:03.147180+00:00'
sources:
- id: evt-community-events-pr-69
  resource: https://github.com/aaif/community-events/pull/69
  author: rparundekar
  last_modified: '2026-11-12T19:19:20+00:00'
---

# Overview
The Community Event Operations skill suite provides automated tooling and runtime procedures for managing Agentic AI Foundation regional chapters, onboarding event organizers, and synchronizing distributed chapter rosters. It powers core chapter management utilities, maintaining integrity across Google Workspace assets, Drive folders, and automated synchronization scripts.

# Architecture / Specification

## Chapter Capacity and Scalability Controls
The chapter lifecycle is bounded by explicit capacity limits enforced across operational scripts:
- **Chapter Ceiling**: The global chapter limit (`CHAPTER_CAP`) regulates active chapters and directory expansion, raised from 100 to 125 chapters [^evt-community-events-pr-69].
- **Folder and Feed Provisioning**: Provisioning routines (`create_chapter.py`) and sync scripts (`sync_chapters.py`) evaluate live chapter counts against `CHAPTER_CAP` before initializing regional assets or accepting organizer candidates [^evt-community-events-pr-69].
- **Expansion Accommodations**: Raising the cap to 125 accommodated accepted organizer onboarding for emerging municipal chapters including Columbus and Philadelphia without requiring the retirement of existing active communities [^evt-community-events-pr-69].

## Integration with Subordinate Skills
Community Event Operations orchestrates several targeted sub-skills:
- [aaif-create-chapter](../skills/aaif-create-chapter.md): Initializes folder hierarchies and template branding once capacity checks pass.
- [aaif-sync](../skills/aaif-sync.md): Reconciles chapter rosters and membership feeds against the master tracker.

# Lifecycle History
- **PR #69**: Raised the maximum active chapter threshold (`CHAPTER_CAP`) from 100 to 125 to support newly accepted chapters [^evt-community-events-pr-69].

[^evt-community-events-pr-69]: aaif/community-events PR #69, "feat(chapters): raise the chapter cap from 100 to 125".
