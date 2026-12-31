---
id: finance-fees
title: Finance and fees
status: active
owners: [engineering]
routes:
  - /finance
  - /finance/fees
  - /parent/fees
collections:
  - studentFees
  - invoices
  - paymentOrders
updated: 2026-07-21
---

# Module — Finance and fees

## Purpose

Fee heads (tuition, hostel, transport, lab, books), invoice generation, payment recording, Razorpay orders/webhook.

## Roles

| Role | Capabilities |
|------|----------------|
| finance | Dashboard, generate invoices, record payments |
| parent/student | View fees summary |
| admin | Oversight |

## Routes

| Path | Page |
|------|------|
| `/finance/login` | Auth |
| `/finance` | Dashboard (initialize students / generate invoice) |
| `/finance/fees` | Fees operations |
| `/parent/fees`, `/student/fees` | Portal view |

## Integrations

- Callable `createRazorpayOrder` (parent/student limited to linked `studentId`)
- Callable `confirmRazorpayPayment` — finance/admin only
- Webhook: `razorpayWebhook` requires `RAZORPAY_WEBHOOK_SECRET` HMAC unless `ALLOW_UNSIGNED_RAZORPAY_WEBHOOK=true` (tests only)

## Related

- [parent-student-portal.md](parent-student-portal.md)
