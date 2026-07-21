---
id: SGA-011
title: Firestore plan and revision ownership rules
epic: admin-platform
module: firestore-security
phase: ops
status: done
priority: high
owner: engineering
created: 2026-07-21
updated: 2026-07-21
specs:
  - docs/specs/modules/firestore-security.md
adrs: []
release: docs/releases/0.1.0.md
---

# SGA-011 — Firestore plan and revision ownership rules

## Requirements

**As the** platform  
**I want** teachers to only get their own plans and write their own revision/MCQ docs  
**So that** same-campus data is not exposed.

### Acceptance criteria

- [x] lessonPlans get = owner
- [x] revisionSessions / mcqSessions create require teacherUid + campus
