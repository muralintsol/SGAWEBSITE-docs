# Spec-driven development — SGA Website

Git is the **source of truth** for backlog, specs, ADRs, and releases. Cursor agents and humans follow the same workflow. There is **no** Firebase-hosted Engineering UI — browse and edit docs on GitHub.

Live product site: https://sgawebsite007.web.app · Firebase: **sgawebsite007**  
**SDLC docs site (GitHub Pages):** https://muralintsol.github.io/SGAWEBSITE-docs/  
Public mirror: https://github.com/muralintsol/SGAWEBSITE-docs · Edit source in this repo under `docs/`

## Browse docs (web view)

| What | GitHub Pages | Source (this repo) |
|------|----------------|---------------|
| Home | https://muralintsol.github.io/SGAWEBSITE-docs/ | [docs/](https://github.com/muralintsol/SGAWEBSITE/tree/main/docs) |
| **Manage board** | https://muralintsol.github.io/SGAWEBSITE-docs/manage.html | [manage.html](manage.html) |
| Progress | https://muralintsol.github.io/SGAWEBSITE-docs/progress | [progress.md](progress.md) |
| Process | https://muralintsol.github.io/SGAWEBSITE-docs/process | [process.md](process.md) |
| Backlog INDEX | https://muralintsol.github.io/SGAWEBSITE-docs/backlog/INDEX | [INDEX.md](https://github.com/muralintsol/SGAWEBSITE/blob/main/docs/backlog/INDEX.md) |
| Stories | https://muralintsol.github.io/SGAWEBSITE-docs/backlog/stories/ | [stories/](https://github.com/muralintsol/SGAWEBSITE/tree/main/docs/backlog/stories) |
| Module specs | https://muralintsol.github.io/SGAWEBSITE-docs/specs/modules/ | [modules/](https://github.com/muralintsol/SGAWEBSITE/tree/main/docs/specs/modules) |
| Releases | https://muralintsol.github.io/SGAWEBSITE-docs/releases/ | [releases/](https://github.com/muralintsol/SGAWEBSITE/tree/main/docs/releases) |

SDLC docs are **not** on Firebase. The private product repo cannot host Pages on the free plan, so docs are mirrored to the public **SGAWEBSITE-docs** repo for the web view.

## Local SDLC site

```bash
node scripts/serve-sdlc-docs.mjs
```

→ http://127.0.0.1:4090/ (manage board). Rebuild progress only:

```bash
node scripts/build-sdlc-progress.mjs
node scripts/validate-stories.mjs
```

## Quick start

1. Open [manage.html](manage.html) / [progress.md](progress.md) (or the Pages links above).
2. Pick the next story from [backlog/INDEX.md](backlog/INDEX.md).
3. Read the linked **module spec** under [specs/modules/](specs/modules/).
4. Implement against acceptance criteria; reference `SGA-###` in commits.
5. Update the story frontmatter (`phase`, `status`) as you pass each gate; rebuild progress.
6. Deploy the **product** site only per [DEPLOYMENT.md](../DEPLOYMENT.md) — never publish SDLC docs as a Firebase app.

## Mandatory workflow

```
pick story → read spec → implement → update story → QA → UAT → release → ops
```

**No feature work without a story ID** (`SGA-###`).

## SDLC phases

| Phase | Gate | Artifact in story |
|-------|------|-------------------|
| `requirements` | Problem + user value | User story, scope in/out |
| `design` | Approach approved | Spec/ADR links, data model |
| `dev` | Implementation | Files touched, rules/indexes |
| `qa` | Tests pass | Automated + manual checklist |
| `uat` | Stakeholder OK | UAT script + sign-off |
| `release` | Deployed | Release doc + deploy commands |
| `ops` | Monitoring | Metrics, rollback notes |

### Gate owners

| Gate | Owner | Artifact |
|------|-------|----------|
| Requirements | Product / admin | Story `requirements` section |
| Design | Dev + admin | Module spec + optional ADR |
| Dev | Dev / Cursor | Code + story `dev` checklist |
| QA | Dev | Tests + story test plan |
| UAT | Principal / admin | Sign-off checkbox in story |
| Release | Dev | [releases/](releases/) + Firebase **product** deploy |
| Ops | Dev | Monitoring / rollback in story |

## Directory map

| Path | Purpose |
|------|---------|
| [backlog/INDEX.md](backlog/INDEX.md) | Master backlog table |
| [backlog/epics/](backlog/epics/) | Epics |
| [backlog/stories/](backlog/stories/) | One file per story |
| [specs/modules/](specs/modules/) | Module behavior, routes, collections |
| [specs/data/](specs/data/) | Collection schemas / indexes |
| [adr/](adr/) | Architecture Decision Records |
| [releases/](releases/) | Release notes + deploy checklists |
| [templates/](templates/) | Copy-paste templates |

## Story ID convention

- Format: `SGA-###` (sequential, zero-padded).
- Commits: `SGA-042: short description`.

## Agent entry points

- Root [AGENTS.md](../AGENTS.md)
- [.cursor/rules/](../.cursor/rules/)
- [.cursor/skills/](../.cursor/skills/)

## Validation

```bash
node scripts/validate-stories.mjs
```

## Codebase onboarded (as-built)

Live product areas are documented as **as-built** stories **SGA-016 … SGA-025**. New feature work must add a new `SGA-###` story.
