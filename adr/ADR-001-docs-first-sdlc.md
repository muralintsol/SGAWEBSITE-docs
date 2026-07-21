---
id: ADR-001
title: Docs-first SDLC (git as source of truth)
status: accepted
date: 2026-07-21
deciders: [engineering]
---

# ADR-001 — Docs-first SDLC (git as source of truth)

## Context

The SGA monorepo grew large (web, Cloud Functions, Android). Work was progressing in random order without a shared backlog, specs, or agent guardrails.

## Decision

Adopt **docs-first** spec-driven development:

1. Stories, epics, module specs, ADRs, and releases live under `docs/` in git.
2. Cursor rules and skills enforce story-first implementation.
3. Browse docs on **GitHub** (not a Firebase-hosted Engineering app). See SGA-026.
4. Full SDLC phases (requirements → ops) are tracked on each story.

## Consequences

### Positive

- Ordered backlog; agents have clear specs.
- No extra Firebase surface for internal docs.

### Negative / trade-offs

- Status updates require git edits.
- Team must keep INDEX.md and story files in sync (validated by script).

## Alternatives considered

- Admin Engineering portal on Firebase — tried then removed (SGA-015 → SGA-026); git/GitHub preferred.
- External Jira only — rejected for agent/local workflow friction.
