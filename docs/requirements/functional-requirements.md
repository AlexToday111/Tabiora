# Functional Requirements

Requirements retain original MoSCoW priorities and identifiers. [Requirements Elicitation](Requirements%20Elicitation.md) records stakeholder answers; [decision register](open-questions.md) separates project design choices. Q-12 phases delivery: Must Have is product priority, not a claim all Must Have capabilities ship in release 1.

## Must Have

[FR-001–014 · canonical definition, priority and acceptance](Requirements.md#must-have).

## Should Have

[FR-015–021 · canonical definition, priority and acceptance](Requirements.md#should-have).

## Could Have

[FR-022–026 · canonical definition, priority and acceptance](Requirements.md#could-have).

## Won't Have

[FR-027 · canonical definition, priority and acceptance](Requirements.md#wont-have).

## Undefined details

Q-25/Q-27 establish a two-hour threshold before arrival with restaurant approval for later changes. Q-14 identifies additional filters. Unspecified implementation parameters remain TBD. See the [open questions](open-questions.md).

## Interpretation and verification

The [canonical register](Requirements.md#table-1--functional-requirements-fr) defines observable acceptance for FR-001–027. The [requirement crosswalk](requirement-traceability.md) connects each to its design, release allocation and planned test. Lifecycle and authorization details follow below.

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

## Release-specific acceptance

Q-13/Q-15b require basic customer confirmation, cancellation and order-ready updates in R1. FR-005 cancellation follows the restaurant policy before arrival, with refund terms shown before submission (Q-28). Under FR-006, essential menu text remains usable on slow connections in R1 (Q-46). FR-013 includes restaurant-scoped records and downloadable transaction reports under Q-17/Q-18; use only available financial records. Online collection and eligible refunds start in R2. See the [acceptance catalogue](Requirements.md) and [planned cases](../development/implementation-testing.md#additional-planned-acceptance-cases).
