---
id: teacher-workspace
title: Teacher workspace
status: active
owners: [engineering]
routes:
  - /teacher
  - /teacher/progress
  - /teacher/planner
  - /teacher/trackers
  - /teacher/profile
  - /teacher/curriculum
  - /teacher/reviews
  - /teacher/questions
  - /teacher/generate
collections:
  - lessonPlans
  - lessonSessions
  - revisionSessions
  - mcqSessions
  - actionLogs
  - curriculumUnits
  - reviewChecklist
  - questions
updated: 2026-07-21
---

# Module — Teacher workspace

## Purpose

Class 11/12 lesson planning, progress, revision/MCQ/actions trackers, chapter allotments, curriculum view, question bank, and paper generation — scoped to admin-assigned campuses, classes, subjects, and sections.

## Roles

| Role | Capabilities |
|------|----------------|
| teacher | Own plans, trackers, allotments (`chapterAllotments` only on profile) |
| admin | Impersonate via teacher area without onboarding gate |

## Assignment model

- Profile fields: `campusSlugs`, `classes`, `subjects`, `campusClassConfig`, `chapterAllotments`
- Sections: `resolveSectionsForCampus` from [`web/src/lib/campusClassConfig.js`](../../../web/src/lib/campusClassConfig.js)
- Defaults: boys `ganesh-nagar` → A only; girls `diggi-road` / `bodhi-vana` → A,B

## Routes

| Path | Page |
|------|------|
| `/teacher` | Dashboard + summary |
| `/teacher/progress` | Campus × section chapter grid |
| `/teacher/planner` | Plan list / new / detail / report |
| `/teacher/trackers` | Revision, MCQ, Actions |
| `/teacher/profile` | Assignment (RO) + allotments |
| `/teacher/curriculum` | Published units |
| `/teacher/reviews` | Review checklist (RO) |
| `/teacher/questions` | Question bank |
| `/teacher/generate` | Paper generation |

## Data notes

- Plans: filtered by `createdBy` + assigned subjects
- Revision doc id includes section: `revisionDocId(...)`
- Allotment key: `{subjectKey}-{class}`

## Security

See [firestore-security.md](firestore-security.md). Teachers get only own plans; revision/MCQ writes require matching `teacherUid`.

## Related

- Epic: [teacher-workspace](../../backlog/epics/teacher-workspace.md)
