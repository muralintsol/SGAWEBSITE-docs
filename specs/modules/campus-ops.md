---
id: campus-ops
title: Circulars transport library payroll hostel
status: active
owners: [engineering]
routes:
  - /admin/circulars
  - /admin/transport
  - /admin/library
  - /admin/payroll
  - /admin/hostel
  - /parent/circulars
collections:
  - circulars
  - transportRoutes
  - studentTransport
  - libraryItems
  - libraryLoans
  - inventoryItems
  - payrollRuns
  - staffSalaryConfig
  - hostelRollCall
  - smsQueue
updated: 2026-07-21
---

# Module — Campus operations

## Purpose

Day-to-day campus ops beyond core academics: circulars, transport, library/inventory, payroll, hostel roll call, absentee SMS queue.

## Roles

| Role | Capabilities |
|------|----------------|
| admin | All ops modules |
| parent/student | Circulars (read) |

## Routes

| Path | Page |
|------|------|
| `/admin/circulars` | Circulars publish |
| `/admin/transport` | Routes |
| `/admin/library` | Library & inventory |
| `/admin/payroll` | Payroll |
| `/admin/hostel` | Hostel roll call |
| `/parent/circulars` | Portal circulars |

## Notes

- Absentee SMS queue: auto 6 PM IST → `smsQueue` (gateway connect separately)

## Related

- [parent-student-portal.md](parent-student-portal.md)
- [academics-core.md](academics-core.md)
