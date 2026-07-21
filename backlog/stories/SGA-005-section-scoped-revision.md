---
id: SGA-005
title: Section-scoped revision tracking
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

# SGA-005 — Section-scoped revision tracking

## Requirements

**As a** teacher with Sec A and Sec B  
**I want** separate R1/R2/R3 state per section  
**So that** girls-campus sections do not share revision taps.

### Acceptance criteria

- [x] Revision doc IDs include section
- [x] listRevisions / upsertRevision accept section
