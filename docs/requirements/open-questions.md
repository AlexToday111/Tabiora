# Open Stakeholder Questions and Decisions

**Design-stage register.** It tracks stakeholder questions, recorded requirements, and proposals. Instructor feedback informs revisions. Stakeholder answers and approvals require a decision record.

## Stakeholder questions

Answers transcribed from [Requirements Elicitation](Requirements%20Elicitation.md). `Answer recorded` means source text exists, not approval of every implementation detail. Split IDs retained in answer references.

### Business and release planning

| ID | Topic | Question | Status | Decision area | Answers |
| --- | --- | --- | --- | --- | --- |
| Q-01 | Problem | Which customer problem should the first release solve first? | Answer recorded | D-01 | Opportunity to book the table and choose dishes before arrival |
| Q-02 | Business type | Which types of table-service restaurant should the first release serve? | Answer recorded | D-01 | The first release should target mid-range and casual table-service restaurants, including family restaurants and modern casual dining establishments. Fast-food restaurants and fine-dining establishments are out of scope initially. |
| Q-03 | Coverage | Which geographical area should the first release cover? | Answer recorded | D-01 | The first release should cover Kazan, with the possibility of expanding to other major Russian cities after validating the business model. |
| Q-04 | Restaurants | How many restaurants are expected at launch? | Answer recorded | D-01 | The initial launch should include approximately 10 partner restaurants to test the platform and collect feedback from different restaurant environments. |
| Q-05 | Customers | How many customers are expected to use the first release? | Answer recorded | D-01 | The MVP should support approximately 1000 registered customers during the initial launch phase, with the ability to scale as adoption increases. |
| Q-06 | Concurrency | How many customers and staff are expected to use the system at the same time? | Answer recorded | D-08 | The initial system should support approximately 30 concurrent customers and 10 concurrent restaurant staff members across all participating restaurants. The architecture should allow capacity to increase as more restaurants and customers join the platform. |
| Q-07 | Reservations | How many reservation requests are expected per day? | Answer recorded | D-08 | The platform should initially support approximately 100 reservation requests per day across all participating restaurants. The architecture should allow requests per day to increase. |
| Q-08 | Orders | How many pre-orders are expected per day? | Answer recorded | D-08 | The platform should initially support approximately 100 pre-orders per day across all participating restaurants. The architecture should allow pre-orders to increase. |
| Q-09 | Peaks | What demand is expected during the busiest periods? | Answer recorded | D-08 | During peak periods, such as Friday and Saturday evenings and public holidays, the system should support up to three times the average hourly demand without significant degradation in performance |
| Q-10 | Launch | When should the first version of Tabiora launch? | Answer recorded | D-01 | The MVP should be launched within 6 months after project approval, followed by an evaluation period and further improvements based on user feedback. |
| Q-11 | Budget | What budget is available for the project? | Answer recorded | D-01 | An initial estimated budget of 8,000,000 ₽ should be allocated for MVP development, testing, deployment, and initial operational support. |
| Q-12 | Release approach | How should functionality be introduced over successive releases? | Answer recorded | D-01 | Functionality should be introduced incrementally. The first release should focus on restaurant discovery, table reservations, and dish pre-ordering. The second release should introduce online prepayments, digital bill payments, and waiter assistance. |
| Q-13 | MVP validation | Which recorded capabilities are essential for the first usable release? | Answer recorded | D-01 | Essential MVP capabilities: restaurant discovery and filtering, restaurant menus, table availability, table reservations, dish pre-ordering, reservation confirmation and cancellation, and basic customer notifications. |
| Q-14 | Search | Which restaurant filters do customers need? | Answer recorded | D-01 | In addition to dish, price, and distance, customers should be able to filter restaurants by cuisine type, dietary options (vegetarian, vegan, gluten-free), restaurant rating, opening hours, and availability for the selected date and time. |

### Restaurant and payment integration

| ID | Topic | Question | Status | Decision area | Answers |
| --- | --- | --- | --- | --- | --- |
| Q-15 | Operations | Which restaurant operations should Tabiora support? | Answer recorded | D-02 | Q-15a: Restaurants should be able to view incoming reservations, confirm or reject booking requests, modify reservation details, assign tables, manage cancellations, and monitor reservation status. / Q-15b: Restaurants should be able to view incoming pre-orders, confirm orders, monitor preparation status, mark dishes as unavailable, update order progress, and notify customers when their orders are ready. / Q-15c: Restaurants should be able to configure their floor plans, define table capacities, set table availability, block tables for maintenance or private events, and monitor current occupancy. |
| Q-16 | Existing software | Which existing restaurant systems must Tabiora connect to? | Answer recorded | D-02 | Tabiora should integrate with existing POS systems to synchronize reservations, orders, menu information, prices, and bill details. Integration with restaurant management systems should also be supported where available. The initial release should prioritize POS integration through APIs. |
| Q-17 | Staff interface | What separate management interface, if any, does the restaurant need? | Answer recorded | D-02 | Management access should be required for changing restaurant settings, managing staff permissions, editing menus and prices, modifying floor plans, overriding table availability, and accessing business reports. Staff should be able to use smartphones, tablets, or computers. |
| Q-18 | Accounting scope | What accounting functionality, if any, is expected from Tabiora? | Answer recorded | D-02 | Tabiora should not replace a dedicated accounting system in the first release. It should provide basic payment transaction records, reservation-related payment information, order totals, refunds, and downloadable transaction reports. Integration with external accounting systems may be introduced in future releases. |
| Q-19 | Payment services | Which payment-related services are expected? | Answer recorded | D-04 | Q-19a: Prepayments should support major debit and credit cards, including Visa, Mir, Mastercard, as well as Apple Pay and Google Pay where supported by the selected payment provider. / Q-19b: Bill payments should support debit and credit cards, Apple Pay, Google Pay, and other locally available digital payment methods. / Q-19c: The payment integration should support payment initiation, transaction status verification, payment confirmation, refunds, cancellation, and transaction reconciliation. The system should also support payment notifications and handling of failed, pending, or unknown transactions. |
| Q-20 | Booking ownership | Which system should decide whether a table can be booked? | Answer recorded | D-02 | The restaurant's POS or designated central reservation management system should act as the authoritative source of table availability. All booking channels, including Tabiora and existing restaurant channels, must synchronize with this system. |
| Q-21 | Menu ownership | Who maintains restaurant and menu information? | Answer recorded | D-10 | Managers should be responsible for maintaining restaurant information, menus, prices, and floor plans. Where POS integration is available, menu items and prices should be synchronized automatically from the POS system. Tabiora should allow managers to update information that is not managed by the POS. |
| Q-22 | Bill ownership | Which system provides the amount of the restaurant bill? | Answer recorded | D-05 | The restaurant's POS system should be the primary source of the final bill amount. Restaurant managers should be responsible for approving bill adjustments, discounts, corrections, and refunds. Tabiora should display synchronized bill information and process customer payments without independently changing the original POS bill. |
| Q-23 | Handoff failure | How should staff handle confirmed information that has not reached the restaurant? | Answer recorded | D-06 | If confirmed reservation or order information has not reached the restaurant, the system should notify restaurant staff and flag the information as requiring attention. Staff should be able to view the original confirmation, verify the status, and manually synchronize or acknowledge the information. Customers should receive updates if the issue affects their reservation or order. |

### Visit rules and staff responsibilities

| ID | Topic | Question | Status | Decision area | Answers |
| --- | --- | --- | --- | --- | --- |
| Q-24 | Reservation changes | Which details of a confirmed reservation may a customer change? | Answer recorded | D-03 | Customers should be able to change the reservation date, time, party size, and special requests, subject to restaurant availability. Changing the restaurant should require cancelling the existing reservation and creating a new one. |
| Q-25 | Reservation deadline | Until when may a customer change a reservation? | Answer recorded | D-03 | Customers should be allowed to modify confirmed reservations up to 2 hours before the scheduled arrival time. Changes within this period should require direct confirmation from the restaurant. |
| Q-26 | Order changes | Which details of a confirmed pre-order may a customer change? | Answer recorded | D-03 | Customers should be able to modify dish selections, quantities, and special dietary requests in a confirmed pre-order, provided that the restaurant has not started preparing it and the selected items are available. |
| Q-27 | Order deadline | Until when may a customer change a pre-order? | Answer recorded | D-03 | Customers should be allowed to modify pre-orders up to 2 hours before the scheduled arrival time. Later changes should require approval from restaurant staff. |
| Q-28 | Visit cancellation | When may a customer cancel a visit? | Answer recorded | D-03 | Customers should be able to cancel a reservation at any time before the scheduled arrival, subject to the restaurant's cancellation policy. If a prepayment has been made, applicable refund conditions should be clearly displayed before cancellation. |
| Q-29 | Abandoned checkout | How long should an unfinished pre-order remain available for checkout? | Answer recorded | D-04 | An unfinished pre-order should remain available for checkout for 30 minutes after the customer starts the checkout process. After this period, the system should release any temporary payment session and allow the customer to restart checkout. The reservation itself should remain unaffected. |
| Q-30 | Checkout cancellation | What should happen to the table reservation when a customer cancels an unpaid pre-order? | Answer recorded | D-03 | Cancelling an unpaid pre-order should not automatically cancel the table reservation. The reservation should remain active unless the customer explicitly cancels it. |
| Q-31 | Late payment | How should a received payment be handled after the visit or order is no longer valid? | Answer recorded | D-04 | If a payment is received after the related reservation or order has been cancelled, expired, or otherwise become invalid, the system should notify the restaurant manager. The transaction status must be verified, and the customer should receive either a full refund or an appropriate resolution according to the restaurant's cancellation policy. Refund processing should be initiated automatically where possible after verification. |
| Q-32 | Refunds | Under what circumstances should a payment be refunded? | Answer recorded | D-04 | A payment should be refunded when a reservation or order is cancelled under the applicable refund policy, when the restaurant cannot provide the reserved service or ordered dishes, when a payment has been processed incorrectly or duplicated, or when a customer is entitled to a refund under applicable consumer protection laws. Refunds should be processed through the original payment method whenever supported by the payment provider. |
| Q-33 | Staff roles | Which responsibilities should each employee have in each restaurant? | Answer recorded | D-11 | Q-33a: View reservations, update table occupancy, report completed or cancelled visits, modify, reassign, or cancel reservations on behalf of the restaurant, override availability restrictions, and resolve reservation conflicts. / Q-33b: View incoming pre-orders, report unavailable dishes, modify or cancel customer pre-orders, issue refunds. / Q-33c: Viewing the table-reservations do not require explicit authorization while booking a table and creating an order require explicit authorization. |
| Q-34 | Call routing | Which staff should receive a customer's waiter call? | Answer recorded | D-07 | Waiter calls should initially be sent to the manager. |
| Q-35 | Unanswered call | What should happen when no staff member responds to a call? | Answer recorded | D-07 | If no staff member responds to a waiter call, the system must re-send the call to the manager. The customer should see that the request is still pending and receive an update when a staff member accepts it. The request should remain visible until it is acknowledged or resolved. |
| Q-36 | Visit context | How should the system establish that a customer is at the restaurant? | Answer recorded | D-07 | Customers should confirm their presence at the restaurant by scanning a restaurant-specific QR code located at their table or entrance. The QR code should be linked to the restaurant and, where applicable, the assigned table and active reservation. The system should verify that the customer has an active visit before allowing waiter calls or digital bill payments. Staff should have an alternative manual verification method if QR scanning is unavailable. |
| Q-37 | After-visit features | How should the selected favorites or feedback features work? | Answer recorded | D-09 | Q-37a: Customers should be able to add restaurants and individual dishes to their favorites list, view saved favorites, and remove items at any time. Favorites should be associated with the customer's account and synchronized across devices. / Q-37b: Customers should be able to rate restaurants and individual dishes after completing a visit. Ratings should use a 1–5 star scale, with an optional written review. Restaurants should be able to view and respond to customer feedback, while inappropriate reviews should be subject to moderation. |
| Q-38 | Additional orders | How should additional in-restaurant orders be handled if this capability is selected? | Answer recorded | D-09 | Customers should be able to place additional orders during their visit using the digital menu. New orders should be sent to restaurant staff for confirmation and preparation. Customers should be able to track their order status. Additional orders should be added to the customer's existing restaurant bill. |

### Quality and data

| ID | Topic | Question | Status | Decision area | Answers |
| --- | --- | --- | --- | --- | --- |
| Q-39 | Booking time | How long may a customer wait for a reservation result? | Answer recorded | D-08 | The customer should receive a reservation result or a clear pending status within 5 seconds under normal operating conditions. The system must verify table availability before confirming a reservation. |
| Q-40 | Search time | How long may a customer wait for search results? | Answer recorded | D-08 | Restaurant search results should be displayed within 5 seconds under normal network conditions. |
| Q-41 | Menu time | How long may a customer wait for a usable menu? | Answer recorded | D-08 | The essential menu content, including dish names, descriptions, prices, and allergen information, should become usable within 3 seconds under normal network conditions. Images and videos may load progressively afterward. |
| Q-42 | Call delivery | How quickly should staff receive a waiter-call notification? | Answer recorded | D-08 | Waiter-call notifications should reach the responsible staff member within 3 seconds under normal operating conditions. |
| Q-43 | Service interruption | How much unexpected service interruption is acceptable? | Answer recorded | D-08 | The platform should provide at least 99.5% monthly service availability, excluding planned maintenance announced in advance. Unexpected interruptions should be minimized, and customers should receive clear feedback when services are temporarily unavailable. |
| Q-44 | Maintenance | When may scheduled maintenance interrupt service? | Answer recorded | D-08 | Scheduled maintenance should preferably take place during low-traffic hours, between 02:00 and 05:00 local time for the primary operating region. Restaurants should receive at least 48 hours' advance notice of planned maintenance. Maintenance should be minimized during weekends, public holidays, and peak restaurant service periods. |
| Q-45 | Devices | Which mobile platforms and browser versions must be supported? | Answer recorded | D-08 | Q-45a: Tabiora should support Android and iOS mobile platforms. The customer interface should be available on modern smartphones, preferably through a responsive web application or Progressive Web App (PWA). Native mobile applications may be introduced in future releases. / Q-45b: The web application should support the latest two major versions of Google Chrome, Safari, Mozilla Firefox, and Microsoft Edge. Mobile browsers on supported Android and iOS devices should also be supported. Outdated browsers that do not support essential security and web technologies will not be supported. |
| Q-46 | Adaptive media | What menu content should remain usable on a slow connection? | Answer recorded | D-12 | Essential menu information, including dish names, descriptions, prices, ingredients, allergens, and dietary labels, must remain accessible on slow or unstable internet connections. Images should be compressed and loaded progressively, while videos and other multimedia content should be optional. The system should display a simplified text-based menu when connection quality is poor. |
| Q-47 | Personal data | How long should customer activity and preference information be retained? | Answer recorded | D-09 | Customer activity and preference information should be retained only as long as necessary for the stated business purposes and applicable legal requirements. Preference profiles should be retained until the customer withdraws consent or requests deletion, subject to legal obligations. Access should be restricted to  managers. |
| Q-48 | Payment follow-up | Who should investigate a payment whose outcome is still unknown? | Answer recorded | D-04 | The restaurant's designated payment operations contact should investigate payments with an unknown outcome in coordination with the payment provider. The system should automatically check the transaction status before attempting another charge. Managers should be informed about unresolved payment cases, and customers should receive clear status updates. |

Recorded answers clarify accounting/refunds and optional capabilities. Q-12 separates release 1 from later payments and waiter assistance; MoSCoW priorities remain unchanged. FR-024–FR-026 remain Could Have; FR-027 blacklist management remains excluded.

## Established baseline facts

These are facts already present in the repository, not newly claimed stakeholder approvals.

| Reference | Established scope | Still unresolved |
| --- | --- | --- |
| NFR-003 | Booking/payment are intended to operate 24/7 except scheduled maintenance | 99.5% monthly target recorded; maximum maintenance allowance and monitoring conditions open |
| NFR-004 | Overlapping bookings for the same table must be prevented | POS/designated authority recorded; atomic contract and evidence open |
| NFR-006 / AC-004 | Management requires authentication/authorization; restaurants are separate business entities | Per-employee restaurant role assignments and identity mechanism |
| FR-020–FR-021 | Customer modification is Should Have | Editable fields and two-hour threshold recorded; paid-order adjustments open |
| FR-024–FR-026 | Additional dishes, favorites, feedback are Could Have | Selected behavior and release inclusion |
| FR-027 | Staff blacklist management is excluded initially | No initial-release blacklist design is needed |

## Decision register

These design areas contain recorded answers and selected project policies; remaining technical details explicitly open.

| ID | Area | Status | Impact / unresolved design work | Related requirements |
| --- | --- | --- | --- | --- |
| D-01 | Target, scale, release and filter scope | Answers recorded; rollout details open | Q-01–Q-14 record Kazan, casual/mid-range restaurants, 10 partners, 1,000 accounts, six months, budget and phased scope. Exact release acceptance and filter semantics open. | FR-001–FR-014, FR-027, NFR-011 |
| D-02 | Restaurant boundaries and booking authority | Project mode selected; contract open | Q-20: POS/designated central system is authoritative. Automatic POS or manual manager confirmation uses same atomic authority. Partner/API, timezone, buffer and pending expiry open. | FR-004–FR-005, NFR-004, AC-001, AC-005 |
| D-03 | Reservation and modification lifecycle | Project policy selected; details open | Q-24–Q-30 record editable fields, two-hour threshold with late approval, cancellation policy and independent booking. Holds, no-shows and expiry implementation open. | FR-005, FR-020–FR-021, NFR-004 |
| D-04 | Checkout and payment lifecycle | Answers recorded; Refund design selected | Q-19/Q-29/Q-31/Q-32/Q-48 record 30-minute checkout, refund eligibility and reconciliation owner. Separate Refund; same-order restart is proposed; provider, retry and adjustment contracts remain open. | FR-007–FR-008, NFR-008, AC-002 |
| D-05 | Pricing and restaurant bill | Answer recorded; design open | Q-22 POS owns final bill, managers approve adjustments. Currency, quote changes, settlement and split-payment contracts open. | FR-006–FR-008, FR-011 |
| D-06 | Restaurant delivery and recovery | Answer recorded; P-INTEGRATION proposed | Q-23 flag, verify, synchronize/acknowledge failed handoff and inform affected customers. Timing, transport, retry limits open. | FR-009, AC-005–AC-006 |
| D-07 | Customer presence and waiter-call routing | Answer recorded; WaiterCall retained | Q-34–Q-36 manager-first routing/retry, pending updates, QR active visit/manual fallback. Retry interval, evidence security and grants open. | FR-010, FR-014, NFR-002 |
| D-08 | Quality measurements and workload | Targets recorded; measurement conditions open | Q-06–Q-09/Q-39–Q-45 workload, latency, availability, maintenance and device targets. Percentile, precise normal profiles, probe cadence and evidence open. | NFR-001–NFR-011 |
| D-09 | Personalization and optional visit enhancements | Answers recorded; details open | Q-37/Q-38/Q-47 optional feature behavior and retention/access. Selection, evaluation, retention schedule and consent mechanism open. | FR-015, FR-017–FR-019, FR-022–FR-026 |
| D-10 | Restaurant content ownership | Answer recorded; contract open | Q-21 manager-owned non-POS information; synchronize POS-owned menu/prices. Source mapping and freshness open. | FR-003–FR-006, AC-005 |
| D-11 | Unified restaurant-scoped Manager permissions | Project Permission model selected; grants open | Q-33a/b management actions; Q-33c project clarification: anonymous availability only. Manager membership and explicit Permission sets; default grants/identity open. | FR-012–FR-014, NFR-006, AC-004 |
| D-12 | Adaptive multimedia overlap | Answer recorded; thresholds open | Q-46 text fallback and optional progressive media; priorities retained. Connection thresholds open. | FR-016, NFR-012 |
| D-13 | Unapproved legacy details | Deferred in part | Loyalty, generic login APIs, tax/discount algorithms and food-refusal details remain unapproved. Refund scope recorded by Q-31/Q-32; release timing and exact execution contract open. | FR-007–FR-008, FR-020–FR-021 |

## Project design decision record — 2026-12-04

Owner: project user, confirmed in design discussion; not newly asserted external stakeholder approval. MoSCoW priorities unchanged.

| Decision | Selection and rationale | Traceability |
| --- | --- | --- |
| D-02 | Restaurant-specific automatic POS/manual manager confirmation; one atomic authority avoids conflicts. | Q-15a/Q-20, FR-005, NFR-004, ADR-001 |
| D-11 | One Manager employee type with restaurant-scoped Permission set; replaces separate Waiter/Manager roles. Supports multiple responsibilities and least privilege. Clarified by project owner on 2026-12-04 following instructor discussion. | Q-17/Q-33a/b, FR-012–FR-014, NFR-006, AC-004 |
| D-07 | Retain WaiterCall naming; existing domain language. | Q-34/Q-35, FR-010, FR-014 |
| D-04 | Separate Refund from Payment; preserves payment truth and independent refund lifecycle. | Q-31/Q-32, FR-008, FR-013, NFR-008 |
| D-03 | Late change requires restaurant approval; preserve original until atomic change succeeds. | Q-24/Q-25, FR-020, NFR-004 |
| D-11 | Anonymous users see availability only, not individual reservations; avoids exposing customer records. | Q-33c interpretation, FR-004–FR-007, NFR-006 |

## Proposal register

| Proposal | Content | Status / dependency |
| --- | --- | --- |
| P-BOOK | Atomic booking; capacity/interval checks; finite independent reservation lifecycle | Proposed; D-02–D-03 |
| P-PAY | Quoted pre-orders; cancellation/abandonment; provider outcomes, reconciliation and ineligible late-success review | Proposed; D-03–D-05 |
| P-INTEGRATION | Independent acknowledged restaurant delivery and recoverable effects | Proposed; D-02, D-06 |
| P-STAFF | One Manager membership per employee/restaurant; explicit Permission set determines duties | Proposed; D-07, D-10–D-11 |
| P-CALL | Routed notification, receipt, acknowledgement and resolution | Proposed; D-07–D-08 |
| P-SCALE | Recorded pilot workload in overview plus separately labelled synthetic stress assumptions | Q-04–Q-09; D-01, D-08 |

State labels are owned by the [proposed lifecycle model](functional-requirements.md#proposed-lifecycle-model), workload numbers by the [overview](../overview.md#target-businesses-and-planning-scale). No proposal is approved simply because it appears in a diagram.

## Recorded modelling revisions

The focused models define POSIntegration, separate orchestration from provider and delivery outcomes, and distinguish checkout abandonment from rejection or timeout. In response to instructor feedback, [P-STAFF](functional-requirements.md#multiple-responsibilities-per-employee) allows multiple responsibilities through permissions on one Manager membership. The [methodology](../development/methodology.md) uses one Scrum backlog and Sprint cycle.

## Decision completion rule

Record the selected policy, rationale, stakeholder or owner, date, and affected Q/FR/NFR/AC/model references. Until then, retain the Open, Proposed, or Planning assumption status.

[Class design](../architecture/class-diagram.md) · [Interaction assumptions](../architecture/sequence-diagram.md#design-assumptions)
