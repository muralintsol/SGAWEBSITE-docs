---
id: firestore-security
title: Firestore security (planner and trackers)
status: active
owners: [engineering]
routes: []
collections:
  - lessonPlans
  - lessonSessions
  - revisionSessions
  - mcqSessions
  - actionLogs
  - teachers
updated: 2026-07-21
---

# Module — Firestore security

## Purpose

Keep multi-campus teacher data private: own plans on get; own revision/MCQ writes; teachers may only patch `chapterAllotments` on their profile.

## Key rules (summary)

| Collection | Teacher read | Teacher write |
|------------|--------------|---------------|
| `lessonPlans` | get if `createdBy == uid` + has campus | create/update/delete own |
| `revisionSessions` | list/get (workspace) | create/update if `teacherUid == uid` + campus |
| `mcqSessions` | list | create if own uid + campus; delete own |
| `teachers/{id}` | own doc | update only `chapterAllotments`, `updatedAt` |
| `campusConfig/{slug}` | front desk + assigned teachers | admin write |
| `homeworkAssignments` | portal: own campus/class/section | functions only |
| `homeworkSubmissions` | portal: own `studentId` | functions only |
| `circulars` | portal: matching campus/class/section | functions only |

Helpers: `teacherPhoneDocId()`, `teacherHasCampus()`, `ownsPlan()`.

Source: [`firestore.rules`](../../../firestore.rules). Indexes: [`firestore.indexes.json`](../../../firestore.indexes.json).

## Related

- [teacher-workspace.md](teacher-workspace.md)
- Story SGA-011
