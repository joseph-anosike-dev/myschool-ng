# Developer Guide: myschool.ng (placeholder name)

Status: DRAFT. The project has not been scaffolded. Commands below are the intended workflow and are unverified until the scaffold exists (milestone M0). Update this file when they are verified.

## 1. Prerequisites (planned)
- Git, Node.js LTS (version pinned in `.nvmrc` at M0), npm.
- Docker (local Postgres) and the Supabase CLI.
- VS Code with ESLint, Prettier and Tailwind extensions.

## 2. Repository layout
See `architecture.md` §3. In short: `src/app` (routes), `src/modules/<domain>` (business logic), `src/lib` (shared), `db/migrations` (ordered SQL), `db/rls` (policies and tests), `tests`, `my-markdown` (ASDOS docs).

## 3. Setup (planned, M0)
1. `git clone <repo>` and `cd` into it.
2. `npm ci`.
3. Copy `.env.example` to `.env.local` and fill values (never commit it).
4. Start local database and apply migrations (commands defined and verified at M0).
5. `npm run dev`.

## 4. Scripts (to be created at M0)
`dev`, `build`, `lint`, `typecheck`, `test`, `test:rls`, `test:e2e`, `db:migrate`. Every milestone must leave lint, typecheck, tests and build passing.

## 5. Conventions
- TypeScript strict mode. Zod validation at every input boundary; server re-validates everything.
- Modules interact only through each module's `service.ts` exports. UI never contains business rules.
- Every tenant table: `tenant_id`, RLS enabled and forced, covered by the isolation suite. Details in `architecture.md` §4 to §6.
- Money in integer kobo. IDs are UUIDv7. Published results are append-only.
- Migrations are forward-only SQL files; never edit an applied migration, never change production schema by hand.
- No secrets in code, docs or commits. Environment variables only.
- Avoid new dependencies unless clearly justified; note them in `decision-log.md` if significant.
- Commit messages: imperative subject plus a body stating what and why. They are the project's reference trail.

## 6. Testing
- Unit (Vitest): scoring, grading, positions, fee balances.
- Integration: services against real Postgres with RLS on.
- Tenant isolation suite: blocking gate for every change touching data access.
- E2E (Playwright): score entry, approval, publishing, parent view, QR verification.
- Sync suite (M7): offline, duplicate push, conflicts, interrupted sync.
- Use synthetic data only until the real-data gate (`master-specification.md` §8) is passed.

## 7. Troubleshooting
To be filled as real issues occur. Do not invent entries.

## 8. Handover workflow (ASDOS)
Work arrives as a change-only ZIP of new and modified files at project-relative paths. Extract into the working project, run the commands in the post-implementation brief, verify locally, then commit and push. The owner alone commits and pushes.
