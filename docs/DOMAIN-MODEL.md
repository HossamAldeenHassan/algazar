# Core Domain Model — Phase 0

This document records the business concepts and invariants that implementation and database design must preserve.

## Catalog

### Product
- Stable ID and optional SKU.
- Arabic and English names/descriptions.
- Category, images, active/sellable flags.
- Pricing mode:
  - `by_weight`: price per kg, with customer requested weight/quantity.
  - `by_piece`: price per piece/count.
  - `fixed_price`: fixed-price option or package.
- Product-specific preparation options and allowed values.
- Inventory tracking configuration and stock unit.

A product's current catalog values may change. Existing order lines must retain their own immutable snapshots.

## Order and order line

An order contains:
- Unique public order number (not an authorization secret).
- Customer name and phone; email is optional and not required.
- Fulfillment method: delivery or pickup.
- Delivery address/instructions and a snapshot of selected zone/fee when delivery applies.
- Requested time slot, if enabled.
- Status, timestamps, status history, and actor history.
- Independent financial collection state/records.

Each order line contains:
- Product reference when it still exists.
- Product name/SKU snapshot.
- Pricing mode and unit.
- Requested quantity/weight.
- Actual prepared quantity/weight when applicable.
- Unit price snapshot and calculated line amount.
- Preparation selections and customer notes.
- Price-change approval state when actual weight changes the total.

## Weight and price approval

1. The customer submits a requested amount/weight.
2. Staff records the actual prepared amount/weight.
3. The server recalculates the line and order totals from trusted product/order snapshots and the recorded actual quantity.
4. If the total changes, the customer must explicitly approve the revised total before the order can be finalized for collection.
5. A refusal or timeout returns the order to a staff decision path; it must not silently charge the higher amount.
6. Record requested and actual values, old and new totals, approval actor/channel/time, and any subsequent adjustment.
7. Never allow a client-supplied total to override server-side calculations.

## Order lifecycle

Initial target statuses:
- `new`: submitted, awaiting staff review.
- `accepted`: manually accepted.
- `preparing`: being cut/prepared.
- `ready`: ready for pickup or dispatch.
- `out_for_delivery`: handed to a driver.
- `completed`: handed over to customer.
- `rejected`: rejected by staff before acceptance.
- `cancelled`: cancelled through an allowed path.

Transitions must be explicit and validated server-side. Store every transition with timestamp, actor, previous status, next status, and reason.

Cancellation rules:
- Before staff acceptance: customer may cancel directly through the secure tracking capability.
- After acceptance or while preparing: customer submits a cancellation request; staff approves or rejects it.
- Once ready or out for delivery: cancellation requires staff approval.
- Completed orders cannot be normally cancelled; complaints/refunds/adjustments are separate workflows.
- Stock reservation/release effects must happen exactly once and in the same transaction as the relevant state change.

## Inventory

- Stock is tracked in a defined base unit (grams for weight products, pieces for count products).
- Support fractional kilograms through integer grams (e.g. 750 g = 0.750 kg).
- Distinguish on-hand, reserved, and available stock.
- Stock movements are append-only records: receipt, reservation, release, consumption, manual adjustment, return/waste where enabled.
- Every manual adjustment requires a reason and staff actor.
- Repeated status transitions or retried requests must not duplicate movements.
- Preserve historical stock movements even when a product is archived.

## Fulfillment

### Delivery
- Delivery zones are configurable by staff: name, active state, fee, and any eligibility constraints.
- Each order stores a snapshot of the selected zone name and fee.
- Editing/deactivating a zone affects future orders only, never historical order totals.
- Delivery is available only in configured Ras Al Khaimah zones.

### Pickup and delivery slots
- Admin controls opening hours, slot intervals, capacity, and temporary pauses.
- Availability is computed server-side in `Asia/Dubai`.
- A slot cannot be overbooked by concurrent checkouts; capacity allocation must be transactional.
- The customer chooses only from slots currently offered by the server.

### Drivers
- No separate driver app in version one.
- Staff can create/update driver records and assign orders.
- Record driver assignment and handover/arrival events.
- Record collected amount and method independently from order status.

## Collections and reconciliation

Version one collection methods:
- Cash.
- Card through a physical POS terminal at pickup or with the driver.

No online card gateway or prepaid checkout.

A collection record must include:
- Order ID and amount.
- Method (cash or POS).
- Collection status and timestamp.
- Staff actor and, when applicable, driver.
- External POS reference if available, but no card PAN or sensitive card data.
- Idempotency key / unique operation reference.

Do not mark an order as financially collected merely because its operational status is completed. Support partial collection, outstanding balance, and authorized adjustment/refund records without rewriting history.

## Promotions

- Coupon: fixed amount or percentage, active window, minimum basket, usage cap, eligibility rules.
- Product/category offer: scoped, scheduled, enabled/disabled.
- Validate and calculate on server; persist the applied discount snapshot on the order.
- Define stacking and rounding rules before implementation.

## Staff, permissions and audit

Initial roles:
- Owner: all permissions.
- Operations Manager: operational administration as granted by owner.
- Order Staff: orders, customer communication, fulfillment workflow.
- Inventory Staff: products/inventory tasks explicitly granted.

Permission examples:
- `orders.read`, `orders.accept`, `orders.change_status`, `orders.cancel_request.review`
- `inventory.read`, `inventory.adjust`, `inventory.receive`
- `catalog.read`, `catalog.write`
- `fulfillment.zones.write`, `fulfillment.slots.write`
- `collections.record`, `reports.read`, `staff.manage`, `settings.manage`

The server is authoritative for permission decisions. Audit significant mutations with actor, action, entity, timestamp, reason, and structured before/after data.

## Reports

Reports must distinguish:
- Order value vs amount actually collected.
- Merchandise subtotal vs delivery fees.
- Discounts, cancellations, refunds/adjustments, and outstanding balances.
- Pickup vs delivery.
- Cash vs POS.
- Product/category sales and actual weights/quantities.
- Stock movement and low-stock warnings.
- Driver workload and completed handovers.

Only completed and properly accounted-for transactions should be included in collected-cash totals. Every report must define its date basis and timezone.
