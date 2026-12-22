# Master Specification: myschool.ng (placeholder name)

Status: DRAFT for owner review. Describes the intended MVP; nothing is implemented. Scope follows `product-vision.md`.

## 1. Scope
MVP proves a school can run its core academic and administrative cycle. Modules are listed in build order (M1 to M7). Later modules are in §11.

## 2. Tenancy
- Each school is a tenant. All data, files, settings, jobs and (later) AI resources are tenant-scoped.
- Tenant identity is server-verified, never client-supplied.
- Isolation is enforced in the database (Postgres Row-Level Security) and the API, and covered by automated cross-tenant tests.
- A platform-level super-admin role exists for the company; its actions are audited.

## 3. Roles and permissions
Role-based access plus resource-level rules. Permissions are configurable per school; a role does not imply every permission.

| Role | Scope |
|---|---|
| Proprietor | Ownership, billing, institution-wide reports; financial access configurable |
| Administrator / Principal | Operations, records, academic setup, publishing; financial access configurable |
| Bursar | Fee ledger and financial reports |
| Operator | Delegated onboarding: create teacher accounts, assist data entry, authorised resets. Cannot impersonate or approve for others |
| Class teacher | Own class records plus the teaching assignments below |
| Subject teacher | Only assigned class-subject pairs: attendance, assessments, scores |
| Parent | Only linked children; published results, attendance, announcements |
| Student | Own record only |

Rules:
- Every person has an individual login. No shared credentials.
- Registration numbers identify records; they are never authentication secrets.
- Parent-child is many-to-many in the data model; v1 UI exposes one child per parent account.
- Every create, update, approval, publish, role change and login event is audit-logged (who, what, when, before/after).

## 4. Modules

### M1. Tenancy, authentication, permissions
School onboarding, user accounts, invitations, password reset by authorised procedure, session management, role and permission engine, audit log.
**Done when:** a user sees only their tenant's data and only what their role allows; cross-tenant tests pass.

### M2. Academic setup, students, staff
- Academic sessions, terms, classes/arms, subjects, grading scales, assessment structure (e.g. CA components and exam weights, configurable per school).
- Student records with guardian links; staff records; teacher-class-subject assignments.
- CSV/Excel import using our templates, with validation report and dry-run; export of all records.
**Done when:** a school can configure its structure, import its students and staff, and assign teachers without developer help.

### M3. Attendance and scores (online first)
- Daily class attendance entry and history, with completeness reporting.
- Continuous assessment and exam score entry per class-subject-term, with server-side validation (range, locking after submission).
- Automatic totals, grades and positions per configured rules.
**Done when:** a teacher enters and submits scores; totals match an independent calculation on test data.

### M4. Results, approval, publishing
- Result compilation per student and class; teacher submission, then administrator review and approval, then publication.
- Published results are immutable; corrections create a logged new version.
- Configurable report card template (school logo, colours, fields); PDF output with a unique QR verification code.
- Optional per-school PIN mechanism.
**Done when:** results move draft, submitted, approved, published with each step logged; a QR scan verifies a genuine report card.

### M5. Portal, announcements, reports
- Family portal: published results, history, attendance summary, announcements.
- Announcements to staff, classes or all parents, with delivery in-app (SMS/WhatsApp/email later).
- Reports: enrolment and class distribution, attendance, academic performance by class/subject/term, staff assignment, result-processing status. Export to CSV/PDF.
**Done when:** a parent sees only their child's published data; management reaches each report within a few clicks.

### M6. Fee ledger
Fee structures per class/term, invoices, manual payment recording, balances, receipts, outstanding and collection reports. No payment gateway in MVP.
**Done when:** ledger balances reconcile with recorded payments; only authorised roles see financial data.

### M7. Offline sync
- Offline-capable: attendance entry, score entry, drafts.
- Local IndexedDB working copy; pending-operation queue; visible sync status per record.
- Client-generated IDs and sync metadata (version, updated-at, device) exist in the schema from M1.
- Conflicts: detected server-side, never silently overwritten; unsynced records are never discarded; user resolves conflicts.
- Shared-device safety: local data cleared on logout where required by school policy; sensitive local data encrypted where supported.
- Export/recovery procedure for unsynced data.
**Done when:** a day of attendance and scores entered offline syncs correctly with no loss and no duplicates, including deliberately conflicting edits.

## 5. Core data entities (indicative)
Tenant, User, Role, Permission, Person, Student, Guardian, GuardianStudentLink, Staff, AcademicSession, Term, Class, Subject, TeachingAssignment, Enrolment, AttendanceRecord, AssessmentComponent, Score, ResultSet, ReportCard, Announcement, FeeStructure, Invoice, Payment, AuditLog, SyncMeta. Final schema belongs in `architecture.md`.

## 6. AI (MVP)
- AI is out of the basic subscription and demonstration-only in MVP.
- Build now: an AI abstraction layer with a mock provider, per-tenant/per-user usage accounting, and the approval workflow (original, edited, approver, timestamp, status, revisions).
- Hard rules: AI never publishes exams, issues grades, edits records, sends official communications or decides discipline, progression or admission.
- Future external prompts exclude names, registration numbers, contacts, addresses, dates of birth, financial, health and disciplinary data by default; pseudonymised scores only.

## 7. Non-functional requirements
- **Usability:** a trained teacher completes attendance or score entry without assistance; primary navigation reaches any module in two clicks.
- **Security:** encryption in transit and at rest; server-side validation of all input; rate-limited authentication; least-privilege access.
- **Data protection:** NDPA 2023 alignment (to be verified by Nigerian counsel); school is controller, company is processor; DPA and privacy policy before any real data.
- **Reliability:** automated backups with tested restoration before any real data.
- **Performance:** target responsive use on low-end Android devices and intermittent connections (thresholds set in `architecture.md`).
- **Portability:** data layer must not depend on proprietary vendor features beyond Postgres and standard storage.

## 8. Real-data gate
No real student data until: DPA signed, privacy policy published, backups tested, and cross-tenant isolation tests pass. Until then, synthetic data only.

## 9. Pilot success metrics
Time to onboard a school; share of teachers actively using it; result-processing time; attendance completeness; result correction rate; portal usage; support requests per user; sync failures; renewal or paid conversion.

## 10. Commercial rules reflected in product
Per-student active enrolment drives billing; AI entitlements metered separately; term-based subscriptions; school-controlled publication of results.

## 11. Out of scope (later)
Payment gateway, real AI features and analytics, personalised learning engine, assignments and student learning modules, payroll/HR, hostel, transport, library, inventory, complex integrations, native mobile packaging (Capacitor when justified).

## 12. Open items (to resolve in `architecture.md` or later)
Final product name; price points and student-count bands; AI tiers and quotas; hosting provider; launch date; competitor verification; legal review of data-protection obligations.
