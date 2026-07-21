---
id: android-apps
title: Android parent and teacher apps
status: active
owners: [engineering]
routes: []
collections:
  - staffCheckIns
  - fcmTokens
updated: 2026-07-21
---

# Module — Android apps

## Purpose

Native companion apps sharing Firebase backend with the web platform.

## Apps

| App | Path | Features |
|-----|------|----------|
| SGA Parent | `android/parent-app` | Attendance, marks, homework, circulars, fees summary |
| SGA Teacher | `android/teacher-app` | QR check-in, lesson plans, homework web link |

## Notes

- Open `android/` in Android Studio; add Firebase config locally (do not commit secrets).
- Prefer feature parity with web portal / teacher workspace; document web-only gaps as stories.

## Related

- [parent-student-portal.md](parent-student-portal.md)
- [teacher-workspace.md](teacher-workspace.md)
- [staff-attendance.md](staff-attendance.md)
