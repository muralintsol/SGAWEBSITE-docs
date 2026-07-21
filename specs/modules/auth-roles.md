---
id: auth-roles
title: Auth and roles
status: active
owners: [engineering]
routes:
  - /teacher/login
  - /admin/login
  - /principal/login
collections:
  - teachers
updated: 2026-07-21
---

# Module — Auth and roles

## Purpose

Phone + PIN custom-token login; role claims (`teacher`, `admin`, `principal`); display names in headers.

## Roles & entry

| Role | Login | Workspace |
|------|-------|-----------|
| Super admin | `/admin/login` | `/admin` |
| Principal | `/principal/login` | `/principal` |
| Teacher | `/teacher/login` | `/teacher` |
| Front desk | `/front-desk/login` | `/front-desk` |
| Finance | `/finance/login` | `/finance` |
| Parent | `/parent/login` | `/parent` |
| Student | `/student/login` | `/student` |

Doc ID: last 10 digits of phone. Auth uid often `teacher_<phone>` / `superadmin_<phone>`.

## Display

[`web/src/lib/authDisplay.js`](../../../web/src/lib/authDisplay.js) — `formatAuthUid`, prefer `profile.displayName`.

## Callables

`teacherLogin`, `adminLogin`, `principalLogin` — and corresponding portal/staff login callables — canonical doc lookup via `normalizeTeacherDocId` where applicable.

## Related

- [admin-teachers.md](admin-teachers.md)
- [front-desk.md](front-desk.md)
- [parent-student-portal.md](parent-student-portal.md)
- [finance-fees.md](finance-fees.md)
- [principal-oversight.md](principal-oversight.md)
- [firestore-security.md](firestore-security.md)
