---
id: public-site
title: Public marketing site
status: active
owners: [engineering]
routes:
  - /
  - /home
  - /about
  - /campuses
  - /courses
  - /faculty
  - /gallery
  - /admissions
  - /contact
  - /faq
  - /privacy
  - /results
collections: []
updated: 2026-07-21
---

# Module — Public marketing site

## Purpose

Public marketing pages for SGA (campuses, courses, faculty, gallery, admissions info, results, contact).

## Roles

| Role | Capabilities |
|------|----------------|
| public | Read-only browsing |

## Key routes

`/`, `/home`, `/about`, `/campuses`, `/campuses/:slug`, `/courses`, `/faculty`, `/gallery`, `/admissions`, `/contact`, `/faq`, `/privacy`, `/results`, `/programs/ltm-planner`, `/portal`

## Notes

- Primary landing may be Residential NEET Bengaluru page at `/`
- Static-ish content under `web/src/pages/` + `web/src/data/`

## Related

- [admissions.md](admissions.md) for apply flow
