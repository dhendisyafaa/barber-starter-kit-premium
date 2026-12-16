# Core Synchronization — Premium

## Source of truth
The Core booking and operations implementation is maintained in:
https://github.com/dhendisyafaa/barber-starter-kit-basic

Premium is a superset of Basic, not a separate implementation of Core.

## What must stay aligned
- Booking creation and availability calculation.
- Buffer and blocked-time rules.
- PostgreSQL concurrency protection.
- Booking status lifecycle and soft-hold expiry.
- Branch IANA timezone handling.
- Currency-aware money calculations and formatting.
- Manual payment lifecycle and payment-proof security.
- Authentication, authorization and guest booking access.
- Transactional notifications.
- Supported Next.js/Prisma/Node toolchain.
- Core tests and CI quality gates.

## Porting workflow
1. Identify the completed Basic issue and its merged commit/PR.
2. Inspect the Basic diff and affected schema/API/UI behavior.
3. Create a focused branch in Premium.
4. Port the Core change using cherry-pick where histories allow it; otherwise apply a deliberate patch.
5. Resolve schema conflicts without deleting Premium-only relations.
6. Run Core and Premium-specific tests.
7. Open a Premium PR referencing the Basic issue/commit and this repository's Issue #3.
8. Update the Core parity checklist only after verification.

Do not merge the entire Basic repository history into Premium without review. Do not accept a Basic change that removes Premium module relations as-is.

## Core parity checklist
- [ ] Basic #4 — booking buffer
- [ ] Basic #5 — concurrent booking protection
- [ ] Basic #6 — branch timezone
- [ ] Basic #7 — currency-aware money
- [ ] Basic #8 — booking lifecycle and holds
- [ ] Basic #9 — payment boundaries and idempotency
- [ ] Basic #10 — payment proof upload security
- [ ] Basic #11 — authentication/authorization audit
- [ ] Basic #12 — dependency/toolchain stabilization
- [ ] Basic #13 — unit and PostgreSQL integration tests
- [ ] Basic #14 — customer/Admin E2E tests
- [ ] Basic #17 — transactional notifications
- [ ] Basic #20 — CI
- [ ] Re-run Premium module tests after Core changes

The checklist is not complete merely because a corresponding Basic issue is closed. Verify that the actual change exists in Premium.
