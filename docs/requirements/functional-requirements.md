# Functional Requirements

Requirements retain original MoSCoW priorities and identifiers. [Requirements Elicitation](Requirements%20Elicitation.md) records stakeholder answers; [decision register](open-questions.md) separates project design choices. Q-12 phases delivery: Must Have is product priority, not a claim all Must Have capabilities ship in release 1.

## Must Have

- **FR-001** — The system shall allow customers to search for restaurants.

- **FR-002** — The system shall allow customers to filter restaurants by dishes, price, distance and other supported parameters.

- **FR-003** — The system shall allow customers to view restaurant information.

- **FR-004** — The system shall display a restaurant floor plan with table locations and availability.

- **FR-005** — The system shall allow customers to select and book a table for a specific date and time.

- **FR-006** — The system shall allow customers to view the restaurant menu.

- **FR-007** — The system shall allow customers to select dishes and create a pre-order for a specific time.

- **FR-008** — The system shall allow customers to prepay an order using a bank card or supported payment system.

- **FR-009** — The system shall send confirmed reservations and pre-orders to the restaurant.

- **FR-010** — The system shall allow customers inside the restaurant to call a waiter using their phone.

- **FR-011** — The system shall allow customers to pay the restaurant bill using their phone.

- **FR-012** — Restaurant staff shall be able to view and manage incoming reservations.

- **FR-013** — Restaurant staff shall be able to view and manage customer pre-orders.

- **FR-014** — Restaurant staff shall receive waiter-call notifications.

## Should Have

- **FR-015** — The system should display the current restaurant occupancy.

- **FR-016** — The system should provide multimedia menu content with a level of detail adapted to the customer's connection speed.

- **FR-017** — The system should record relevant customer actions and order history.

- **FR-018** — The system should create a customer preference profile based on recorded activity.

- **FR-019** — The system should recommend restaurants and dishes based on customer preferences.

- **FR-020** — The system should allow customers to modify an existing table reservation subject to the two-hour rule and restaurant approval for later changes.

- **FR-021** — The system should allow customers to modify a pre-order subject to the two-hour rule and restaurant approval for later changes.

## Could Have

- **FR-022** — The system could display average restaurant occupancy for the selected day of the week.

- **FR-023** — The system could provide customers with advice when choosing dishes.

- **FR-024** — The system could allow customers to order additional dishes through the application while already sitting in the restaurant.

- **FR-025** — The system could allow customers to add restaurants or dishes to favorites.

- **FR-026** — The system could allow customers to like, dislike or rate restaurants and dishes.

## Won't Have

- **FR-027** — Customer blacklist management by restaurant staff. **Release status: Excluded from the initial release.**

## Undefined details

Q-25/Q-27 establish a two-hour threshold before arrival with restaurant approval for later changes. Q-14 identifies additional filters. Unspecified implementation parameters remain TBD. See the [open questions](open-questions.md).

## Interpretation and verification

These checks define observable outcomes for the recorded baseline. Unagreed parameters remain TBD.

| Requirement | Observable acceptance check |
| --- | --- |
| FR-001 | A search returns matching restaurant records, an empty result, or an explicit failure; an empty list is distinguishable from a failed request. |
| FR-002 | All displayed matches satisfy selected dish, price, distance, cuisine, dietary options, rating, opening hours and requested date/time availability filters (Q-14). Units and combination semantics TBD. |
| FR-003 | Display selected restaurant information. Managers maintain non-POS-owned information; POS-owned menu/prices are synchronized (Q-21). Mandatory display fields TBD. |
| FR-004 | Anonymous users may view floor plan and table availability for a selected interval, not individual reservation records (Q-33c project clarification). Stale or unavailable data must not be presented as confirmed availability. |
| FR-005 | Authenticated customer submits restaurant, table, time interval and party size. Automatic POS or manual manager confirmation uses one authoritative POS/designated reservation system (Q-15a/Q-20). Distinguish pending, confirmed, rejected, invalid and conflict outcomes. At most one overlapping booking confirms. |
| FR-006 | Show selected restaurant menu and distinguish unavailable data/dishes. Synchronize POS-owned menu/prices; managers maintain non-POS-owned information (Q-21). |
| FR-007 | Authenticated customer creates a pre-order with selected dishes, quantities and ready time. Display matches selection. Release 1 allows eligible accepted orders without online payment (Q-12/Q-13); no Payment is fabricated. One pre-order per reservation remains a P-PAY proposal. |
| FR-008 | Initiate supported prepayment and display verified/pending outcome (Q-19a/c). Card/wallet availability depends on provider. Reconcile unknown attempts before another charge (Q-48). Apply eligible refunds according to Q-31/Q-32 without overwriting original payment success. |
| FR-009 | Confirmed data reaches intended restaurant; failed handoff is separately flagged for staff verification, manual synchronization/acknowledgement and affected customer updates (Q-23). Transport and retry limits TBD. |
| FR-010 | Create a call only for a verified active visit: restaurant/table QR code or staff manual verification (Q-36). Distinguish routing acceptance, delivery and acknowledgement. |
| FR-011 | Display synchronized POS bill; initiate supported payment only for verified active visit (Q-19b/Q-22/Q-36) and current bill reference/version/amount. Reject stale bills; verified payment and POS settlement acknowledgement are distinct. Managers approve adjustments; Tabiora does not independently modify POS bill. Split payments and reconciliation contract TBD. |
| FR-012 | Authorized staff view, confirm/reject, modify, reassign or cancel reservations and manage permitted availability/occupancy actions (Q-15a/c/Q-33a). Check active restaurant membership and explicit Permission. Overrides cannot bypass atomic overlap invariant. |
| FR-013 | Authorized staff view/confirm pre-orders, report unavailable dishes, track preparation/readiness and perform permitted modification/cancellation and refund actions (Q-15b/Q-33b). Paid adjustments and exact preparation states TBD. |
| FR-014 | Notify manager first; re-notify manager if unanswered (Q-34/Q-35). Keep pending call visible and update customer when accepted. Distinguish dispatch, receipt and human acknowledgement; NFR-002 delivery target applies. |
| FR-015 | Current occupancy is displayed for the selected restaurant with a defined observation time. Formula and authoritative data are TBD. |
| FR-016 | Essential menu text, prices, ingredients, allergens and dietary labels remain available on slow connections; progressive compressed images and optional multimedia with simplified text fallback (Q-46). Thresholds TBD. |
| FR-017 | Record relevant activity and history for correct customer; retain only as necessary for business purposes/legal obligations; access restricted to authorized managers (Q-47). Event list and retention schedule TBD. |
| FR-018 | Profile reflects intended customer's activity; retain until consent withdrawal/deletion request subject to legal obligations (Q-47). Consent mechanism and empty-history behavior TBD. |
| FR-019 | Recommendations identify restaurants/dishes and use the intended customer's preferences. Evaluation criteria and fallback without a profile are TBD; recommendation quality is not established by drawing a class. |
| FR-020 | Permit date/time, party size and special-request changes subject to availability; changing restaurant requires cancellation/new booking (Q-24). At least two hours before original arrival, eligible changes may commit through authority; later changes require restaurant approval (Q-25). Preserve original on conflict/rejection. |
| FR-021 | Permit dish, quantity and dietary-request changes while preparation has not started and items are available (Q-26). Less than two hours before arrival requires staff approval (Q-27). Paid amount adjustments TBD. |
| FR-022 | Average occupancy corresponds to the selected weekday and an agreed sampling period/formula; these remain TBD. |
| FR-023 | Advice is presented during dish selection if this capability is selected. Advice source and validation criteria remain TBD. |
| FR-024 | If selected, additional dishes during active visit are sent to staff for confirmation/preparation; status visible and charges added to existing bill (Q-38). Could Have retained. |
| FR-025 | If selected, favorite restaurants/dishes are associated with the intended customer and remain retrievable. Persistence and removal rules are TBD. |
| FR-026 | If selected, post-visit ratings use 1–5 stars with optional review; restaurant responses and moderation (Q-37b). Moderation policy TBD. |
| FR-027 | The initial-release staff interface and permissions provide no customer blacklist management. |

## Proposed lifecycle model

These lifecycle rules are **proposed**. See the [decision register](open-questions.md) for adoption and timing dependencies.

| Proposal | Model | Proposed transitions and safeguards |
| --- | --- | --- |
| P-BOOK | Reservation: PENDING_CONFIRMATION, CONFIRMED, REJECTED, CANCELLED, EXPIRED | Manual requests await authorized manager approval; automatic mode requests POS confirmation. Only an authoritative atomic commit creates CONFIRMED independently of prepayment. Rejection does not cancel an existing confirmed booking. Cancellation is a separate authorized visit operation, not an effect of leaving checkout. At the booked interval's end, CONFIRMED becomes EXPIRED. Only a CONFIRMED reservation within its finite interval blocks that table. |
| P-BOOK | ReservationChangeRequest: PENDING_CONFIRMATION, APPLIED, REJECTED | Late changes require approval; authority revalidates atomically and preserves original until commit. |
| P-PAY | PreOrder: DRAFT, CONFIRMED_UNPAID, AWAITING_PAYMENT, PAID, CANCELLED, EXPIRED, REVIEW_REQUIRED | DRAFT contains selected items; a valid quote is required to initiate payment. If online prepayment is not required, eligible accepted order produces CONFIRMED_UNPAID without a Payment; handoff is allowed. Initiation produces AWAITING_PAYMENT. Verified success produces PAID only while the order and reservation remain eligible; otherwise REVIEW_REQUIRED. Unpaid cancellation/expiry is allowed only when no attempt is unresolved and none succeeded. |
| P-PAY | Payment: INITIATED, SUCCEEDED, FAILED, UNKNOWN | A payment record is durably registered before sending to the provider, for exactly one pre-order or POS bill target. Verified results establish SUCCEEDED or FAILED. Missing/untrusted/non-final results become UNKNOWN; reconciliation resolves them. A browser exit is not a verified payment rejection or provider cancellation. |
| P-PAY | Refund: REQUESTED, PROCESSING, SUCCEEDED, FAILED, UNKNOWN | Separate record against verified successful payment; provider verifies outcome. Successful and unresolved refunds must not exceed original amount; reconcile UNKNOWN before retry. Partial refunds are a project design choice. |
| P-INTEGRATION | DeliveryStatus: PENDING, DELIVERED, FAILED | Restaurant acknowledgement establishes DELIVERED. Unconfirmed acknowledgement stays PENDING; explicit failure or exhausted recovery becomes FAILED. Handoff status is separate from reservation/payment status; recover using the same reference/version. |
| P-CALL | WaiterCall: CREATED, NOTIFIED, ACKNOWLEDGED, RESOLVED, DELIVERY_FAILED | Endpoint receipt establishes NOTIFIED. Manager receives initial and repeat notification if unanswered (Q-34/Q-35); a Manager with active membership and HANDLE_WAITER_CALL atomically claims the NOTIFIED call; only the assigned handler with current grant resolves in the proposed model. Re-routing preserves reference; customer sees pending and acceptance updates. Retry/escalation timing TBD. |

P-BOOK proposes a positive guest count, capacity checks, and a valid half-open interval [start, end). Failed changes retain the original booking. The end instant releases the table even if the state update is delayed. D-02/D-03 cover local-time rules, cleaning buffers, cancellation, no-shows, and early release. Pending manual requests do not reserve capacity in current design proposal; pending request expiry and any future hold policy TBD.

P-PAY proposes one pre-order per reservation, positive quantities, item-price snapshots, and a quote bound to amount and currency. Q-29 sets checkout expiry at 30 minutes from checkout start; release temporary session and allow eligible checkout restart when no unresolved/successful payment prevents it. Proposed restart design: reopen the same EXPIRED order only while its reservation and items remain eligible and no unresolved or successful attempt exists. Refresh the quote and checkout deadline, preserving prior attempt history; this is a design choice, not a stakeholder-specified identity rule. Drafts add no table hold.

### Checkout exits and financial consistency

| Situation | Reservation | PreOrder | Payment |
| --- | --- | --- | --- |
| Customer explicitly cancels before initiating payment | CONFIRMED until separate visit cancellation or booked end | CANCELLED | No attempt created |
| Customer leaves before initiating payment | CONFIRMED until separate cancellation or booked end | DRAFT before checkout starts; after start, expire at 30 minutes and permit eligible restart | No attempt created |
| Verified payment success while the visit/order remains eligible | CONFIRMED | PAID; handoff tracked separately | SUCCEEDED |
| Verified payment rejection | CONFIRMED | AWAITING_PAYMENT until permitted retry/cancellation/expiry | FAILED |
| Payment times out | CONFIRMED until booked end/cancellation | AWAITING_PAYMENT while eligible | UNKNOWN; reconcile, no new attempt |
| Customer closes the app after initiation | Reservation lifecycle continues independently | AWAITING_PAYMENT while eligible; browser closure does not cancel a provider operation | INITIATED or UNKNOWN; reconcile |
| Checkout deadline passes or visit is cancelled/expires while payment is unresolved | CONFIRMED until its own end, or CANCELLED/EXPIRED through its separate lifecycle; payment does not extend it | REVIEW_REQUIRED; no fulfilment handoff | Preserve INITIATED/UNKNOWN and reconcile |
| Verified success arrives for a cancelled/expired/ineligible order or visit | No automatic rebooking | REVIEW_REQUIRED; no automatic fulfilment | SUCCEEDED; retain financial truth and route for authorized review |

A late verified rejection records `FAILED` and leaves an ineligible order in `REVIEW_REQUIRED` until closure rules are agreed. Q-31/Q-32 record refund eligibility: applicable cancellation policy, unavailable service/dishes, erroneous/duplicate payment or legal entitlement. Verify late success, notify manager, initiate refund automatically where possible or resolve under policy. Use original payment method when supported. Q-48 assigns investigation to designated restaurant payment operations contact with provider coordination; managers and customers receive status updates. Exact refund amounts, paid-order changes and provider contracts TBD.

Initiation checks eligibility and registers the attempt together. Cancellation and expiry check the same state. If initiation wins, reconcile or review the existing attempt. An `INITIATED` or `UNKNOWN` attempt blocks a fresh one. Duplicate results resume unfinished effects without repeating charges, orders, or handoffs. `SUCCEEDED` never regresses. Coordination and scheduling mechanisms remain open.

## Proposed staff permissions

P-STAFF is a least-privilege proposal supporting FR-012–FR-014 and NFR-006. All staff operations are scoped to the staff member's authorized restaurant; customer operations are scoped to the customer's own visit in the prototype. Authentication/authorization for restaurant management is mandatory (NFR-006); the identity mechanism and default Permission grants remain TBD.

| Action | Customer | Manager permission |
| --- | --- | --- |
| View public availability | Public projection only | Public projection only |
| Create booking/pre-order; own payment or call | Own authorized visit | No by employee status alone |
| View reservation details | Own records | VIEW_RESERVATIONS |
| Manage or approve reservations | Own permitted changes | MANAGE_RESERVATIONS / CONFIRM_RESERVATION |
| View / manage pre-orders | Own order | VIEW_PREORDERS / MANAGE_PREORDERS |
| Manage availability | No | MANAGE_AVAILABILITY |
| Receive waiter calls | Initiate own call | RECEIVE_WAITER_CALL |
| Acknowledge and resolve | No | HANDLE_WAITER_CALL |
| Edit non-POS menu information | No | MANAGE_MENU |
| Initiate eligible refund | No | ISSUE_REFUND |
| Manage employee grants | No | MANAGE_STAFF_PERMISSIONS |
| Blacklist customers or edit provider results | No | No |

Manager is the sole employee type; each action checks the explicit permission within the active restaurant membership. Default grants, grant delegation and identity remain design work. Restaurant workflows without table-service duties need not grant service-call permissions. This does not change initial target restaurant scope.

### Multiple responsibilities per employee

P-STAFF defines one Manager membership per User and restaurant, with a restaurant-scoped Set of Permission values. There is no separate Waiter actor, employee subclass or StaffRole enum. The same person may have different permissions at different restaurants; no grant crosses restaurant boundaries. Default grants and identity mechanism remain open in D-11.
