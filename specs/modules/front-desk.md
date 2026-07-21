---
id: front-desk
title: Front desk workspace
status: active
owners: [engineering]
routes:
  - /front-desk
  - /front-desk/students
  - /front-desk/attendance
  - /front-desk/marks
  - /front-desk/admissions
collections:
  - students
  - attendance
  - marks
  - admissionApplications
updated: 2026-07-21
---

# Module — Front desk

## Purpose

Front-office staff: register/manage students, attendance, marks, admissions counselling without full admin CMS.

## Roles

| Role | Capabilities |
|------|----------------|
| front-desk | Students, attendance, marks, admissions |

## Routes

| Path | Page |
|------|------|
| `/front-desk/login` | Auth |
| `/front-desk` | Dashboard |
| `/front-desk/students` | Reuses AdminStudentsPage |
| `/front-desk/attendance` | Attendance |
| `/front-desk/marks` | Marks |
| `/front-desk/admissions` | Admissions |

## Related

- [academics-core.md](academics-core.md)
- [admissions.md](admissions.md)
- [auth-roles.md](auth-roles.md)
