---
id: TASK-031
title: Adopt the AXON control-plane artefact model (profile PF-02)
status: In Progress
assignee: []
created_date: '2026-12-30T20:40:10Z'
updated_date: '2026-12-30T20:41:20Z'
field_updated_at:
  content: '2026-12-30T20:41:20.001Z'
labels:
  - docs
milestone: m-0
dependencies: []
priority: high
ordinal: 31000
workflow_history:
  - at: '2026-12-30T20:40:11Z'
    status: In Progress
  - at: '2026-12-30T20:41:20Z'
    checked: {ac: [1, 2, 3]}
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A review against the owner's Notion SOPs on 2026-12-30 (Standard: AXON Project Control-Plane Artefact Model v1.1; SOP: Tracked Work and Git Change Integration v1.4; SOP: Adopt Backlog.md CLI v1.4; Draft SOP: Repository Hygiene Cleanup v0.2) found the repository has README.md and a Backlog.md tracker but no AGENTS.md, INTENT.md or CONTEXT.md, and that CLAUDE.md holds only the tracker's generated block. The project is multi-session and knowledge-rich, so profile PF-02 is proposed; the owner has not yet confirmed the profile.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 AGENTS.md states the sole work tracker and identifier format, repository pattern, verification commands, integration branch and the SOP triggers; CLAUDE.md imports it and adds no copied rules
- [x] #2 INTENT.md and CONTEXT.md exist with the roles the standard gives them, INTENT.md marked as a draft for owner confirmation
- [x] #3 README.md points to the tracker and to the WBE programme without duplicating delivery status
- [ ] #4 The owner has confirmed profile PF-02 and the INTENT.md content
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-30: AGENTS.md, INTENT.md (draft) and CONTEXT.md written; CLAUDE.md now imports AGENTS.md above the tracker's generated block; README points to the tracker and carries the WBE section merged from main; docs/plan.md marked historical. Remaining: owner confirmation of profile PF-02 and of INTENT.md.
<!-- SECTION:NOTES:END -->
