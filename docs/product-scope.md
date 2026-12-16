# Product Scope — Barber Starter Kit Premium

## Product definition
Barber Starter Kit Premium is the complete developer starter for a barbershop website, booking system and extended business-management modules.

The final commercial brand name is TBD. This repository must not use Zeus BarberHouse as its product identity.

## Included Core capabilities
Premium must include all capabilities from the Basic product:
- Public business website and configurable site/brand settings.
- Branch and business-hours management.
- Barber/staff profiles, assignment, schedules and time off.
- Service catalog with price and duration.
- Public availability and booking flow.
- Booking creation, soft holds, lifecycle and history.
- Customer account and guest booking access where supported.
- One Admin Dashboard.
- Configurable manual payment methods and payment proof workflow where enabled.
- Essential operational reports and transactional notifications.

## Premium-only modules
- Membership and loyalty points.
- Haircut/style inspiration catalog.
- Careers, vacancies, job applications and private applicant documents.
- Advanced reporting and business insights, provided the metrics can be supported by reliable source data.

## Core parity and source of truth
The shared Core is maintained first in [barber-starter-kit-basic](https://github.com/dhendisyafaa/barber-starter-kit-basic). Premium must receive and verify the Core improvements before its own release.

Because these are separate repositories, use focused cherry-picks or deliberate patches/PRs. Do not merge unrelated repository histories blindly. When porting Core changes:
- Preserve Premium-only models, API routes, pages, storage handlers and navigation.
- Reconcile schema conflicts intentionally.
- Re-run the full Core and Premium test suites.
- Link the Premium sync PR to the corresponding Basic issue/commit.

## Product architecture
- Premium is a separate repository and distributable variant, not a runtime tier switch in Basic.
- Do not add license keys, remote entitlement checks or feature-gating services.
- Keep shared Core domain logic conceptually consistent; avoid a separate implementation of booking/payment rules.
- Keep optional modules within clear boundaries.
- Keep one Admin Dashboard, with module sections inside the same administrative interface.

## Decisions owned by the product owner
- Final brand identity and pricing.
- Product license and support policy.
- Which external payment gateways, if any, will be supported.
- Final privacy/retention policy and legal text for job applicants.
- Final definitions for Premium-only reporting metrics.

Unresolved business/legal decisions must remain marked TBD.
