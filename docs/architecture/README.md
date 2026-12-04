# Architecture and UML

**Proposed design.** Architecture narrative and ADRs consolidate Zakhar's recorded answers and the Google Docs technical proposals. The revised diagrams and verification registers use the same design baseline; partner verification and application tests remain outstanding. See [source precedence](architecture-baseline.md#consolidation-sources-and-precedence).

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

P-SCALE assumes a [single-region pilot](../overview.md#target-businesses-and-planning-scale). China is an example for assessing a future rollout.

| Software concern | Consequence to investigate before adding a country | Evidence needed; no decision implied |
| --- | --- | --- |
| Language and locale | Separate translatable text and localized menu content; support appropriate date, number, currency, address, and phone formats | Reviewed translations and country-specific task walkthroughs |
| Restaurant time zones | Represent booking intervals as unambiguous instants with restaurant zone context; show restaurant-local visit times and handle clock changes | Cross-zone booking, midnight, and clock-change tests; exact time model proposed under D-02 |
| Data governance | Determine applicable privacy, residency, transfer, retention, and access obligations for the planned data flows | Country-specific assessment before choosing storage/processing locations; no legal conclusion or compliance claim is made here |
| Network and placement | Measure customer/staff-to-system and system-to-provider/POS latency from candidate regions, including mainland China if considered | Regional measurements and failure tests before deciding whether additional infrastructure is justified |
| Regional payments | Verify currencies, payment methods, provider availability, result verification, and reconciliation semantics | Provider contract tests; retain the PaymentProviderPort boundary |
| Restaurant integrations | Identify differences in POS availability ownership, bill data, menu formats, and acknowledgement behavior | Adapter/contract tests and a booking-authority agreement for all channels |
| Capacity and deployment | Recalculate restaurant/customer counts, peak request mix, regional dependencies, rollout and rollback needs | A revised workload envelope and deployment options; no automatic move to microservices or a region per country |
| Monitoring and recovery | Observe regional latency, errors, delivery failures, payment UNKNOWN/review queues, and cross-region dependencies | Regional dashboards/probes and agreed recovery ownership/targets |

Before expanding, revisit D-01, D-02, D-05, D-08, and P-SCALE using the evidence above. Partner availability and software capacity require separate checks.

## Superseded diagrams and maintenance

The focused views replace the earlier combined class and sequence models. The [source guide](../../assets/diagrams/README.md#files) maps maintained sources to exports and gives the validation workflow.

[Back to project documentation](../../README.md#documentation)
