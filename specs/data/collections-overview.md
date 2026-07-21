---
id: collections-overview
title: Firestore collections overview
updated: 2026-07-21
---

# Firestore collections overview

## Core

| Collection | Purpose |
|------------|---------|
| `teachers` | Staff accounts (teacher / principal / admin), assignment, chapter allotments |
| `students` | Student records |
| `campusConfig` | Per-campus class → sections |
| `attendance` | Student attendance |
| `marks` | Marks |
| `lessonPlans` / `lessonSessions` / `lessonCompletions` | Lesson planner |
| `revisionSessions` / `mcqSessions` / `actionLogs` | Teacher trackers |
| `questions` / `generatedPapers` / `finalPapers` | Question bank / papers |
| `curriculumUnits` | Published curriculum |
| `reviewChecklist` | Weekly/monthly reviews |
| `portalUsers` | Parent / student portal |
| `staffCheckIns` | Staff QR attendance |

## ERP extensions

`admissionApplications`, `timetableSlots`, `homeworkAssignments`, `homeworkSubmissions`, `examSchedules`, `mockExamResults`, `progressReports`, `circulars`, `transportRoutes`, `studentTransport`, `libraryItems`, `libraryLoans`, `inventoryItems`, `payrollRuns`, `staffSalaryConfig`, `invoices`, `paymentOrders`, `puBoardUnits`, `auditLog`, `studentDossiers`, `tcRequests`, `fcmTokens`, `hostelRollCall`, `smsQueue`

Indexes: see root [`firestore.indexes.json`](../../../firestore.indexes.json). Rules: [`firestore.rules`](../../../firestore.rules).
