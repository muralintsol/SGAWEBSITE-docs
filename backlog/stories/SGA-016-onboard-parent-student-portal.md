---
id: SGA-016
title: Onboard parent and student portal as-built
epic: parent-student-portal
module: parent-student-portal
phase: ops
status: done
priority: high
owner: engineering
created: 2026-07-21
updated: 2026-07-21
specs:
  - docs/specs/modules/parent-student-portal.md
adrs:
  - docs/adr/ADR-001-docs-first-sdlc.md
release: docs/releases/0.1.0.md
---

# SGA-016 — Onboard parent and student portal as-built

## Requirements

**As** engineering  
**I want** the live parent/student portal documented as a module + story  
**So that** future changes follow spec-driven SDLC.

### Acceptance criteria

- [x] Module spec `parent-student-portal.md` with routes and collections
- [x] Epic + INDEX row
- [x] Points to existing pages under `web/src/pages/parent/` and portal helpers

## Design

As-built documentation only — no behavior change.

## Dev

### Files touched

- `docs/specs/modules/parent-student-portal.md`
- `docs/backlog/epics/parent-student-portal.md`
- this story

## QA / UAT / Release / Ops

n/a (docs onboard). Spec is source for future portal work.
