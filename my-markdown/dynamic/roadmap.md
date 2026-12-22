# Roadmap: myschool.ng

Order follows the frozen build order. Each milestone ends with passing lint, typecheck, tests and build, plus updated docs and a change-only handover.

## Now
- **M0. Scaffold.** Next.js + TypeScript + Tailwind, lint/format/typecheck/test scripts, Vitest, Playwright skeleton, local Postgres, migration runner, CI, `.nvmrc`, verified developer-guide commands.

## Build milestones
1. **M1. Tenancy, auth, permissions.** Tenants, users, roles, permission catalogue (table for owner review), RLS, audit log, MFA for management roles, isolation test suite.
2. **M2. Academic setup, students, staff.** Sessions, terms, classes, subjects, grading and assessment config, students, guardians (many-to-many), staff, assignments, CSV/Excel import and export.
3. **M3. Attendance and scores (online).** Entry, validation, totals, grades, positions.
4. **M4. Results, approval, publishing.** Lifecycle events, immutable versions, report card PDF, signed QR verification, optional PIN.
5. **M5. Portal, announcements, reports.**
6. **M6. Fee ledger.** Manual payments, receipts, balances, reports.
7. **M7. Offline sync.** IndexedDB working copy, outbox, conflict review, sync test suite.

## Gates before any pilot with real data
- DPA and privacy policy in place (Nigerian counsel review).
- Backups restored successfully in a test.
- Cross-tenant isolation suite passing.
- Production hosting chosen (paid tier).

## Parallel non-code work (owner)
Company registration, founder and IP assignment agreements, final name and domain, competitor verification, pricing tests (two price points), pilot school outreach via the AI seminar.

## Later
Payment gateway, real AI features and analytics, assignments and student learning, messaging providers, payroll/HR, hostel/transport/library/inventory, native packaging.
