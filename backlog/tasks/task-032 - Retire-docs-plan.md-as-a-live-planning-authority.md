---
id: TASK-032
title: Retire docs/plan.md as a live planning authority
status: To Do
assignee: []
created_date: '2026-12-30T20:40:11Z'
labels:
  - docs
milestone: m-0
dependencies: []
priority: medium
ordinal: 32000
workflow_history:
  - at: '2026-12-30T20:40:11Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
docs/plan.md holds milestones, risks and a prior-art summary alongside the Backlog.md tracker. The control-plane standard does not allow a plan or roadmap file to remain a live authority beside the tracker, and main's README (commit 6c0517d) assigns the strategic roadmap and literature synthesis to the WBE repository. The file was marked as a dated planning record on 2026-12-30; its content still needs migrating by concern. Needs the owner to authorise the migration and say which parts move to the WBE repository.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Milestone exit criteria and risks live in Backlog.md milestone records, task notes or a Backlog document, verified against the file
- [ ] #2 The prior-art summary and references/notes are either cross-linked from or moved to the WBE repository as the owner decides, with no duplicate live copy
- [ ] #3 docs/plan.md is deleted or frozen as explicitly historical with a pointer to the tracker
<!-- AC:END -->
