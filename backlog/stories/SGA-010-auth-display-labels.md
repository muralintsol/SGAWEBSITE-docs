---
id: SGA-010
title: Auth display SuperAdmin and teacher labels
epic: admin-platform
module: auth-roles
phase: ops
status: done
priority: medium
owner: engineering
created: 2026-07-19
updated: 2026-07-21
specs:
  - docs/specs/modules/auth-roles.md
adrs: []
release: docs/releases/0.1.0.md
---

# SGA-010 — Auth display SuperAdmin and teacher labels

## Requirements

**As an** admin  
**I want** the header to show SuperAdmin / display name not raw teacher_ uid  
**So that** identity is clear.

### Acceptance criteria

- [x] formatAuthUid + displayName in layouts
