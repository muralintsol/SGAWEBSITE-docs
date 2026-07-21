---
id: staff-attendance
title: Staff QR and GPS check-in
status: active
owners: [engineering]
routes:
  - /admin/staff-qr
  - /admin/staff-attendance
  - /teacher/check-in
  - /principal/check-in
collections:
  - staffCheckIns
  - campusConfig
updated: 2026-07-21
---

# Module — Staff attendance

## Purpose

Daily campus QR + GPS check-in for teachers; admin/principal reports.

## Roles

| Role | Capabilities |
|------|----------------|
| admin | Seed campus QR config; view reports |
| principal | View reports; optional check-in |
| teacher | Check-in web or Android |

## Routes

| Path | Page |
|------|------|
| `/admin/staff-qr` | Seed / display QR |
| `/admin/staff-attendance` | Reports |
| `/teacher/check-in` | Teacher check-in |
| `/principal/staff-qr`, `/principal/staff-attendance`, `/principal/check-in` | Principal |

## Campuses

Shahapur Girls (`diggi-road`), Shahapur Boys (`ganesh-nagar`) — seed once via Admin → Staff QR.

## Related

- Android teacher app check-in tab
- [admin-teachers.md](admin-teachers.md)
