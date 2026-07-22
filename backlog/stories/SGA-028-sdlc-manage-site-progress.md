---
id: SGA-028
title: Local and GitHub SDLC manage site with progress board
epic: sdlc-foundation
module: sdlc
phase: release
status: done
priority: high
owner: engineering
created: 2026-07-22
updated: 2026-07-22
specs: []
adrs:
  - docs/adr/ADR-001-docs-first-sdlc.md
release: ""
---

# SGA-028 — Local and GitHub SDLC manage site with progress board

## Requirements

**As** the team  
**I want** a local + GitHub Pages site to manage SDLC process, docs, and story progress  
**So that** we can see status and follow the process without a Firebase Engineering UI.

### In scope

- Auto-generated progress board from story frontmatter
- Process page describing how to manage backlog/docs
- Local static server for `docs/`
- Links from docs home; mirror publishes to GitHub Pages

### Out of scope

- Firebase-hosted Engineering portal
- Write-back / editing UI (edits stay in markdown + git)

### Acceptance criteria

- [x] `node scripts/build-sdlc-progress.mjs` generates progress board + JSON
- [x] Manage/progress pages browseable on Pages and locally
- [x] `node scripts/serve-sdlc-docs.mjs` serves docs locally
- [x] Docs README / home link to Progress and Process
- [x] validate-stories still passes
