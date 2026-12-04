# Use Cases

**Design specification.** Priorities follow the [functional requirements](functional-requirements.md). Policies follow the [proposal register](open-questions.md#proposal-register). NFR-006 requires authenticated, authorized management access. See the [permission matrix](functional-requirements.md#proposed-staff-permissions) for restaurant-scoped Manager permissions.

## General use-case diagram

![General Tabiora use cases](../../assets/diagrams/use-case-general/use-case-general.png)

[Full-size PNG](../../assets/diagrams/use-case-general/use-case-general.png) · [PlantUML source](../../assets/diagrams/use-case-general/use-case-general.puml)

Customer and Manager use Tabiora; Manager is the sole employee actor. Payment Provider and Restaurant/POS are external actors. Filtering extends search; booking includes a conflict check. Prepayment and bill payment are separate use cases.

## Customer use-case diagram

![Customer use cases](../../assets/diagrams/use-case-customer/use-case-customer.png)

[Full-size PNG](../../assets/diagrams/use-case-customer/use-case-customer.png) · [PlantUML source](../../assets/diagrams/use-case-customer/use-case-customer.puml)

This focused view covers discovery and booking. The availability preview is advisory; booking checks conflicts at confirmation. Ordering, payment, and waiter calls appear in the general view and the use-case specifications below.

## Manager service-call use-case diagram

![Manager service-call use cases](../../assets/diagrams/use-case-waiter/use-case-waiter.png)

[Full-size PNG](../../assets/diagrams/use-case-waiter/use-case-waiter.png) · [PlantUML source](../../assets/diagrams/use-case-waiter/use-case-waiter.puml)

This is a focused view of the same Manager actor, not a separate role. FR-014 receipt, call handling and pre-order access depend on explicit permissions.

## Manager use-case diagram

![Manager use cases](../../assets/diagrams/use-case-manager/use-case-manager.png)

[Full-size PNG](../../assets/diagrams/use-case-manager/use-case-manager.png) · [PlantUML source](../../assets/diagrams/use-case-manager/use-case-manager.puml)

FR-012/FR-013 require staff management. P-STAFF allocates actions to Manager by Permission. Availability changes depend on D-02, menu editing is a D-10 candidate, and FR-027 remains excluded.

## Detailed use-case specifications

Flows name the proposals they use. Open targets, deadlines, and business rules remain TBD.

### UC-01 — Discover a restaurant

| Field | Specification |
| --- | --- |
| Actor | Customer |
| Preconditions | Restaurant information is available from an agreed source; data ownership/freshness remains D-10. |
| Trigger | Customer searches for a place to visit. |
| Main flow | 1. Enter a search and supported filters. 2. Receive matching restaurants. 3. Select a restaurant. 4. Review restaurant information, floor plan, and menu. 5. Select a visit interval to preview table availability. |
| Alternative flows | No matches: show an empty result and allow filter changes. Invalid filters: identify the invalid input. Information/integration unavailable: show the failure and do not represent missing data as confirmed availability. |
| Postconditions | Customer has information for a possible visit; no reservation or payment has been created. |
| Related requirements | FR-001–FR-004, FR-006; NFR-007, NFR-009–NFR-010 |

### UC-02 — Reserve a table

| Field | Specification |
| --- | --- |
| Actor | Customer; Restaurant/POS participates through the chosen authority/integration boundary. |
| Preconditions | A restaurant, table, and interval are selected; the customer reference and source of booking authority are defined for the scenario. P-BOOK proposes valid interval and table-capacity checks. |
| Trigger | Customer requests confirmation of a selected table and time. |
| Main flow | 1. Preview availability. 2. Customer confirms the request with guest count. Manual mode requires Manager approval; automatic mode submits immediately. 3. BookingService asks BookingAuthority to atomically validate and create if still available. 4. Return a reservation reference and CONFIRMED under P-BOOK. 5. Deliver confirmed information to the restaurant and separately record its acknowledgement/delivery failure under P-INTEGRATION. |
| Alternative flows | Invalid interval/capacity: return `INVALID` (proposed validation). Authoritative preview shows table unavailable: choose another option. Concurrent winner: return `CONFLICT` without a second booking. Authority result missing: return `SOURCE_UNAVAILABLE` and leave confirmation unestablished. Restaurant handoff failed: retain `CONFIRMED` with failed delivery and expose the recovery need. Retry and escalation remain D-06. |
| Postconditions | `CONFIRMED` establishes one reservation. `CONFLICT` and `INVALID` create none. After `SOURCE_UNAVAILABLE`, the authority may still need to resolve whether a write committed. Confirmation does not depend on optional prepayment under P-BOOK. Failed delivery does not free a booked table; the booked end releases the interval and moves it to `EXPIRED` under the proposal. |
| Related requirements | FR-004–FR-005, FR-009; NFR-001, NFR-004, NFR-008; AC-001, AC-004–AC-006 |

[Reservation sequence](../architecture/sequence-diagram.md#table-reservation)

### UC-03 — Create a pre-order and choose whether to pay

| Field | Specification |
| --- | --- |
| Actor | Customer; Payment Provider and Restaurant/POS participate only if payment is initiated. |
| Preconditions | P-PAY proposes an owned CONFIRMED reservation, available menu/pricing data and finite checkout validity. No payment attempt exists at draft creation. |
| Trigger | Customer selects dishes and a ready time for the visit. |
| Main flow | 1. Create DRAFT. 2. Add dishes/quantities. 3. Validate items and quote amount/currency. 4. Customer confirms: if online payment is not required, validate acceptance, record CONFIRMED_UNPAID and hand off without a Payment. Otherwise confirm before the checkout deadline. 5. Recheck eligibility and record INITIATED plus AWAITING_PAYMENT as one logical decision. 6. Verify provider result. 7. If successful and still eligible, record SUCCEEDED/PAID and hand off the paid order. |
| Alternative flows | Invalid items/quote: correct DRAFT. Explicit cancel before initiation: CANCELLED, no Payment record. Leave before initiation: DRAFT if checkout has not started; otherwise expire at the 30-minute deadline and release the session. Eligible restart reopens the same draft with fresh quote/deadline in the proposed model. Verified rejection: FAILED; eligible order stays AWAITING_PAYMENT. An ineligible order already in REVIEW_REQUIRED remains there pending closure. A rejection provides no refundable funds. Timeout: UNKNOWN, reconcile, no new attempt. Closing the app after initiation does not cancel payment. Expiry/cancellation while unresolved or verified success after ineligibility: REVIEW_REQUIRED, preserve financial truth, no automatic handoff/rebooking. Duplicate results resume unfinished effects once. Handoff pending or failed does not erase PAID or CONFIRMED_UNPAID; retry the same business reference. |
| Postconditions | The current order/payment state is explicit; cancellation and abandonment are distinct from provider rejection. Reservation stays independent and occupies only its finite booked interval. Checkout deadline and eligible refund/review are recorded; exact restart, retry and partner contracts remain D-03–D-06. |
| Related requirements | FR-006–FR-009; NFR-005, NFR-008; AC-002, AC-005–AC-006; P-BOOK/P-PAY refinements are proposed. |

[Draft and checkout exits](../architecture/sequence-diagram.md#pre-order-and-payment) · [Payment outcomes](../architecture/sequence-diagram.md#payment-initiation-and-outcomes)

### UC-04 — Call a waiter and handle the request

| Field | Specification |
| --- | --- |
| Actor | Customer and Manager |
| Preconditions | Customer is in the restaurant; verify active visit by QR code or manual staff fallback (Q-36). Staff access is authorized for that restaurant. Acknowledgement/resolution are P-CALL/P-STAFF proposals. |
| Trigger | Customer requests waiter assistance. |
| Main flow | 1. Validate context and create a call reference in CREATED. 2. Route to Manager with RECEIVE_WAITER_CALL in the restaurant. 3. Record endpoint receipt as NOTIFIED. 4. Manager with active membership and HANDLE_WAITER_CALL atomically claims the NOTIFIED call; state becomes ACKNOWLEDGED. 5. The assigned Manager provides service and records RESOLVED if still authorized. |
| Alternative flows | Invalid context: reject without creating a call. Notification failure/unknown receipt: retain DELIVERY_FAILED and tell the customer that delivery failed, without claiming a Manager saw it. Repeat notification to Manager under retry policy. Unauthorized or conflicting acknowledgement: reject the mutation and show the current permitted state. No staff response: repeat notification to Manager; show pending, then customer acceptance update (Q-35). Retry timing remains open. |
| Postconditions | A valid call is retained with its current state and restaurant context. Device receipt, human acknowledgement, and resolution remain distinguishable. |
| Related requirements | FR-010, FR-014; NFR-002, NFR-006, NFR-008; AC-004 |

[Waiter-call sequence](../architecture/sequence-diagram.md#waiter-call)

### UC-05 — Manage restaurant reservations and pre-orders

| Field | Specification |
| --- | --- |
| Actor | Manager, with explicit restaurant-scoped permissions. |
| Preconditions | Authenticated Manager has required Permission in active restaurant membership. Grants in another restaurant confer no access. Exact default grants remain D-11. |
| Trigger | Incoming reservation/pre-order or staff request to review/manage it. |
| Main flow | 1. Select an authorized restaurant context. 2. View incoming reservation/pre-order records. 3. Select a permitted action. 4. Validate current state and authorization. 5. Record the accepted change and show the resulting state. Exact management transitions remain TBD and are not claimed as approved. |
| Alternative flows | Unauthorized/cross-restaurant access: deny without data change. Record changed concurrently: show current state and do not apply a stale action. Availability change: use the common booking authority, never invalidate an existing booking silently. Menu editing: non-POS-owned content may be changed by a permitted Manager; POS-owned items/prices are synchronized (Q-21). Integration unavailable: expose failure/current delivery status. |
| Postconditions | Only a permitted restaurant-scoped action changes data; read access does not imply management permission. Provider payment results cannot be edited by staff. |
| Related requirements | FR-012–FR-014, FR-027; NFR-006, NFR-008; AC-004–AC-005 |

### UC-06 — Pay the restaurant bill

| Field | Specification |
| --- | --- |
| Actor | Customer; Payment Provider; Restaurant/POS |
| Preconditions | Verified active visit (QR or authorized manual fallback); the correct POS bill and authoritative amount can be obtained. The POS owns bill amount; exact adjustment/settlement contract remains D-05. |
| Trigger | Customer chooses to settle the restaurant bill by phone. |
| Main flow | 1. Obtain and show the intended bill/amount. 2. Customer selects a supported payment method and confirms. 3. Re-read the authoritative bill version and amount, reject a stale snapshot and register one eligible attempt through the provider boundary. 4. Verify the outcome. 5. Show the verified payment result and track POS settlement acknowledgement separately; retry settlement using the original attempt reference, not a second charge. |
| Alternative flows | Bill unavailable/changed: do not initiate against an unverified amount. Rejection/unknown outcome: use P-PAY's attempt safeguards; never show a timeout as payment success. Duplicate results: do not settle twice. Partial/split payment, refunds, and bill adjustments remain unspecified. |
| Postconditions | The customer sees the known payment outcome. A successful pre-order payment is not assumed to settle any later restaurant bill. |
| Related requirements | FR-011; NFR-005, NFR-008; AC-002, AC-005 |

Bill contract details remain open. The [separate bill-payment sequence](../architecture/sequence-diagram.md#separate-restaurant-bill-payment) covers UC-06; prepayment has its own sequence.

### UC-07 — Modify a reservation or pre-order

| Field | Specification |
| --- | --- |
| Actor | Customer |
| Preconditions | Customer owns the record; FR-020/FR-021 are selected Should Have work. The two-hour threshold and editable fields are recorded; paid-order policy must be agreed (D-03–D-04). |
| Trigger | Customer requests an allowed change; less than two hours before arrival requires restaurant approval. |
| Main flow | 1. Retrieve current record. 2. Check ownership, allowed state, fields, and deadline. 3. Validate the proposed changes. 4. For booking changes, enforce the same no-overlap invariant. 5. Record the change and update the restaurant as applicable. |
| Alternative flows | Late eligible change: request Manager approval; forbidden change: reject. Conflicting booking change: reject and retain the original under P-BOOK. Paid amount difference: block until an approved adjustment policy exists; no automatic refund rule is assumed. Integration failure: retain explicit handoff status. |
| Postconditions | A permitted change is recorded, or the original remains intact under the proposal. |
| Related requirements | FR-020–FR-021; NFR-004, NFR-008; AC-005 |

### UC-08 — Later visit enhancements

| Field | Specification |
| --- | --- |
| Actor | Customer |
| Preconditions | Relevant Should/Could capability is selected for a release and its unresolved rules are agreed. |
| Trigger | Customer views occupancy, receives personalization/advice, orders additional dishes, or records favorites/feedback. |
| Main flow | Perform the selected capability using the current restaurant/customer context. Activity and profiles support recommendations; additional ordering and feedback remain independent optional capabilities. |
| Alternative flows | No profile/history, missing occupancy data, unsupported connection/media, or unavailable dishes: explain missing information and use only an agreed fallback. No invented default recommendation or metric is required. |
| Postconditions | Only selected capabilities produce their intended information or customer record; no priority is promoted by this grouping. |
| Related requirements | FR-015–FR-019 (Should), FR-022–FR-026 (Could), NFR-012 (Could); D-09, D-12 |

[Architecture and UML](../architecture/README.md) · [Class models](../architecture/class-diagram.md)
