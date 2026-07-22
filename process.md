---
title: Manage SDLC process
layout: default
---

# Manage SDLC process

Use this site (local or [GitHub Pages](https://muralintsol.github.io/SGAWEBSITE-docs/)) to **track** process, docs, and progress. Edits always happen in git markdown — there is no Firebase Engineering UI.

## Daily loop

1. Open **[Manage board]({{ site.baseurl }}/manage.html)** or **[Progress]({{ site.baseurl }}/progress)** — see what is `in_progress` / `blocked` / open.
2. Pick a story from **[Backlog INDEX]({{ site.baseurl }}/backlog/INDEX)** (or create one — see below).
3. Read the linked **module spec** under [specs/modules]({{ site.baseurl }}/specs/modules/).
4. Implement only acceptance criteria; reference `SGA-###` in commits.
5. Update the story frontmatter as gates pass (`phase`, `status`, `updated`).
6. Rebuild progress: `node scripts/build-sdlc-progress.mjs`
7. Validate: `node scripts/validate-stories.mjs`

## Local site

From the repo root:

```bash
node scripts/serve-sdlc-docs.mjs
```

Opens a static server on [http://127.0.0.1:4090/](http://127.0.0.1:4090/) (manage board is the home page). Progress JSON is rebuilt on start.

## Create a story

1. Copy [templates/story.md]({{ site.baseurl }}/templates/story) → `docs/backlog/stories/SGA-###-slug.md`
2. Fill frontmatter (`id`, `title`, `epic`, `module`, `phase`, `status`, …)
3. Add a row to [backlog/INDEX.md]({{ site.baseurl }}/backlog/INDEX)
4. Run `node scripts/validate-stories.mjs` and `node scripts/build-sdlc-progress.mjs`

## Update progress

In the story file YAML:

| Field | Meaning |
|-------|---------|
| `phase` | `requirements` → `design` → `dev` → `qa` → `uat` → `release` → `ops` |
| `status` | `backlog` · `in_progress` · `blocked` · `done` · `cancelled` |
| `updated` | ISO date when you last changed the story |

Then rebuild the board so Pages / local manage view stay current.

## Docs map

| Need | Where |
|------|-------|
| Progress board | [manage.html]({{ site.baseurl }}/manage.html) / [progress]({{ site.baseurl }}/progress) |
| All stories | [INDEX]({{ site.baseurl }}/backlog/INDEX) |
| Module specs | [specs/modules]({{ site.baseurl }}/specs/modules/) |
| ADRs | [adr]({{ site.baseurl }}/adr/) |
| Releases | [releases]({{ site.baseurl }}/releases/) |
| Full SDLC guide | [README]({{ site.baseurl }}/README) |

## GitHub web view

Published mirror: https://muralintsol.github.io/SGAWEBSITE-docs/  
Edit only in the private repo `docs/` folder; CI mirrors to Pages.
