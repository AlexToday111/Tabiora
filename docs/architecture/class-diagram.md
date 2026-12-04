# Class Models

**Proposed logical models.** The [lifecycle model](../requirements/functional-requirements.md#proposed-lifecycle-model) defines state rules; the UML specifies contracts, not implemented classes.

## How the top-down design was derived

The core workflows in FR-001–FR-014 determine the domain objects and which responsibilities need separate lifecycles.

| High-level concept | Decomposition | Reason for the classes/relationships | Supported workflow |
| --- | --- | --- | --- |
| Restaurant and seating | Restaurant, FloorPlan, RestaurantTable, Reservation, ReservationChangeRequest | A floor plan displays tables; a reservation links a customer and one table to an interval. Table identity/capacity is separate from time-dependent availability. Ordinary associations avoid inventing deletion ownership. | UC-01 discovery; UC-02 atomic booking |
| Planned food and payment | PreOrder, OrderItem, MenuItem, RestaurantBill, Payment, Refund | Items belong to one draft/order, so composition is appropriate. MenuItem remains a referenced product; OrderItem snapshots its quoted price. Payment is an attempt with a provider outcome, not the order itself. | UC-03 draft, checkout exit, payment and late-result handling |
| Restaurant service | User, Manager membership, Permission, WaiterCall | A person can have a different set of responsibilities in each restaurant. Manager is the sole employee type; restaurant-scoped Permission determines responsibilities. A call has its own receipt/acknowledgement/resolution lifecycle. | UC-04 call handling; UC-05 staff operations |
| Later personalization | ActivityLog, PreferenceProfile, Recommendation | Recorded activity, derived preferences and suggested choices are different facts. They remain Should Have concepts, not extra core booking dependencies. | UC-08, FR-017–FR-019 |

BookingService, OrderService, PaymentService, and CallService coordinate those workflows. Operations match the [sequence diagrams](sequence-diagram.md). Ports isolate the authoritative booking decision, provider result, restaurant acknowledgement, and notification receipt.

## General domain model

![General domain model](../../assets/diagrams/domain-class-diagram/domain-class-diagram.png)

The overview shows visit entities and their relationships. Focused views add attributes and operations. Multiplicities follow the proposals, including one pre-order per reservation under P-PAY. [Full-size PNG](../../assets/diagrams/domain-class-diagram/domain-class-diagram.png) · [PlantUML](../../assets/diagrams/domain-class-diagram/domain-class-diagram.puml)

## Booking and reservation

![Booking and reservation class model](../../assets/diagrams/booking-class-diagram/booking-class-diagram.png)

Customer–Reservation and FloorPlan–RestaurantTable are ordinary associations. Availability depends on the requested interval and authoritative reservations. Capacity is a validation input. [Full-size PNG](../../assets/diagrams/booking-class-diagram/booking-class-diagram.png) · [PlantUML](../../assets/diagrams/booking-class-diagram/booking-class-diagram.puml)

BookingService coordinates previews, creation, changes and delivery; BookingAuthority commits atomically in AUTOMATIC or authorized MANUAL mode (Q-20). ReservationChangeRequest separates proposed changes from the original allocation. Only the authority commits; pending has no hold, rejection does not cancel a confirmed booking, and conflicting changes preserve it. Q-24/25 allow date/time, party size and requests (not restaurant); changes less than two hours before arrival require approval, exactly two hours does not. See [ADR-001](adr/adr-001-authoritative-booking.md) and [P-BOOK lifecycle](../requirements/functional-requirements.md#proposed-lifecycle-model).

**Traceability:** FR-004–FR-005, FR-009, FR-012, FR-020; NFR-004; AC-001, AC-004–AC-006.

## Ordering and payment

![Ordering and payment class model](../../assets/diagrams/ordering-class-diagram/ordering-class-diagram.png)

PreOrder composes OrderItems; drafts may be empty, submission requires valid items. OrderItem references MenuItem and snapshots unit price; Menu–MenuItem is an association. R1 CONFIRMED_UNPAID and proposed eligible same-draft restart (one pre-order per reservation, fresh quote/deadline, preserved attempt history) follow [P-PAY](../requirements/functional-requirements.md [Full-size PNG](../../assets/diagrams/ordering-class-diagram/ordering-class-diagram.png) · [PlantUML](../../assets/diagrams/ordering-class-diagram/ordering-class-diagram.puml)#proposed-lifecycle-model); acceptance/cancellation details remain open.

OrderService owns item/quote eligibility and handoff; PaymentService verifies attempts through PaymentProviderPort. Each Payment targets exactly one PreOrder or RestaurantBill (XOR). RestaurantBill is an authoritative POS snapshot (reference/version/remaining amount/currency), linked to a verified visit with optional reservation. Prepayment does not settle it. Refund is separate, with provider reference, amount/currency and independent REQUESTED/PROCESSING/SUCCEEDED/FAILED/UNKNOWN states; Q-31/32 policy, atomic refundable balance, idempotency and original Payment immutability follow [ADR-002](adr/adr-002-verified-payment-and-restaurant-handoff.md). Partial refund is a capability, not entitlement. [UC-06](../requirements/use-cases.md#uc-06--pay-the-restaurant-bill) specifies bill payment.

**Traceability:** FR-006–FR-009; FR-011 integration concept only; NFR-005, NFR-008; AC-002, AC-005–AC-006.

## Restaurant staff and operations

![Staff and operations class model](../../assets/diagrams/staff-class-diagram/staff-class-diagram.png)

Customer specializes User. Manager is a restaurant-scoped membership of a User, with a Set of explicit Permission values. One person may have different permission sets in different restaurants. There is no separate Waiter class or StaffRole enum. The [permission matrix](../requirements/functional-requirements.md [Full-size PNG](../../assets/diagrams/staff-class-diagram/staff-class-diagram.png) · [PlantUML](../../assets/diagrams/staff-class-diagram/staff-class-diagram.puml)#proposed-staff-permissions) defines their scopes and candidate actions.

CallService owns call state; StaffNotifier reports receipt/failure; StaffOperationsService checks active membership and Permission. Initial/repeat routing targets Manager (Q-34/35); only permitted staff handle calls. Public availability excludes personal bookings (Q-33c); booking, order creation and management require authorization. Permission assignment and escalation timing remain open.

**Traceability:** FR-010, FR-012–FR-014, FR-027; NFR-002, NFR-006; AC-004.

## Contract and result interpretation

Identifier and DateTime are logical types. Protocol and error formats remain TBD.

| Result | Meaning |
| --- | --- |
| AvailabilityResult | Table available or unavailable, `INVALID` input, or `SOURCE_UNAVAILABLE` when the authoritative preview cannot be obtained. |
| BookingResult | Service-level results include `PENDING_CONFIRMATION` (request reference) and `REJECTED` (authorized manager denial). Authority create/change results are `CONFIRMED` (authoritative reference), `CONFLICT`, `INVALID`, or `SOURCE_UNAVAILABLE`; an unknown cancellation is reconciled, not locally confirmed. See [ADR-001](adr/adr-001-authoritative-booking.md). |
| ProviderResult | Verified success, verified rejection, or no verified terminal result. |
| DeliveryResult | Recipient acknowledgement or receipt, or failure to establish it. |
| FulfilmentDecision | `PAID` when eligible, `REVIEW_REQUIRED` when ineligible after verified success. |

`cancelUnpaid` and `expireUnpaid` require that no attempt is unresolved or successful. `reviewUnresolved` preserves the provider reference when eligibility closes.

## Review notes

Loyalty, tax/discount algorithms, and generic login operations remain deferred under D-13. Refund execution and the separate bill target are design proposals; release timing, provider and policy details remain open. Pending request expiry, permission assignment rules, refund retry limits and exact provider contracts are not finalized. See the [decision register](../requirements/open-questions.md) for remaining contract and policy choices.

[Back to architecture and UML](README.md)
