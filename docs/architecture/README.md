# Architecture and UML

**Design-stage architecture.** Partner contracts and application tests remain unverified. See [source precedence](architecture-baseline.md#consolidation-sources-and-precedence).

## Reading order

Start with the [Architecture Baseline v1.1](architecture-baseline.md) and [Architecture Map](architecture-map.md), then follow the decisions and UML views below. The [constraints](../requirements/architectural-constraints.md) explain integration boundaries. Open choices are in the [decision register](../requirements/open-questions.md).

## Architecture decisions and operations

| Document | Status and focus |
| --- | --- |
| [ADR-001 Single Authoritative Booking Mechanism](adr/adr-001-authoritative-booking.md) | Selected POS/designated authority and per-restaurant confirmation mode; atomic contract/verification pending |
| [ADR-002 Verified Payment and Recoverable Restaurant Handoff](adr/adr-002-verified-payment-and-restaurant-handoff.md) | Selected separate Refund, verified payment, eligibility and acknowledged handoff; provider contracts pending |
| [Deployment & Operational View](deployment-operational-view.md) | Google Docs technical proposals retained: Spring Boot/PostgreSQL, outbox, recovery, observability and release gates |

## Diagram index

The [diagram catalogue](../../assets/diagrams/README.md) includes the four architectural views, full engineering sequences and compact report figures. Each entry has an editable source and PNG.

| View | Current diagram | Main traceability |
| --- | --- | --- |
| Logical architecture | [Architecture Map](architecture-map.md) | FR-001–FR-014, NFR-002, NFR-004–NFR-006, NFR-008, AC-001–AC-006, ADR-001, ADR-002 |
| Use cases | [General](../requirements/use-cases.md#general-use-case-diagram) | FR-001–FR-026; AC-001, AC-005 |
| Use cases | [Customer](../requirements/use-cases.md#customer-use-case-diagram) | FR-001–FR-011, FR-015–FR-026 |
| Use cases | [Manager service-call focus](../requirements/use-cases.md#manager-service-call-use-case-diagram) | FR-013–FR-014; P-STAFF/P-CALL |
| Use cases | [Manager](../requirements/use-cases.md#manager-use-case-diagram) | FR-012–FR-014; NFR-006; P-STAFF |
| Classes | [General domain](class-diagram.md#general-domain-model) | Core visit entities; FR-017–FR-019 remain Should Have |
| Classes | [Booking/reservation](class-diagram.md#booking-and-reservation) | FR-004–FR-005, FR-009, FR-020; NFR-004 |
| Classes | [Ordering/payment](class-diagram.md#ordering-and-payment) | FR-006–FR-009; AC-002, AC-005–AC-006 |
| Classes | [Staff/operations](class-diagram.md#restaurant-staff-and-operations) | FR-010, FR-012–FR-014; NFR-006 |
| Sequence | [Table reservation](sequence-diagram.md#table-reservation) | UC-02; atomic booking invariant |
| Sequence | [Pre-order/checkout exit](sequence-diagram.md#pre-order-and-payment) | UC-03; confirmation, unpaid cancellation and abandonment |
| Sequence | [Payment outcomes](sequence-diagram.md#payment-initiation-and-outcomes) | UC-03; verified results, timeout, late success and review |
| Sequence | [Separate bill payment](sequence-diagram.md#separate-restaurant-bill-payment) | UC-06, FR-011, ADR-002; active visit and verified settlement |
| Sequence | [Waiter call](sequence-diagram.md#waiter-call) | UC-04; routing, receipt, acknowledgement, resolution |
| State | [PreOrder](../../assets/diagrams/state-preorder/state-preorder.png) | Lab 8, FR-007–FR-009, P-PAY |
| State | [Payment](../../assets/diagrams/state-payment/state-payment.png) | Lab 8, FR-008, NFR-005, NFR-008, P-PAY |
| State | [Refund](../../assets/diagrams/state-refund/state-refund.png) | Q-31/Q-32, FR-008/013, ADR-002; independent refund lifecycle |
| State | [WaiterCall](../../assets/diagrams/state-waiter-call/state-waiter-call.png) | Lab 8, FR-010, FR-014, P-CALL |

[Source and PNG file index](../../assets/diagrams/README.md#files)

## Scope and modelling conventions

The [functional requirements](../requirements/functional-requirements.md) define scope, priorities, [proposed states](../requirements/functional-requirements.md#proposed-lifecycle-model), and [staff permissions](../requirements/functional-requirements.md#proposed-staff-permissions). The [deployment view](deployment-operational-view.md) groups logical modules in one proposed backend. Bill payment (FR-011) and reservation changes (FR-020) have logical sequences; pre-order changes (FR-021) retain their use case and still need preparation/financial adjustment contracts.

## Geographical expansion assessment

P-SCALE assumes a [single-region pilot](../overview.md#target-businesses-and-planning-scale). Before adding a country (e.g. China), revisit D-01/D-02/D-05/D-08 and P-SCALE.

| Concern | Evidence needed |
| --- | --- |
| Locale and time zones | Reviewed translations, localized menus, formats, restaurant-local times, cross-zone/midnight/clock-change tests |
| Data governance | Country-specific privacy, residency, transfer, retention and access assessment |
| Network and capacity | Regional latency/failure measurements, workload estimates and deployment/rollback options |
| Payments and POS | Currency/method availability, verification, reconciliation, adapter tests and all-channel authority contract |
| Operations | Regional probes, UNKNOWN/review queues, handoff failures and recovery ownership |

No international rollout, regional placement or move to microservices is assumed.

## Superseded diagrams and maintenance

The focused views replace the earlier combined class and sequence models. The [source guide](../../assets/diagrams/README.md#files) maps maintained sources to exports and gives the validation workflow.

[Back to project documentation](../../README.md#documentation)
