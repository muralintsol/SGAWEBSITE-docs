---
id: SGA-026
title: Keep SDLC docs git-only remove Engineering from hosting
epic: sdlc-foundation
module: sdlc
phase: release
status: done
priority: high
owner: engineering
created: 2026-07-21
updated: 2026-07-21
specs: []
adrs:
  - docs/adr/ADR-001-docs-first-sdlc.md
release: docs/releases/0.1.0.md
---

# SGA-026 — Keep SDLC docs git-only (no Firebase Engineering UI)

## Requirements

**As** the team  
**I want** backlog/specs tracked only in git (GitHub)  
**So that** Engineering is not published on the live Firebase site.

### Acceptance criteria

- [x] Remove `/admin/engineering*` routes and Admin nav link
- [x] Remove Engineering pages and `sdlcIndex` from web build
- [x] Docs/AGENTS point to GitHub links instead of hosted portal
- [x] Redeploy hosting without Engineering UI
