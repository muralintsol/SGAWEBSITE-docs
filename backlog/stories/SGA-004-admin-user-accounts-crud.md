---
id: SGA-004
title: Admin user accounts CRUD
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
  - docs/specs/modules/auth-roles.md
adrs: []
release: docs/releases/0.1.0.md
---

# SGA-004 — Admin user accounts CRUD

## Requirements

**As an** admin  
**I want** list/edit/delete/create staff accounts without a campus slug field  
**So that** duplicates and login failures are avoidable.

### Acceptance criteria

- [x] Dashboard user list + edit (optional PIN) + delete
- [x] Canonical phone doc ID for login
