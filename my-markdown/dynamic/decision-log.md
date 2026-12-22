# Decision Log: myschool.ng

Format: ID, decision, rationale, consequence. Status is Frozen (owner-approved) or Proposed (agent decision pending owner review).

## Product and business (Frozen)
| ID | Decision | Rationale | Consequence |
|---|---|---|---|
| D1 | Working name is myschool.ng; ASDOS is the development framework, not the product name | Owner ruling | Final name decided before domain, trademark and pilot materials |
| D2 | Multi-tenancy, accounts and billing are genuine requirements | School is the customer; tenant isolation is essential | ASDOS "no unneeded complexity" rule is satisfied |
| D3 | Every teacher has an individual account; operator is a delegated onboarding role and never impersonates | Accountability, audit integrity | No "act as" feature |
| D4 | Parents and students have separate logins; registration number identifies, never authenticates | Distinct permissions, privacy | Registration numbers are never secrets |
| D5 | Parent-child is many-to-many in the data model; v1 UI shows one child | Avoids later migration for siblings | UI limited in v1 only |
| D6 | Local data is a working copy; cloud backups are authoritative | Browsers can evict storage | Independent backups mandatory |
| D7 | Results: authenticated access plus QR-verifiable report cards; PIN is a per-school setting | Less friction, strong verification | Signed QR tokens |
| D8 | Term-based contracts with defined renewal, refund and service-failure remedies | Trust, contractual clarity | Contract templates needed |
| D9 | Own implementation using documented APIs and standard import/export; no reverse engineering | Legal and technical sustainability | Import templates are ours |
| D10 | Test two price points (N500 and N300 per student per term) before fixing price | Competitor prices are far lower; price is a hypothesis | Pricing decided from pilot evidence |
| D11 | Onboarding free up to a fixed number of visits and sessions; extra charged | In-person visits cost money | Numbers set before pilots |
| D12 | No real student data until DPA, privacy policy, tested backups and tenant-isolation tests pass | Legal and trust risk | Synthetic data until then |
| D13 | Build order: tenancy/auth, setup, attendance/scores, results, portal/reports, fees, offline | Offline is riskiest; data model is offline-ready from day one | See roadmap |
| D14 | Solo build until IP assignment is signed; any co-founder or contractor code waits | Company must own core software | Owner action outside code |
| D15 | AI never publishes exams, issues grades, edits records, sends official communications or decides discipline, progression, admission; all AI output needs logged human approval | Institutional accountability | Approval tables in schema from M1 |
| D16 | AI is excluded from the basic subscription; mock provider and usage accounting first | Margin control | Real providers later |

## Technical (Proposed, in architecture.md)
| ID | Decision | Rationale | Consequence |
|---|---|---|---|
| T1 | Next.js + TypeScript + Tailwind modular monolith | Owner experience, simplicity | No microservices |
| T2 | Postgres with forced RLS; app role has no bypass | Isolation enforced in the database | Mandatory isolation test suite |
| T3 | Drizzle + plain SQL migrations | Typed, portable | No vendor-specific schema features |
| T4 | Supabase Auth and Storage behind interfaces for free-first development | Cost, portability | Provider swap possible |
| T5 | Postgres-backed job queue | No extra infrastructure | Tenant-aware jobs |
| T6 | UUIDv7 client-generated IDs, per-row versions | Offline-ready | Sync metadata in schema from M1 |
| T7 | Outbox/command sync with explicit conflict review | Never silently overwrite scores | M7 complexity |
| T8 | Server-generated PDFs with HMAC-signed QR tokens | Verifiable report cards | Key management required |
| T9 | Independent nightly off-platform backups | Free tiers are not safe for real data | Cost at production stage |

## Agent discretion (Proposed)
| ID | Decision | Rationale |
|---|---|---|
| A1 | MFA via authenticator app for management roles and platform admin | Free, stronger than SMS |
| A2 | Messaging providers (SMS, WhatsApp, email) deferred; MVP announcements are in-app | Avoids recurring cost |
| A3 | Supabase Realtime not used in MVP | Not needed |
| A4 | PDF library chosen at M4; permission catalogue drafted at M1 for owner review | Decide with evidence |
| A5 | Production hosting provider and region left open until a pilot is confirmed and data-residency advice obtained | Cost and legal input needed |

## Open
Final name, price bands, AI tiers and quotas, hosting provider, launch date, competitor verification, legal review.
