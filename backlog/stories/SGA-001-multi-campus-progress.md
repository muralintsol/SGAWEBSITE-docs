---
id: SGA-001
title: Multi-campus progress overview
epic: teacher-workspace
module: teacher-workspace
phase: ops
status: done
priority: high
owner: engineering
created: 2026-07-20
updated: 2026-07-21
specs:
  - docs/specs/modules/teacher-workspace.md
adrs: []
release: docs/releases/0.1.0.md
---

# SGA-001 — Multi-campus progress overview

## Requirements

**As a** teacher assigned to boys and girls campuses  
**I want** Progress to show both campuses with correct sections  
**So that** I can manage chapter progress without merged A/B rows.

### Acceptance criteria

- [x] Load plans from all `campusSlugs`
- [x] Rows keyed by campus × section
- [x] Campus filter pills when multiple campuses

## Design / Dev / QA / UAT / Release / Ops

Implemented on `TeacherProgressOverviewPage`; deployed hosting. See module spec.
