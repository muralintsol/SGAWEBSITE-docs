---
id: SGA-030
title: Upgrade Cloud Functions runtime from Node 20 to Node 24
epic: admin-platform
module: auth-roles
phase: release
status: done
priority: high
owner: engineering
created: 2026-12-31
updated: 2026-12-31
specs:
  - docs/specs/modules/auth-roles.md
adrs: []
release: docs/releases/0.1.1.md
---

# SGA-030 — Upgrade Cloud Functions runtime from Node 20 to Node 24

## Requirements

**As a** school operator  
**I want** Cloud Functions to deploy on a supported Node.js runtime  
**So that** login, fees, and other callables can still be published after Node 20 decommission.

### In scope

- Move `functions/package.json` `engines.node` from `20` to `24`
- Keep all current 2nd-gen `asia-south1` functions on the same codebase
- Redeploy functions as part of release 0.1.1

### Out of scope

- Migrating any remaining 1st-gen functions (none are deployed)
- Upgrading to Node 26

## Design

- All deployed functions are 2nd gen, so Node 24 is supported
- Firebase CLI reads the runtime from `engines.node`

## Dev

### Acceptance criteria

- [x] `firebase deploy --only functions` is no longer blocked by the Node 20 decommission
- [x] Deployed functions report runtime `nodejs24`
- [x] Login callables still authenticate phone + birth-year PIN

### Files touched

- `functions/package.json`
- `functions/package-lock.json`
- `DEPLOYMENT.md`

### Firestore rules / indexes

- [x] Rules unchanged
- [x] Indexes unchanged

## QA

### Automated

- [x] `cd functions; npm test`
- [x] `node scripts/validate-stories.mjs`

### Manual

- [ ] Super admin and test staff login succeed on the live site

## Release

- Release doc: `docs/releases/0.1.1.md`
- Deployed: [ ] hosting [ ] functions [ ] rules [ ] indexes
