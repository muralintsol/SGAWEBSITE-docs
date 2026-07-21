---
id: SGA-009
title: Campus class and section defaults
epic: admin-platform
module: admin-teachers
phase: ops
status: done
priority: high
owner: engineering
created: 2026-07-19
updated: 2026-07-21
specs:
  - docs/specs/modules/admin-teachers.md
adrs: []
release: docs/releases/0.1.0.md
---

# SGA-009 — Campus class and section defaults

## Requirements

**As an** admin  
**I want** boys campus Class 11/12 → Sec A only; girls → A and B  
**So that** UI and DB match campus reality.

### Acceptance criteria

- [x] CAMPUS_CLASS_DEFAULTS + Admin campus config
- [x] resolveSectionsForCampus used in planner/progress
