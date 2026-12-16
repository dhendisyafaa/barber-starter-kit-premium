# Barber Starter Kit Premium — Productization Backlog

This repository is the **Premium** edition. It contains the complete Core product plus Premium business modules.

Issue source of truth: GitHub Issues in this repository.  
AI execution rules: `docs/ai-agent-execution.md`.  
Product boundaries: `docs/product-scope.md`.  
Core source of truth: [barber-starter-kit-basic](https://github.com/dhendisyafaa/barber-starter-kit-basic).

## Phase 0 — Product definition and commercial safety
- [ ] [#1 Define Premium scope and classify current features](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/1)
- [ ] [#2 Rebrand Premium and remove Zeus identity](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/2)
- [ ] [#15 Audit Premium asset and dependency redistribution rights](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/15)

## Phase 1 — Architecture and Core parity
- [ ] [#4 Isolate optional modules while retaining them in Premium](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/4)
- [ ] [#3 Keep Premium Core aligned with Basic hardening](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/3)

## Phase 2 — Premium modules and security
- [ ] [#5 Audit and harden membership and loyalty points](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/5)
- [ ] [#6 Audit and harden haircut/style inspiration catalog](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/6)
- [ ] [#7 Audit and harden career recruitment workflows](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/7)
- [ ] [#8 Define Premium-only advanced reporting](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/8)
- [ ] [#9 Integrate Premium modules into the single Admin Dashboard](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/9)
- [ ] [#10 Audit privacy and authorization across Premium modules](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/10)

## Phase 3 — Quality and demo experience
- [ ] [#11 Add Premium module unit, integration and E2E coverage](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/11)
- [ ] [#12 Polish Premium module UX and accessibility](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/12)
- [ ] [#13 Create fictional Premium demo seed and media assets](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/13)

## Phase 4 — Documentation, CI and release
- [ ] [#14 Write Premium buyer and developer docs](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/14)
- [ ] [#16 Add CI for Core parity and Premium module quality gates](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/16)
- [ ] [#17 Prepare Premium distribution and Basic-to-Premium positioning](https://github.com/dhendisyafaa/barber-starter-kit-premium/issues/17)

## Definition of Done
- [ ] Premium contains all verified Core features from Basic plus the approved Premium modules.
- [ ] Premium Core has been synchronized with all required Basic hardening issues.
- [ ] Membership, haircut catalog, career workflows and Premium reports have documented rules and tests.
- [ ] Premium modules are integrated into one Admin Dashboard.
- [ ] Branding, demo identities and media are neutral, fictional and redistributable.
- [ ] Clean install, migrations, Premium seed, lint, typecheck, unit/integration/E2E tests and production build pass.
- [ ] Buyer/developer documentation enables independent setup and deployment.
- [ ] License and third-party asset review is approved by the owner.
- [ ] Sales material clearly explains Premium value over Basic without overclaiming.

## Non-negotiable constraints
- Premium is a separate repository and product variant, not a runtime edition of Basic.
- Premium includes Core; do not fork or rewrite booking/payment rules independently.
- Basic is the Core source of truth. Port Core changes through focused PRs and preserve Premium modules.
- Keep exactly one Admin Dashboard; do not create an Operator Dashboard.
- Do not add license-key enforcement or remote entitlement checks.
- Final product brand, price, license and support policy are owner decisions (TBD).
- Update checkboxes only after acceptance criteria are verified.
