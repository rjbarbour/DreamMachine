---
id: TASK-033
title: Align the Backlog.md configuration and delivery flow with the tracked-work SOP
status: To Do
assignee: []
created_date: '2026-12-30T20:40:11Z'
labels:
  - infra
milestone: m-0
dependencies: []
priority: medium
ordinal: 33000
workflow_history:
  - at: '2026-12-30T20:40:12Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Differences found on 2026-12-30 between this project and the owner's SOPs: (1) the tracker config is backlog/config.yml where the adoption SOP expects a root backlog.config.yml; (2) the task prefix is the default TASK where the SOP expects a short project prefix; (3) statuses are To Do, In Progress, Done where the SOP uses Shaping, Ready, In Progress, Review, Done; (4) about twenty tasks were worked on one long-lived branch and marked Done before integration to main, where the SOP requires one branch and pull request per task and Done only after merge; (5) only pull request 1 (February 2026) has ever been merged, so main lacks all work since. Each of these changes history, identifiers or bulk status, which the SOP classes as a consequential change needing owner review (route BP-04).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The owner has decided, for each of the five differences, whether to align or record an exception as a Backlog decision
- [ ] #2 The accumulated branch is integrated to main through a reviewed pull request, or split as the owner directs
- [ ] #3 Tasks marked Done before integration are re-verified against main after the merge
<!-- AC:END -->
