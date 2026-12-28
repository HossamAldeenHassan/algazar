# Architecture Baseline — Phase 0

**Status:** Proposed baseline for implementation.  
**Scope:** Single branch, one storefront, one administration application.

## 1. Architecture decision

Use a **modular monolith**: one deployable web application and one PostgreSQL database, with strict internal module boundaries. Do not introduce microservices, message brokers, Kubernetes, or paid managed services in the first version.

This keeps local development and handoff simple while preserving clear seams for later extraction if scale genuinely requires it.

## 2. Application layers

- **Presentation:** Next.js App Router pages, accessible UI components, Arabic/English layouts, RTL/LTR.
- **Application services:** use cases for placing orders, changing order state, recording actual weights, approving price changes, reserving/releasing stock, recording collections, and managing delivery assignments.
- **Domain:** explicit entities, value objects, state transitions, and business invariants. No React or database-client dependencies.
- **Infrastructure:** PostgreSQL repositories, authentication/session adapter, S3-compatible object storage, logging, and background task adapter if later required.

Server-side use cases are the only supported route for business mutations. UI actions must not write business tables directly.

## 3. Suggested module boundaries

`src/modules/`:
- `identity`: staff accounts, roles, permissions, sessions.
- `catalog`: categories, products, pricing modes, preparation options, images.
- `inventory`: stock balances, reservations, movements, adjustments.
- `ordering`: carts, checkout validation, orders, immutable order-item snapshots, status history, cancellation requests.
- `fulfillment`: delivery zones/fees, pickup, delivery slots/capacity, drivers, assignments, handover.
- `payments`: collection records, cash/POS methods, reconciliation and refunds/adjustments.
- `promotions`: coupons and product/category offers.
- `reporting`: read models and exports.
- `store-settings`: branch identity, hours, locale, currency and operational settings.
- `audit`: append-only staff action history.

Each module owns its application services, domain rules, repository contracts, and validation schemas. Shared cross-module contracts live in `src/shared`; avoid a large global utilities bucket.

## 4. Data and transaction rules

- PostgreSQL is the source of truth.
- Use migrations committed to Git; never rely on undocumented manual SQL changes.
- Store money as integer fils (AED × 100), never floating-point.
- Store measured weights as integer grams (or a rigorously defined fixed-precision decimal); do not use floating-point arithmetic.
- Use UTC timestamps in storage and render/schedule using `Asia/Dubai`.
- Persist order snapshots: product name/SKU, requested and actual quantity/weight, unit price, line totals, selected preparation, customer fulfillment choice, zone name, and delivery fee as applicable.
- Enforce transaction boundaries for order placement, stock reservation/release/consumption, actual-weight approval, and collection posting.
- Add idempotency keys to externally retriable operations. A repeated request must not duplicate an order, stock movement, or collection.
- Keep order lifecycle and financial collection lifecycle separate.
- Add indexes and database constraints for invariants; do not rely on frontend validation.

## 5. Identity and authorization

- Staff have individual accounts; no shared staff login.
- Initial roles: Owner, Operations Manager, Order Staff, Inventory Staff.
- Use permission checks at every server use case and enforce database access boundaries.
- Record actor, action, target, timestamp, and relevant before/after values in an audit log.
- Customer checkout is guest-only in version one; no customer password account and no OTP dependency.
- Order tracking uses a cryptographically random bearer token with sufficient entropy. Store only a hash; allow revocation/rotation. Do not put the token in analytics, logs, or referrer-bearing URLs.
- The tracking response must reveal only the minimum order information after possession of the secret token; order number plus phone number alone is not authorization.

## 6. Storage and local development

- PostgreSQL runs locally for development.
- MinIO provides local S3-compatible object storage for product images and uploads.
- Keep storage behind an adapter so production may use any compatible provider.
- Never commit `.env`, database dumps containing personal data, service keys, or real customer records.
- Provide `.env.example` with names and safe placeholders only.
- Local setup must not require Docker if the developer prefers native Windows services; document both only if both are actually tested.

## 7. Localization and store configuration

- Arabic and English are first-class locales, not machine-translated fallbacks.
- Use semantic translation keys, correct locale-aware number/date formatting, and true RTL layout behavior.
- Default currency: AED. Default timezone: `Asia/Dubai`.
- Do not hard-code delivery zone prices, opening hours, slot capacity, or operational switches in UI components.

## 8. Testing strategy

- Unit tests: pricing, weight conversion, order state machine, cancellation rules, permissions, stock arithmetic, coupon rules.
- Integration tests against PostgreSQL: transaction atomicity, idempotency, RLS/authorization, snapshots, stock movements, collection posting.
- End-to-end tests: guest checkout, secret tracking, staff workflows, mobile and desktop critical paths.
- Build, typecheck, lint, migration validation, and tests are required gates for every implementation PR.
- A test is not considered passed until it has actually been executed and its output recorded.

## 9. Explicit non-goals for version one

- No online card gateway or prepaid checkout.
- No customer account system or OTP.
- No separate driver mobile application.
- No mandatory hosting vendor or domain.
- No multi-branch inventory/accounting complexity.
- No microservices.

## 10. Decisions still requiring owner-supplied operational data

- Exact delivery zones and their fees.
- Opening hours and order cut-off rules.
- Pickup/delivery slot lengths and capacity.
- Initial inventory quantities and units.
- Final staff list and role assignments.
- Exact product catalog, pricing, weight/portion rules, and preparation choices.
- Confirmation of public address, phone numbers, map pin, and final brand assets.

These are data-entry and launch-confirmation tasks; they must not be guessed during implementation.
