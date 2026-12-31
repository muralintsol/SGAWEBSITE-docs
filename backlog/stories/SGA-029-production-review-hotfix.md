---
id: SGA-029
title: Production review hotfix for fees, portal rules, and account labels
epic: admin-platform
module: firestore-security
phase: release
status: done
priority: high
owner: engineering
created: 2026-12-31
updated: 2026-12-31
specs:
  - docs/specs/modules/firestore-security.md
  - docs/specs/modules/finance-fees.md
  - docs/specs/modules/front-desk.md
  - docs/specs/modules/auth-roles.md
adrs: []
release: docs/releases/0.1.1.md
---

# SGA-029 — Production review hotfix for fees, portal rules, and account labels

## Requirements

**As a** school operator  
**I want** the latest platform published with payment, privacy, and front-desk gaps closed  
**So that** fees cannot be marked paid without authorization and portal data stays campus/class scoped.

### In scope

- Block unauthenticated / cross-student Razorpay confirm
- Reject unsigned Razorpay webhooks unless a webhook secret is configured
- Scope portal homework, submissions, and circular reads
- Allow front desk to read campus class/section config
- Show Front desk and Finance labels in admin user accounts
- Resolve teacher doc IDs from `staff_` UIDs when generating lesson reports

### Out of scope

- Live Razorpay checkout UI
- Disabling test login (still used on the current live login pages)

## Design

- Spec: firestore-security, finance-fees
- Client confirm allowed only for finance/admin
- Webhook requires `RAZORPAY_WEBHOOK_SECRET` (HMAC SHA256 of raw body)

## Dev

### Acceptance criteria

- [x] Parent cannot confirm another student's payment order
- [x] Unauthenticated confirm is rejected
- [x] Webhook without secret does not mark fees paid
- [x] Front desk can load campus section defaults
- [x] Admin account list labels Front desk and Finance correctly

### Files touched

- `functions/fees.js`
- `functions/index.js`
- `functions/test/platformE2E.test.js`
- `firestore.rules`
- `web/src/lib/adminUserAccounts.js`
- `web/src/pages/admin/AdminDashboardPage.jsx`
- `docs/specs/modules/firestore-security.md`
- `docs/specs/modules/finance-fees.md`

### Firestore rules / indexes

- [x] Rules updated
- [x] Indexes unchanged

## QA

### Automated

- [x] `cd functions; npm test`
- [x] `node scripts/validate-stories.mjs`

### Manual

- [ ] Front desk students page shows configured sections
- [ ] Admin user filter includes front desk / finance

## Release

- Release doc: `docs/releases/0.1.1.md`
- Deployed: [ ] hosting [ ] functions [ ] rules [ ] indexes
