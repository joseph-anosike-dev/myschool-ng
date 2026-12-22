# Architecture: myschool.ng (placeholder name)

Status: DRAFT for owner review. Describes intended design; nothing is implemented. Requirements come from `master-specification.md`.

## 1. Principles
- Modular monolith: one deployable app, strict internal module boundaries. No microservices.
- Postgres is the source of truth; authorization is enforced in the database (RLS), not only in app code.
- Portable: depend on Postgres, S3-compatible storage and standard JWT/OIDC only. Vendor features are wrapped behind our own interfaces.
- API-first: all behaviour goes through server functions/route handlers with validated input; UI holds no business rules.
- Offline-ready from day one (client IDs, sync metadata), offline UI built last (M7).

## 2. Stack
| Layer | Choice | Notes |
|---|---|---|
| Web app | Next.js (App Router), TypeScript, Tailwind | Responsive, mobile-first; PWA shell for M7 |
| Database | Postgres (Supabase for free-first development) | Plain SQL migrations are the schema source of truth |
| Data access | Drizzle ORM + SQL migrations | Typed, no lock-in; raw SQL where needed |
| Auth | Supabase Auth behind an `AuthProvider` interface | Email/phone + password; MFA for management roles |
| Storage | Supabase Storage behind a `FileStore` interface | S3-compatible; tenant-prefixed paths |
| Background jobs | Postgres-backed queue (e.g. pg_boss) | Tenant-aware payloads; no extra infra |
| Validation | Zod, shared client/server | Server always re-validates |
| PDF/QR | Server-side PDF generation; signed QR tokens | See §7 |
| AI | `AiProvider` interface, mock provider first | See §9 |
| Tests | Vitest (unit), Playwright (e2e), SQL-level RLS tests | See §11 |
| Hosting | TBD (open). Dev: local Docker Postgres + Supabase free tier | Production host chosen later; see §12 |

## 3. Repository layout
```
/src
  /app            routes (Next.js), thin
  /modules        one folder per domain: tenancy, auth, academics, people,
                  attendance, assessment, results, portal, comms, fees, sync, ai
    /<module>     schema.ts, queries.ts, service.ts, policies.ts, api.ts, ui/
  /lib            shared: db, auth, audit, errors, env, ids
/db
  /migrations     ordered SQL
  /rls            policy SQL + tests
/tests
/my-markdown      ASDOS documents
```
Rule: modules talk to each other only through each module's `service.ts` exports.

## 4. Multi-tenancy and RLS
- Every tenant-owned table has `tenant_id uuid not null` and an index starting with it.
- Session context: each request sets `app.tenant_id`, `app.user_id`, `app.role` via a per-transaction `set_config` from the verified JWT/session. Clients never supply tenant identity.
- RLS enabled and forced on every tenant table. Base policy: `tenant_id = current_setting('app.tenant_id')::uuid`. Further policies add role/resource rules (teacher sees only assigned class-subjects; parent sees only linked students; student sees only self).
- The app connects with a non-owner, non-bypass role. The service-role/owner key is used only for migrations and platform super-admin jobs, never in request paths.
- Storage: object key prefix `tenant/{tenant_id}/...`, with storage policies matching RLS.
- Jobs carry `tenant_id` and set the same session context before running.
- Cross-tenant tests (mandatory CI gate): for each table, as tenant A's users of every role, assert zero reads/writes against tenant B rows, including via joins, views, functions, storage and jobs.
- Views must be `security_invoker`; no `SECURITY DEFINER` function without review and a test.

## 5. Authorization model
- Tables: `roles`, `role_permissions`, `user_roles`, `teaching_assignments`, `guardian_student_links` (many-to-many).
- Permission strings, e.g. `scores.enter`, `results.approve`, `fees.view`. Schools may remap permissions to roles.
- Policy helpers in SQL (`has_permission(text)`, `teaches(class_subject_id)`, `guards(student_id)`) used by RLS; mirrored in `policies.ts` for UI gating only (UI checks are cosmetic, never security).
- Operator role cannot sign approvals: approval actions require `actor_user_id = authenticated user`; no "act as" feature exists.

## 6. Core schema conventions
- Primary keys: UUIDv7 generated client-side or server-side (enables offline creation and time-ordered indexes).
- Standard columns on syncable tables: `id`, `tenant_id`, `version int`, `created_at`, `updated_at`, `updated_by`, `deleted_at` (soft delete), `origin_device_id`.
- Money: integer kobo, never floats. Scores: numeric with explicit scale.
- Published results are append-only: corrections create a new `result_version`; the old one is retained.
- Audit: `audit_log` written by DB triggers plus service-level events (login, approval, publish); append-only, no update/delete grants.
- Entities as listed in `master-specification.md` §5; detailed DDL is produced during M1/M2 and recorded in migrations.

## 7. Results, QR and report cards
- Result lifecycle: `draft → submitted → approved → published`, each transition is a row in `result_events` (actor, timestamp, note).
- Report card PDF generated server-side from a published `result_version`.
- QR encodes a short URL with an HMAC-signed token (`tenant, student, result_version, issued_at`); verification page confirms authenticity and shows minimal data. Keys are per-environment, rotatable.
- Optional per-school PIN: hashed, single-use or limited-use codes with attempt rate limits.

## 8. Offline and sync (M7 design, schema-ready from M1)
- Local store: IndexedDB via Dexie. Scope: attendance, scores, drafts, plus a read cache of the records needed to enter them (class lists, assignments).
- Outbox: every offline mutation is a command `{opId (UUID), type, entityId, baseVersion, payload, createdAt, deviceId}` stored locally until acknowledged.
- Sync endpoint: `POST /api/sync/push` (batch of commands, idempotent by `opId`) and `GET /api/sync/pull?since=<cursor>`. Server validates every command with the same service code as online paths.
- Conflicts: if `baseVersion` is stale, the server rejects with the current record; the client marks the item "needs review" and the user chooses. Attendance (single owner per class-day) resolves by explicit prompt; scores are never silently overwritten.
- Never delete an unacknowledged command. Sync status visible per record and globally.
- Background Sync is not relied on (uneven browser support): sync runs on app open, reconnect events, and a manual button.
- Safety: local data encrypted where WebCrypto is available (key derived from a session secret); cleared on logout per school policy; export-to-file recovery for stuck outbox items.
- Browser storage can be evicted: request persistent storage; treat local data as a working copy only.

## 9. AI layer
- `AiProvider` interface: `generate(task, input, context) -> { output, usage }`; implementations: `MockProvider` (MVP), real providers later.
- `ai_requests` table: tenant, user, task type, model, tokens/cost, status, retries.
- `ai_artifacts` + `ai_approvals`: original output, edited content, approver, timestamp, status, revisions. Nothing leaves the `draft` state without an authorised user's approval.
- Input builder enforces the exclusion list (no names, IDs, contacts, addresses, DOB, finance, health, discipline) and pseudonymises scores before any external call.
- RAG (later): per-tenant vector index, queries filtered by tenant and user permissions.
- Credits: metered per tenant and user; hard stop at allocation until top-up.

## 10. Security
- Passwords hashed by the auth provider; rate limiting and lockout on login and PIN endpoints.
- MFA for Proprietor, Administrator, Bursar and platform admin.
- Sessions: httpOnly, SameSite cookies; CSRF protection on mutations.
- Input validation (Zod) and output encoding; file uploads type- and size-checked, stored private, served via short-lived signed URLs.
- Secrets in environment/secret manager only; none in repo or client bundle.
- Encryption in transit (TLS) and at rest (provider default plus encrypted backups).
- Dependency scanning and lockfile review in CI.

## 11. Testing and CI gates
- Unit: scoring, grading, positions, fee balances (compared against independently written test cases).
- Integration: each service against a real Postgres with RLS on.
- RLS/tenant isolation suite (blocking).
- E2E (Playwright): teacher enters scores; admin approves and publishes; parent views; QR verify.
- Sync suite: simulated offline, duplicate pushes, conflicting edits, interrupted sync.
- CI: typecheck, lint, tests, migration check on every change.

## 12. Environments, backups and operations
- Environments: local, staging, production. Synthetic data only until the real-data gate in `master-specification.md` §8 passes.
- Backups: provider backups plus an independent nightly logical dump to separate object storage in a different account/region; restoration tested on a schedule and before the real-data gate.
- Free-tier limits (pausing, no point-in-time recovery) make free tiers unsuitable for real data; production needs a paid plan.
- Data residency: to be assessed with Nigerian counsel before choosing a production region.
- Monitoring: error tracking, uptime checks, slow-query logging, audit review tooling.
- Migrations: forward-only, reviewed, applied by CI; no manual production schema edits.

## 13. Performance targets (initial, to validate)
- Interactive on low-end Android over intermittent 3G/4G; main routes ship minimal JS.
- Typical list/read API p95 under 500 ms at pilot scale; class score sheet loads under 2 s on a mid-range phone after cache warm.
- A school of 1,500 students and 100 staff must be comfortable on a single small Postgres instance.

## 14. Decisions this document proposes (to record in `decision-log.md` once approved)
1. Next.js + TypeScript + Tailwind modular monolith.
2. Postgres with forced RLS; app role has no bypass.
3. Drizzle + SQL migrations; no vendor-specific schema features.
4. Supabase Auth/Storage behind interfaces for free-first dev.
5. pg_boss-style Postgres job queue.
6. UUIDv7 client-generated IDs and per-row versioning.
7. Outbox/command-based sync with explicit conflict review.
8. Server-generated PDFs with HMAC-signed QR tokens.
9. AI behind a provider interface with mock first and approval tables from the start.
10. Independent off-platform nightly backups.

## 15. Open items
Production hosting provider and region; PDF generation library; exact permission catalogue; SMS/WhatsApp/email providers; MFA method; whether to adopt Supabase Realtime (not needed for MVP).
