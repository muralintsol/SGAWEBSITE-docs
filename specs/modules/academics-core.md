---
id: academics-core
title: Students attendance marks timetable homework exams
status: active
owners: [engineering]
routes:
  - /admin/students
  - /admin/attendance
  - /admin/marks
  - /admin/timetable
  - /admin/exams
  - /teacher/homework
  - /front-desk/students
collections:
  - students
  - attendance
  - marks
  - timetableSlots
  - homeworkAssignments
  - homeworkSubmissions
  - examSchedules
  - mockExamResults
  - progressReports
  - puBoardUnits
updated: 2026-07-21
---

# Module — Academics core

## Purpose

Student master data, daily attendance and marks, timetable (with plan linking), homework, exam calendar, and progress report PDFs.

## Roles

| Role | Capabilities |
|------|----------------|
| admin | Full CRUD / publish |
| front-desk | Students, attendance, marks |
| teacher | Homework; timetable awareness via planner |
| parent/student | Read via portal |

## Routes

| Path | Page |
|------|------|
| `/admin/students` | Student lifecycle (deactivate/restore) |
| `/admin/attendance` | Attendance |
| `/admin/marks` | Marks |
| `/admin/timetable` | Timetable + seed PU syllabus + link plans |
| `/admin/exams` | Exam calendar / bulk MCQ publish |
| `/teacher/homework` | Teacher homework |

## Notes

- Student import: Excel → JSON → Admin Import / CLI `import-students.mjs`
- Progress report callable for parents

## Related

- [teacher-workspace.md](teacher-workspace.md)
- [parent-student-portal.md](parent-student-portal.md)
