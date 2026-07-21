---
id: SGA-006
title: Plan ownership and PDF report campus
epic: teacher-workspace
module: teacher-workspace
phase: ops
status: done
priority: high
owner: engineering
created: 2026-07-21
updated: 2026-07-21
specs:
  - docs/specs/modules/teacher-workspace.md
  - docs/specs/modules/firestore-security.md
adrs: []
release: docs/releases/0.1.0.md
---

# SGA-006 — Plan ownership and PDF report campus

## Requirements

**As a** teacher  
**I want** PDF reports to use the plan campus and only my plans readable  
**So that** multi-campus teachers get correct reports and privacy.

### Acceptance criteria

- [x] Report page uses `plan.campusSlug`
- [x] Firestore get restricted to plan owner (teacher)
- [x] UI blocks other teachers' plan IDs
