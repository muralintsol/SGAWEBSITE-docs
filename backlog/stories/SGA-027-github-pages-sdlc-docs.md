---
id: SGA-027
title: GitHub Pages web view for SDLC docs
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
release: ""
---

# SGA-027 — GitHub Pages web view for SDLC docs

## Requirements

**As** the team  
**I want** a simple web site for SDLC docs on GitHub Pages  
**So that** we can browse backlog and specs in a browser without Firebase.

### Acceptance criteria

- [x] `docs/` configured for GitHub Pages (Jekyll)
- [x] Landing page with links to backlog, specs, releases
- [x] Docs README points to Pages URL
- [x] Public mirror repo `SGAWEBSITE-docs` + Pages (private repo cannot host Pages on free plan)
- [x] CI mirrors `docs/` → Pages on push to `main`

### Live URL

https://muralintsol.github.io/SGAWEBSITE-docs/
