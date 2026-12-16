# AI Agent Instructions — Barber Starter Kit Premium

## Mission
Productize this repository as the Premium edition: all shared Core capabilities plus membership/loyalty, haircut/style catalog, careers/recruitment and approved advanced reporting.

## Before coding
- Read this file, `docs/product-scope.md`, `todo.md` and the full GitHub issue.
- Inspect the working tree and current branch. Preserve unrelated changes.
- Review schema, migrations, routes, services, UI, storage, seeds, tests and all call sites before editing.
- This project uses a Next.js 16 release line with breaking changes. Read relevant installed guides under `node_modules/next/dist/docs/` before changing framework APIs.
- For database changes, map relations and existing data first and prepare a migration plan.

## Product constraints
- Premium contains all Core capabilities and its own Premium modules.
- Basic repository is the source of truth for shared Core changes: https://github.com/dhendisyafaa/barber-starter-kit-basic
- Follow Premium Issue #3 for Core synchronization. Do not merge unrelated histories blindly; use a focused cherry-pick/patch/PR workflow and preserve Premium module code.
- Premium-only modules: membership/loyalty, haircut/style catalog, careers/recruitment and approved advanced reporting.
- Keep exactly one Admin Dashboard. Do not create a separate Operator Dashboard.
- No runtime edition flag, license-key validation or remote entitlement service.
- Do not claim unsupported payment gateways.
- Final brand, price, license, support policy and legal privacy terms are owner decisions (TBD).
- Never ship Zeus/client-specific branding, real applicant/customer data, unlicensed media or secrets.

## Core consistency requirements
- Booking slots, persisted blocked intervals and conflicts must have identical semantics, including buffers.
- PostgreSQL concurrency protection must prevent overlapping active reservations.
- Booking holds/status transitions and payment side effects must be validated and idempotent.
- Use branch IANA timezone and explicit ISO 4217 currency from shared Core changes.
- Never use floating-point arithmetic for money.
- Enforce Admin/customer/guest authorization server-side.
- Keep private documents/payment proofs in private storage with short-lived authorized access.
- Do not remove Premium-specific relations while porting Basic Core fixes.

## Premium module requirements
- Membership points need an auditable ledger, atomic balance changes and idempotent event handling.
- Applicant PII and documents must be private and accessible only to authorized Admin users.
- Catalog uploads need validation and safe storage; public endpoints must expose only intended records.
- Reports must have exact metric definitions and respect timezone/currency.
- Premium module UI belongs inside the single Admin Dashboard.

## Execution protocol
1. Work on one issue at a time.
2. Inspect affected dependencies and call sites.
3. Identify whether the task changes shared Core or Premium-only modules.
4. For Core changes, compare with Basic and follow the sync process.
5. Implement and test a focused change; add regression tests in the same PR.
6. Run lint, typecheck, tests and production build; record exact results.
7. Update docs and `todo.md` only after criteria are verified.
8. Do not close an issue until every acceptance criterion passes.

## Required implementation report
- Summary, changed files and migration details.
- Whether shared Core parity was affected and how it was verified.
- Tests and exact commands, with outcomes.
- Security, data privacy and deployment considerations.
- Remaining limitations and follow-up issues.
- PR/commit link.
