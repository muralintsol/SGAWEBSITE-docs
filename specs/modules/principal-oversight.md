---
id: principal-oversight
title: Principal oversight
status: active
owners: [engineering]
routes:
  - /principal
  - /principal/compliance
  - /principal/reviews
  - /principal/staff-attendance
  - /principal/staff-qr
collections:
  - reviewChecklist
  - lessonPlans
  - actionLogs
updated: 2026-07-21
---

# Module — Principal oversight

## Purpose

Principal dashboard for compliance, academic reviews, and staff attendance without full admin write access.

## Roles

| Role | Capabilities |
|------|----------------|
| principal | Compliance, reviews (principalMode), staff attendance/QR, check-in |

## Routes

| Path | Page |
|------|------|
| `/principal/login` | Auth |
| `/principal` | Dashboard |
| `/principal/compliance` | AdminCompliancePage principalMode |
| `/principal/reviews` | AdminReviewsPage principalMode |
| `/principal/staff-attendance` | Staff attendance |
| `/principal/staff-qr` | Staff QR |
| `/principal/check-in` | Check-in |

## Related

- [firestore-security.md](firestore-security.md)
- [staff-attendance.md](staff-attendance.md)
- [teacher-workspace.md](teacher-workspace.md) (reviews checklist)
