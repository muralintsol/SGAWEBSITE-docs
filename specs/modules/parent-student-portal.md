---
id: parent-student-portal
title: Parent and student portal
status: active
owners: [engineering]
routes:
  - /parent/login
  - /parent
  - /student/login
  - /student
collections:
  - portalUsers
  - students
  - attendance
  - marks
  - homeworkAssignments
  - circulars
  - studentFees
  - progressReports
updated: 2026-07-21
---

# Module — Parent and student portal

## Purpose

Parents and students sign in with mobile + birth-year PIN, link to roll numbers, and view attendance, marks, progress, homework, circulars, fees, and practice.

## Roles

| Role | Capabilities |
|------|----------------|
| parent | View linked children; fees/circulars/homework |
| student | Same portal pages scoped to self |

## Routes

| Path | Notes |
|------|-------|
| `/parent/login`, `/student/login` | Auth |
| `/parent/complete-profile`, `/student/complete-profile` | Portal profile |
| `/parent/link-child` | Link roll number |
| `/parent/*`, `/student/*` | Dashboard, attendance, marks, progress, practice, homework, circulars, fees |

## Key pages

`ParentDashboardPage`, `ParentAttendancePage`, `ParentMarksPage`, `ParentProgressPage`, `ParentHomeworkPage`, `ParentCircularsPage`, `ParentFeesPage`, `StudentPracticePage`, `PortalCompleteProfilePage`, `PortalLinkChildPage`

## Related

- Auth: [auth-roles.md](auth-roles.md)
- Data: [../data/collections-overview.md](../data/collections-overview.md)
