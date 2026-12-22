# Product Vision: myschool.ng (placeholder name)

Status: DRAFT for owner review. Nothing described here is implemented.

## 1. Purpose
An integrated operating platform for Nigerian private secondary schools. It connects school administration, academic operations, teacher productivity and student learning in one system, with AI embedded in specific workflows under strict human approval.

## 2. Problem
Schools run on disconnected tools: paper, spreadsheets, WhatsApp, calls and, in some cases, several apps. Records are duplicated, result processing is repetitive, and management lacks a consolidated view. The opportunity is consolidation and better information flow, not first-time digitisation. (Hypothesis, supported by one historical Port Harcourt study; to be validated in pilots.)

## 3. Users
| User | Role |
|---|---|
| School management (proprietor, principal, administrators, bursar) | **Customer and primary user.** The school pays. |
| Teachers | Daily users: attendance, assessments, scores |
| Parents | Linked to their child; view published results and communications |
| Students | Own account; results, assignments, revision |
| Designated school operator | Delegated onboarding role; never impersonates teachers |

Parents and students never subscribe independently.

## 4. Value proposition
Exceptional usability, administrative efficiency and institutional visibility. The product must be useful without AI. Differentiation is the quality of the whole experience, not the feature count:
- Usability and information architecture.
- A connected, well-structured data model.
- Academic performance intelligence.
- Workflow-embedded AI with mandatory human approval.
- Reliable offline workflows (attendance, scores, drafts).
- Low-disruption migration from existing systems.

## 5. Goals
1. Prove a school can run its core academic and administrative cycle on the platform (setup, students, staff, attendance, scores, results, publishing, portal, announcements, reports).
2. Pilot with 3-5 schools for one term, expanding toward 10.
3. Convert pilots to paying termly subscriptions.
4. Build trust: privacy, auditability and reliability before scale.

## 6. Principles (frozen decisions)
- Individual accounts for everyone; full audit trail.
- Registration numbers identify; they never authenticate.
- AI output reaches its audience only after logged human approval. AI never publishes exams, issues grades, edits records, sends official communications, or decides discipline, progression or admission.
- Local data is an offline working copy; cloud backups are authoritative.
- School owns its data; the company owns the platform.
- We build our own implementation, using documented APIs and standard import/export only.
- No real student data until the DPA, privacy policy, tested backups and tenant-isolation tests pass.
- No feature with unavoidable recurring cost goes live without funding for it.

## 7. Boundaries (out of initial scope)
Boarding/hostel, transport, library, inventory, payroll/HR, payment-gateway integration, personalised learning engine, advanced AI analytics, international markets, and complex custom integrations.

## 8. Direction
- **Market:** private secondary schools in Port Harcourt first.
- **Commercial model:** school pays a termly per-student subscription (two price points to be tested); AI is a separate usage-controlled entitlement; onboarding is free up to a visit limit.
- **Go-to-market:** free AI seminar for schools, then demo, pilot, paid subscription.
- **Year 1:** working product, validated pilots, paying customers. **Year 2:** repeatable sales and stronger AI. **Year 3:** established Nigerian customer base.

## 9. Assumptions to confirm
1. Multi-tenancy, accounts and billing are genuine requirements here (school is the customer), so ASDOS's "no unneeded complexity" rule is satisfied.
2. "Hosting" in the source brief meant "hostel"; excluded either way.
3. The owner builds solo until any co-founder or contractor IP assignment is signed.
4. Competitor facts and Nigerian data-protection claims are unverified and need primary-source and legal review.
5. Final product name is TBD; myschool.ng is a placeholder.
