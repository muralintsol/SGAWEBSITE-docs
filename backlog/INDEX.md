# Backlog INDEX

Master list of stories. Keep in sync with files under [stories/](stories/). Run `node scripts/validate-stories.mjs` before merging.

| ID | Title | Epic | Module | Phase | Status | Priority |
|----|-------|------|--------|-------|--------|----------|
| [SGA-001](stories/SGA-001-multi-campus-progress.md) | Multi-campus progress overview | teacher-workspace | teacher-workspace | ops | done | high |
| [SGA-002](stories/SGA-002-tracker-assignment-scoping.md) | Tracker assignment scoping | teacher-workspace | teacher-workspace | ops | done | high |
| [SGA-003](stories/SGA-003-editable-chapter-allotments.md) | Editable chapter allotments | teacher-workspace | teacher-workspace | ops | done | high |
| [SGA-004](stories/SGA-004-admin-user-accounts-crud.md) | Admin user accounts CRUD | admin-platform | admin-teachers | ops | done | high |
| [SGA-005](stories/SGA-005-section-scoped-revision.md) | Section-scoped revision tracking | teacher-workspace | teacher-workspace | ops | done | high |
| [SGA-006](stories/SGA-006-plan-ownership-pdf-campus.md) | Plan ownership and PDF report campus | teacher-workspace | teacher-workspace | ops | done | high |
| [SGA-007](stories/SGA-007-wire-qbank-curriculum-reviews.md) | Wire Q-bank curriculum and reviews routes | teacher-workspace | teacher-workspace | ops | done | medium |
| [SGA-008](stories/SGA-008-teacher-dashboard-summary.md) | Teacher dashboard summary | teacher-workspace | teacher-workspace | ops | done | medium |
| [SGA-009](stories/SGA-009-campus-class-section-defaults.md) | Campus class and section defaults | admin-platform | admin-teachers | ops | done | high |
| [SGA-010](stories/SGA-010-auth-display-labels.md) | Auth display SuperAdmin and teacher labels | admin-platform | auth-roles | ops | done | medium |
| [SGA-011](stories/SGA-011-firestore-ownership-rules.md) | Firestore plan and revision ownership rules | admin-platform | firestore-security | ops | done | high |
| [SGA-012](stories/SGA-012-docs-tree-seed-backlog.md) | Docs tree templates and seed backlog | sdlc-foundation | sdlc | ops | done | high |
| [SGA-013](stories/SGA-013-cursor-rules-skills.md) | Cursor rules AGENTS.md and skills | sdlc-foundation | sdlc | ops | done | high |
| [SGA-014](stories/SGA-014-validate-and-sdlc-index.md) | validate-stories and SDLC index build | sdlc-foundation | sdlc | ops | done | high |
| [SGA-015](stories/SGA-015-admin-engineering-portal.md) | Admin Engineering read-only portal | sdlc-foundation | sdlc | ops | cancelled | high |
| [SGA-016](stories/SGA-016-onboard-parent-student-portal.md) | Onboard parent and student portal as-built | parent-student-portal | parent-student-portal | ops | done | high |
| [SGA-017](stories/SGA-017-onboard-admissions.md) | Onboard admissions as-built | admissions-enrollment | admissions | ops | done | high |
| [SGA-018](stories/SGA-018-onboard-front-desk.md) | Onboard front desk workspace as-built | admissions-enrollment | front-desk | ops | done | medium |
| [SGA-019](stories/SGA-019-onboard-academics-core.md) | Onboard academics core as-built | academics-operations | academics-core | ops | done | high |
| [SGA-020](stories/SGA-020-onboard-finance-fees.md) | Onboard finance fees as-built | finance-operations | finance-fees | ops | done | high |
| [SGA-021](stories/SGA-021-onboard-campus-ops.md) | Onboard campus ops modules as-built | campus-operations | campus-ops | ops | done | medium |
| [SGA-022](stories/SGA-022-onboard-staff-attendance.md) | Onboard staff attendance as-built | campus-operations | staff-attendance | ops | done | medium |
| [SGA-023](stories/SGA-023-onboard-principal-oversight.md) | Onboard principal oversight as-built | campus-operations | principal-oversight | ops | done | medium |
| [SGA-024](stories/SGA-024-onboard-public-site.md) | Onboard public marketing site as-built | public-and-mobile | public-site | ops | done | low |
| [SGA-025](stories/SGA-025-onboard-android-apps.md) | Onboard Android apps as-built | public-and-mobile | android-apps | ops | done | medium |
| [SGA-026](stories/SGA-026-sdlc-docs-git-only.md) | Keep SDLC docs git-only remove Engineering from hosting | sdlc-foundation | sdlc | release | done | high |
| [SGA-027](stories/SGA-027-github-pages-sdlc-docs.md) | GitHub Pages web view for SDLC docs | sdlc-foundation | sdlc | release | done | high |
| [SGA-028](stories/SGA-028-sdlc-manage-site-progress.md) | Local and GitHub SDLC manage site with progress board | sdlc-foundation | sdlc | release | done | high |
| [SGA-029](stories/SGA-029-production-review-hotfix.md) | Production review hotfix for fees, portal rules, and account labels | admin-platform | firestore-security | release | done | high |
| [SGA-030](stories/SGA-030-functions-node24-runtime.md) | Upgrade Cloud Functions runtime from Node 20 to Node 24 | admin-platform | auth-roles | release | done | high |

## Epics

| Epic | File |
|------|------|
| Teacher workspace | [epics/teacher-workspace.md](epics/teacher-workspace.md) |
| Admin platform | [epics/admin-platform.md](epics/admin-platform.md) |
| Spec-driven SDLC | [epics/sdlc-foundation.md](epics/sdlc-foundation.md) |
| Parent / student portal | [epics/parent-student-portal.md](epics/parent-student-portal.md) |
| Admissions & enrollment | [epics/admissions-enrollment.md](epics/admissions-enrollment.md) |
| Academics operations | [epics/academics-operations.md](epics/academics-operations.md) |
| Finance operations | [epics/finance-operations.md](epics/finance-operations.md) |
| Campus operations | [epics/campus-operations.md](epics/campus-operations.md) |
| Public site & mobile | [epics/public-and-mobile.md](epics/public-and-mobile.md) |

## Status legend

`backlog` · `in_progress` · `blocked` · `done` · `cancelled`

## Phase legend

`requirements` · `design` · `dev` · `qa` · `uat` · `release` · `ops`
