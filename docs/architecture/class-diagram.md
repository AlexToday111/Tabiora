# Class Models

**Proposed logical models (domain revision).** The six project design choices recorded on 2026-12-04 are incorporated below; this does not assert independent stakeholder approval. PlantUML sources and their compiled PNGs use the revised Manager and payment models. The sources express logical contracts, not implemented classes or a proven runtime. See the [lifecycle model](../requirements/functional-requirements.md#proposed-lifecycle-model) for state definitions.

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

[Full-size PNG](../../assets/diagrams/domain-class-diagram/domain-class-diagram.png) · [PlantUML](../../assets/diagrams/domain-class-diagram/domain-class-diagram.puml)

The overview shows visit entities and their relationships. Focused views add attributes and operations. Multiplicities follow the proposals, including one pre-order per reservation under P-PAY.

## Booking and reservation

![Booking and reservation class model](../../assets/diagrams/booking-class-diagram/booking-class-diagram.png)

[Full-size PNG](../../assets/diagrams/booking-class-diagram/booking-class-diagram.png) · [PlantUML](../../assets/diagrams/booking-class-diagram/booking-class-diagram.puml)

Customer–Reservation and FloorPlan–RestaurantTable are ordinary associations. Availability depends on the requested interval and authoritative reservations. Capacity is a validation input.

BookingService coordinates previews, creation, changes, and delivery recording. BookingAuthority owns the atomic decision under [ADR-001](adr/adr-001-authoritative-booking.md). A restaurant selects `AUTOMATIC` (POS confirmation) or `MANUAL` (manager confirmation) mode. The authoritative source remains the POS or designated central reservation system (Q-20); both modes must use its atomic contract. A pending manual request does not reserve capacity in this proposal. Only an authoritative commit creates a confirmed reservation. A rejected request is not a cancelled confirmed booking. A late change (less than two hours before the original arrival time, Q-25) requires restaurant confirmation and atomic revalidation. `ReservationChangeRequest` records proposed changes separately; the original booking remains intact until the change commits. Q-24 permits changes to date/time, party size and special requests, not restaurant. A change at exactly two hours is not late. Reservation and handoff use separate [lifecycles](../requirements/functional-requirements.md#proposed-lifecycle-model).

**Traceability:** FR-004–FR-005, FR-009, FR-012, FR-020; NFR-004; AC-001, AC-004–AC-006.

## Ordering and payment

![Ordering and payment class model](../../assets/diagrams/ordering-class-diagram/ordering-class-diagram.png)

[Full-size PNG](../../assets/diagrams/ordering-class-diagram/ordering-class-diagram.png) · [PlantUML](../../assets/diagrams/ordering-class-diagram/ordering-class-diagram.puml)

PreOrder owns OrderItems by composition. Drafts may be empty. CONFIRMED_UNPAID is the proposed release-1 accepted order state when online prepayment is not required. The exact acceptance and cancellation contract remains open. To model Q-29 consistently with one pre-order per reservation, the proposed restart reopens the same expired draft only when still eligible and no unresolved or successful attempt exists; refresh items, quote and checkout deadline without deleting attempt history. Submission requires a valid item under P-PAY. An OrderItem references MenuItem and snapshots its quoted unit price. Menu–MenuItem remains an ordinary association.

OrderService validates items, quotes, tracks order state, and coordinates handoff through POSIntegration. PaymentService manages attempts, verification, and reconciliation through PaymentProviderPort. Payment records an attempt for exactly one target: a PreOrder or RestaurantBill (XOR). RestaurantBill is a local POS snapshot with a reference, version, remaining amount and currency, linked to a verified active visit; a reservation link is optional. The POS remains authoritative. Bill payment never follows automatically from a successful prepayment. A separate `Refund` records a requested return against a verified successful payment, with amount, currency, provider reference and an independent proposed lifecycle (`REQUESTED`, `PROCESSING`, `SUCCEEDED`, `FAILED`, `UNKNOWN`). Refund eligibility follows Q-31/Q-32 and the restaurant policy; partial refunds are a model capability, not a blanket entitlement. No more than the verified paid amount may be refunded, including pending or unknown refund attempts in the reserved refundable balance. Provider-confirmed outcomes are authoritative; duplicates must be idempotent and unresolved outcomes reconciled. A refund does not overwrite the original payment status. [ADR-002](adr/adr-002-verified-payment-and-restaurant-handoff.md) covers eligibility and late results. [UC-06](../requirements/use-cases.md#uc-06--pay-the-restaurant-bill) covers the separate bill.

**Traceability:** FR-006–FR-009; FR-011 integration concept only; NFR-005, NFR-008; AC-002, AC-005–AC-006.

## Restaurant staff and operations

![Staff and operations class model](../../assets/diagrams/staff-class-diagram/staff-class-diagram.png)

[Full-size PNG](../../assets/diagrams/staff-class-diagram/staff-class-diagram.png) · [PlantUML](../../assets/diagrams/staff-class-diagram/staff-class-diagram.puml)

Customer specializes User. Manager is a restaurant-scoped membership of a User, with a Set of explicit Permission values. One person may have different permission sets in different restaurants. There is no separate Waiter class or StaffRole enum. The [permission matrix](../requirements/functional-requirements.md#proposed-staff-permissions) defines their scopes and candidate actions.

CallService coordinates call creation, routing, acknowledgement, and resolution. StaffNotifier reports endpoint receipt or failure. StaffOperationsService checks active restaurant membership and the permission required for each action. Initial call routing and re-notification target the manager (Q-34/Q-35); only explicitly authorized staff may acknowledge or resolve. The public availability projection exposes table availability for a selected interval, not individual reservation records; booking, order creation and management require authorization (Q-33c clarified by the project choice). The exact permission assignment and escalation timing remain open.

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
