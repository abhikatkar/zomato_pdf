# Multi-Restaurant Single-Order — Product Requirements Document (PRD)

**Author:** Product Management  
**Date:** 2026-04-05  
**Status:** Draft

---

## 1. Executive summary
- **Problem:** Users who want items from multiple nearby restaurants must place separate orders for each restaurant, increasing friction, cart abandonment, and overall checkout time.
- **Proposal:** Allow users to add items from multiple restaurants into a single “multi-restaurant cart” and complete one checkout. The system will create and manage per-restaurant sub-orders (fulfillments) while presenting a single unified cart/checkout experience.
- **Expected benefits:** increased convenience, higher Average Order Value (AOV), improved GMV, reduced checkout friction and improved retention.

## 2. Goals & success metrics
- **Primary goals:**
  - Reduce friction — shorten time-to-checkout for multi-restaurant use cases.
  - Increase AOV and cross-merchant purchases.
  - Improve conversion for users seeking variety (friends ordering, family).
- **Success metrics (30/60/90 day):**
  - Adoption: % of active users who use feature in pilot cities.
  - Conversion lift: relative increase in checkout conversion for multi-restaurant flows vs baseline.
  - AOV lift for orders that include multiple restaurants.
  - GMV increase attributable to feature.
  - Delivery cost per order and delivery on-time rate — no significant degradation.
  - Refund/issue rate for multi-restaurant orders <= 1.5x baseline (target).

## 3. Non-goals
- Single-restaurant kitchen aggregation (combining menus into one bill internally at restaurant).
- Same-restaurant delivery optimizations unrelated to multi-restaurant logic.
- Immediate launch of multi-merchant coupon stacking across restaurants (defer to phase 2).

## 4. Assumptions & constraints
- Restaurants must opt-in to accept multi-restaurant combined checkouts (business rule).
- Platform will support single payment for all sub-orders; settlements processed to restaurants after order placement.
- Deliveries can be handled by one or multiple riders depending on routing and SLA.
- Regulatory/tax/invoicing will be per-restaurant; invoices and GST/Tax breakdowns must be maintained per sub-order.

## 5. Functional overview
- **UX:** A single cart accepts items from multiple restaurants. The user sees items grouped by restaurant in-cart. Checkout is single-step (one payment). Order confirmation shows a parent order ID and per-restaurant sub-order IDs and tracking.
- **Backend:** A parent MultiOrder is created at checkout. The system splits into SubOrders per restaurant with individual statuses, fulfillment flows, and settlement records.
- **Delivery:** Support two fulfillment modes:
  - Multi-pickup single rider (rider picks sequentially across restaurants then delivers to user).
  - Multiple riders (each restaurant’s sub-order assigned to separate rider) — chosen by routing engine based on distance, pickup time windows, and SLA.
- **Payment:** Single payment collected by platform. Option A (phase 1): platform holds funds and settles to restaurants in batch. Option B (later): payment gateway supports split payouts.

## 6. User stories
- As a user, I can add items from different restaurants into my cart and see them grouped by restaurant.
- As a user, I can checkout once and pay for items from multiple restaurants together.
- As a user, I can view per-restaurant estimated prep time, delivery ETA, and tracking.
- As a restaurant owner, I can opt in/out of multi-restaurant orders and see/receive only the sub-orders that apply to me.
- As a rider, I can receive pickup instructions if assigned multiple pickups and see optimized route and ETA.
- As a support agent, I can see the parent order and all sub-orders and handle refunds per sub-order.

## 7. UX & product flows

### 7.1 Cart behavior
- Adding items:
  - If user is browsing a restaurant and adds an item, the cart will show "Added from [Restaurant A] — Add items from other restaurants".
  - If the restaurant is not opted-in, show a tooltip: “This restaurant does not support multi-restaurant orders — add as separate order.”
- Cart UI:
  - Group items by restaurant with collapsible groups.
  - Show per-restaurant subtotal, fees, and estimated prep time.
  - Show combined summary: subtotal, combined delivery fees (if applicable), multi-restaurant service fee, taxes, grand total.
  - Ability to remove item / remove restaurant group.

### 7.2 Checkout & confirmation
- Single checkout screen with:
  - Delivery address (single address).
  - Payment selection (single payment).
  - Consolidated order breakdown with per-restaurant sub-total and fees.
  - Option to choose fulfillment preference (if available): single rider vs separate riders (system-proposed recommendation with cost/ETA).
- Post-payment:
  - Parent order ID returned.
  - Sub-orders created and restaurant-specific receipts sent.
  - Push/notification: for each restaurant, order accepted/declined; user sees per-restaurant status.

### 7.3 Order details & tracking
- Parent order page shows:
  - List of sub-orders with status, ETA, rider assignment.
  - Per-sub-order tracking map (if multiple riders) and combined map for single-rider flows.
- Notifications:
  - Per-sub-order updates (accepted, ready for pickup, out for delivery).
  - Consolidated updates for parent (e.g., "2 of 3 restaurants ready; rider en route").

## 8. Data & technical design

### 8.1 Data model (high level)
- Cart (existing)
- MultiOrder (new)
  - id
  - user_id
  - delivery_address_id
  - total_amount
  - status (CREATED, PARTIALLY_FULFILLED, FULFILLED, CANCELLED)
  - created_at, updated_at
- SubOrder (new OR reuse Order with parent reference)
  - id
  - parent_order_id
  - restaurant_id
  - items[]
  - sub_total, taxes, delivery_fee, restaurant_fee
  - status (CREATED, ACCEPTED, PREPARING, READY_FOR_PICKUP, OUT_FOR_DELIVERY, DELIVERED, CANCELLED)
  - payment_status
  - rider_assignment_id
- SettlementRecord
  - sub_order_id, amount, platform_commission, payout_status
- FulfillmentAssignment
  - sub_order_id, rider_id, pickup_sequence (when single rider), route_info, ETA

### 8.2 DB changes & migrations
- Add MultiOrder table (or add parent_order_id to orders if easier to backfill).
- Add parent_order_id FK to Orders (nullable).
- Add opt_in_multi_order boolean to Restaurant table.
- Add FulfillmentAssignment table.
- Add SettlementRecord table.

### 8.3 API endpoints (examples)
- POST /v2/cart/item — support restaurant_id and validation for multi-restaurant contexts
- GET /v2/cart — returns grouped-by-restaurant cart
- POST /v2/checkout/multi-order — payload: cart_id, delivery_address_id, payment_method_id, fulfillment_preference
- GET /v2/order/{parent_order_id} — returns parent + sub-orders
- POST /v2/restaurant/{id}/accept-suborder — restaurant-facing webhook/API
- GET /v2/driver/assignment/{assignment_id} — rider instructions for multi-pickup

### 8.4 Order creation & transactional flow
- On checkout:
  1. Lock inventory/menu pricing for each restaurant atomically (or near-atomic with idempotency tokens).
  2. Create parent MultiOrder row.
  3. Create SubOrder rows for each restaurant within a DB transaction with appropriate rollback handling.
  4. Initiate payment capture (single payment).
     - If payment fails, rollback and unlock items.
     - Use idempotency key to prevent duplicate charges.
  5. Dispatch sub-orders to restaurant channels (API/webhook/print).
  6. Call routing engine to assign rider(s).
  7. Notify user and restaurants.
- Important: Use sagas for distributed transactions (order creation, payment, dispatch, rider assignment, settlement). Model compensating actions for partial failures.

### 8.5 Payment & settlements
- Phase 1 (recommended):
  - Single payment collected by platform account.
  - Platform records SettlementRecord for each sub-order and initiates reconciliation to restaurants via existing payout pipeline.
  - Advantages: minimal payment integration changes.
  - Risks: platform bears temporary custodial liability; ensure compliance & escrow rules.
- Phase 2:
  - Integrate split-payout capability from payment provider to move funds directly to restaurants or via immediate split.
  - Consider marketplace / PSP capabilities and costs.

### 8.6 Delivery & routing
- Routing engine to support multi-pickup route optimization:
  - Inputs: restaurant locations, prep times, rider locations, traffic, pickup windows.
  - Outputs: sequence of pickups for a rider, ETA for each sub-order, estimated delivery time to user.
- Assignment logic:
  - If pickup locations close & prep times align => assign single rider with multi-pickup.
  - Else => assign separate riders for affected sub-orders.
- Delivery fees:
  - Option A: per-sub-order fee (simple, transparent to restaurants).
  - Option B: combined fee with per-restaurant breakdown (preferred UX: show combined fee with per-restaurant contributions).
  - Include potential multi-restaurant surcharge to offset extra logistical cost.

## 9. Business rules & edge cases

### 9.1 Restaurant opt-in/out
- Restaurants must opt-in. If user attempts to add from non-opted restaurants, instruct to create separate orders.

### 9.2 Prep time mismatch
- If prep time causes unacceptable delay (e.g., one restaurant is 30 mins prep and others 5 mins), show warnings and offer choices:
  - Wait for all restaurants (recommended).
  - Remove slower restaurant(s).
  - Deliver faster restaurants earlier via separate riders.

### 9.3 Item availability / rejection
- If a restaurant rejects a sub-order after payment:
  - Refund amount for the affected sub-order automatically.
  - Offer user suggestions (remove item, replace, or proceed with remaining).
  - Update parent-order status and user notifications.

### 9.4 Partial cancellations & refunds
- Allow refunds/partial cancellations per sub-order.
- Refund flow must be per sub-order with references to parent transaction for bookkeeping.

### 9.5 Coupons & promotions
- Coupons tied to restaurants apply to respective sub-orders only.
- Platform-level coupons (sitewide) should be constrained (e.g., only one platform coupon per parent order, or apportion discount across sub-orders proportional to sub-order subtotal). Document approach and implement consistent apportioning logic.
- Promotions on delivery fee: clarify precedence (platform coupon vs restaurant coupon).

### 9.6 Taxes & invoices
- Taxes calculated and invoiced per sub-order per restaurant.
- Parent invoice shows consolidated view and links to per-restaurant invoices.

### 9.7 Ratings & feedback
- Allow rating per sub-order (per restaurant) and consolidated feedback for overall experience.

## 10. Analytics & reporting
- Track per-order whether multi-restaurant used, number of restaurants, distances between restaurants, delivery mode chosen, rider counts, time-to-delivery per sub-order, refund rates, complaints.
- Dashboard: Multi-order adoption, AOV uplift, incremental GMV, delivery cost analysis, on-time performance.

## 11. Monitoring & alerts
- Monitor:
  - Payment failures for multi-order checkouts.
  - Increase in refund/issue rate for multi-order vs baseline.
  - Routing failures or significant ETA deviations.
  - Restaurant opt-ins, rejections, and message delivery failures.
- Set alerts for:
  - >X% sub-order rejections in pilot city.
  - Payment capture errors > threshold.
  - Delivery delay > threshold for >Y% of multi-orders.

## 12. Security & compliance
- Ensure payment PCI compliance continues.
- Ensure custody/escrow practices meet local regulations.
- Data privacy: per existing policies for user and restaurant data. No extra PII collected.

## 13. Operational considerations
- Customer support:
  - New screens for agents to view parent+sub-order details and initiate refunds per-sub-order.
  - Scripts and KB for common multi-order issues.
- Restaurant onboarding:
  - Add opt-in setting in merchant portal with documentation on expected prep times, acceptance SLA, and recommended packing guidelines.
- Rider training:
  - Training for multi-pickup instruction UI; ensure app provides step-by-step pickup sequence and notes for multiple pickups.

## 14. Risks & mitigations
- Increased preparation complexity for restaurants -> mitigate by opt-in and minimum-order constraints.
- Longer delivery times -> route optimization & clear UX warnings.
- Higher delivery cost -> pass through combined fee or surcharge; pilot subsidization possible.
- Settlement complexity -> start with platform-centralized settlement; plan for PSP integrations.

## 15. Testing plan
- Unit & integration tests: cart grouping, split-order creation, idempotency of checkout, payment behavior, sub-order notifications.
- End-to-end tests:
  - Full flow with single rider multi-pickup.
  - Full flow with multiple riders.
  - Rejection/refund flow.
  - Coupon apportioning tests.
- Load testing: simulate high cart sizes and many sub-orders.
- Pilot with small set of cities and restaurants; staged rollout.

## 16. Rollout strategy & timeline (high level)
- Phase 0 (2–4 weeks): Design, schema migrations, restaurant opt-in flag, internal APIs, UX mocks.
- Phase 1 (4–8 weeks): Core backend (MultiOrder + SubOrder), single payment capture, cart UI changes, restaurant webhooks, rider UI basics, internal end-to-end tests.
- Phase 2 (4 weeks): Routing optimizations, combined fees, settlement pipeline integration, support tooling.
- Phase 3 (4–8 weeks): PSP split-payout integration (optional), promotions support, wide rollout.
- Pilot: Launch in 1–3 metro cities with 50–200 opt-in restaurants.
- Full rollout: Gradual by city after KPIs meet targets.

## 17. Acceptance criteria
- Feature available in pilot cities with at least 50 restaurants opted-in.
- Successful creation of multi-restaurant parent orders with sub-orders in 99% of checkout attempts.
- Single payment processed and settlement record created for each sub-order.
- Refund handling for sub-orders implemented and tested.
- KPIs in pilot: conversion uplift (target +5–10%), AOV uplift (target +8–15%), no >10% degradation of on-time delivery rate.

## 18. Dependencies & stakeholders
- **Dependencies:**
  - Payments / PSP team (for settlement behavior).
  - Riders & routing platform team.
  - Restaurant merchant platform (opt-in flag + webhooks).
  - Customer support & operations.
  - Legal/compliance for escrow practices.
- **Stakeholders:**
  - Product, Engineering (backend, frontend, mobile), Payments, Logistics, Merchant Ops, Customer Support, Legal, Finance, Data Science.

## 19. Open questions
- Should platform subsidize multi-restaurant delivery during pilot?
- How to price multi-restaurant fee: per extra stop vs flat surcharge?
- Which payment settlement model (platform escrow vs split payout) to push for long-term?
- Should restaurants be allowed to refuse orders if they exceed a time threshold at dispatch?

## 20. Appendices

### 20.1 Example JSON (checkout request — conceptual)
- POST /v2/checkout/multi-order
  - user_id, address_id, cart_id, payment_method_id, fulfillment_preference
  - backend response includes parent_order_id, sub_orders with ids and initial status.

### 20.2 Example parent-order states
- CREATED -> PAYMENT_CAPTURED -> DISPATCHED -> PARTIALLY_FULFILLED -> FULFILLED -> COMPLETED
- Sub-order independent transitions mirror existing order workflow.

### 20.3 Rollback & compensating actions
- If payment fails: cancel parent and sub-orders, release cart locks.
- If restaurant later rejects sub-order: refund sub-order, notify user with options.
- If single-rider plan fails (rider cancels): reassign riders, update ETAs, possibly split into multiple riders.

---

**Conclusion**
- Multi-restaurant single-order addresses a clear user pain point and has strong upside for AOV and convenience. The implementation requires careful orchestration across orders, routing, and payments. Recommend phased pilot with opt-in restaurants and platform-first settlement for launch.

**Requested next steps**
- Approve pilot scope & cities.
- Confirm payment settlement approach for phase 1.
- Kick off a cross-functional working group (Engineering, Logistics, Payments, Merchant Ops, CS) and schedule initial design/estimation sessions.
