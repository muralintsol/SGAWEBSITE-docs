---
id: admin-teachers
title: Admin teachers and campus assignment
status: active
owners: [engineering]
routes:
  - /admin/teachers
  - /admin/campus
  - /admin
collections:
  - teachers
  - campusConfig
updated: 2026-07-21
---

# Module — Admin teachers and campus

## Purpose

Assign campuses, classes, subjects; maintain campus class→section config; create/edit/delete staff accounts.

## Roles

| Role | Capabilities |
|------|----------------|
| admin | Full write on teachers + campusConfig |
| principal | Read-oriented oversight (limited) |

## Routes

| Path | Page |
|------|------|
| `/admin/teachers` | Teacher assignment editor |
| `/admin/campus` | Campus class/section config |
| `/admin` | Dashboard + user accounts CRUD |

## Key libs

- [`web/src/lib/campusClassConfig.js`](../../../web/src/lib/campusClassConfig.js) — defaults + `deriveTeacherAssignment`
- [`web/src/lib/adminUserAccounts.js`](../../../web/src/lib/adminUserAccounts.js)
- Functions: `createTeacherAccount`, `deleteUserAccount`, `updateTeacherAssignment`

## Related

- Epic: [admin-platform](../../backlog/epics/admin-platform.md)
- Spec: [auth-roles.md](auth-roles.md)
