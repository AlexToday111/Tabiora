# ASR and Traceability Matrix

## 1. ASR selection criteria

A requirement is treated as architecturally significant when at least one of the following holds:

1. It is an **approved invariant** that constrains system structure (e.g. NFR-004 no double booking, NFR-006 no cross-restaurant access).
2. It introduces an **external dependency** whose failure changes the customer or restaurant outcome (booking authority, payment provider, POS, staff endpoint).
3. Its failure mode has **High impact** in the Risk Register (double charge, double booking, cross-restaurant exposure, extended booking/payment outage).
4. It drives a **cross-cutting quality attribute** that cannot be retrofitted cheaply (performance, availability, observability, multi-restaurant isolation).

The selected ASR set below covers the six areas requested: concurrent booking, payment consistency, restaurant isolation, external integration/recovery, performance, and availability. Waiter-call delivery is included as a sub-case of external integration/recovery because its failure mode is High impact and it uses the same delivery-status pattern.

## 2. Use case catalogue (canonical crosswalk)

The original compact catalogue from Zakhar's commit 9897eaa is mapped to [the maintained use cases](use-cases.md). The ASR identifiers remain unchanged. No new use case is implied.

| Original compact ID | Canonical reference | Scenario |
| --- | --- | --- |
| UC-01 | UC-01 | Search/filter |
| UC-02 | UC-01 | Restaurant information/menu/floor plan |
| UC-03 | UC-02 | Book a table |
| UC-04 | UC-03 | Pre-order and optional online payment |
| UC-05 | UC-02, UC-03 | Restaurant handoff |
| UC-06 | UC-06 | Bill payment |
| UC-07 | UC-05 | Manager operations |
| UC-08, UC-09 | UC-04 | Request and handle waiter call |
| UC-10 | NFR-011, AC-004; TC-NFR-05 | Onboarding verification, not a separate user use case |

## 3. Selected ASRs

| ASR ID | ASR statement | Why architecturally significant | Requirement status |
| --- | --- | --- | --- |
| ASR-01 | Concurrent overlapping requests for one table must produce at most one confirmed reservation across all booking channels. | Drives a single coordinated booking authority; failure is a High-impact customer-facing invariant breach. | NFR-004 invariant; Q-20 selects POS/designated authority; both confirmation modes use the same atomic contract. Partner evidence pending. |
| ASR-02 | Payment outcomes must be truthful: timeout/late/duplicate results must not be reported as success or as rejection without verification; success must be applied once. | Drives PaymentProviderPort, reconciliation, and the UNKNOWN/REVIEW_REQUIRED states; failure mode is double charge or invisible charge. | Q-29/Q-31/Q-32/Q-48 recorded; separate Refund; verified provider contracts and adjustment policy pending. |
| ASR-03 | Staff operations must be authenticated, authorized, and scoped to the staff member’s authorized restaurant; no permission crosses restaurant boundaries. | Drives the P-STAFF Manager membership/Permission model and every management operation; failure is a High-impact cross-restaurant exposure. | NFR-006/AC-004 invariants; single Manager with explicit restaurant-scoped Permission. Identity/default grants pending. |
| ASR-04 | Confirmed reservation/pre-order information must reach the intended restaurant, with delivery failure tracked separately from booking/payment success and recoverable using the same business reference. | Drives POSIntegration port and DeliveryStatus; failure is High impact when the restaurant is not informed. | Q-23 recovery recorded; outbox/retry proposal; exact acknowledgement contract pending. |
| ASR-05 | Customer-facing booking, search, menu, and waiter-call flows must be measurable at the Tabiora boundary with outcome-aware latency; recorded numerical targets must be verified under explicit conditions. | Drives measurement boundaries and prevents misleading performance claims; ties to NFR-001/002/009/010. | Q-39–Q-42 targets recorded: booking 5 s result/pending, call 3 s receipt, search 5 s, essential menu 3 s. Measurement conditions pending. |
| ASR-06 | Booking and payment operate 24/7 except scheduled maintenance; availability is measured separately from maintenance and provider outages; UNKNOWN payment is not success. | Drives probes and reporting; 24/7 ≠ 100 % uptime; failure mode is unsubstantiated availability claims or silent payment outage. | Q-43/Q-44 record 99.5% monthly availability excluding announced maintenance; partner and measurement evidence pending. |
| ASR-07 | Waiter-call delivery distinguishes dispatch, endpoint receipt, and human acknowledgement; a customer-facing acceptance message must not claim a manager has received a call from dispatch alone. | Drives StaffNotifier port and P-CALL three-state model; failure is High impact for in-restaurant service trust. | Q-34–Q-36/Q-42 recorded: permitted Manager initial/repeat notification, active visit verification, 3 s receipt target; retry interval pending. |
| ASR-08 | Adding a second restaurant must not require core-code changes and must not allow cross-restaurant access. | Drives AC-004/NFR-011 and the P-STAFF scoping; failure is Medium–High impact for multi-restaurant architecture. | AC-004 invariant; NFR-011 capability; onboarding boundary and partner evidence pending. |

## 4. Traceability matrix

Columns follow the requested chain: Business goal → Requirement(s) → Use Case → Architecture component / ADR → Test case → Risk. “Business goal” is a short label from §A.2 of the Project Context. Requirement status is noted in parentheses where relevant.

| ASR | Business goal | FR/NFR/AC | Use Case | Architecture component / ADR / proposal | Test case | Risk |
| --- | --- | --- | --- | --- | --- | --- |
| ASR-01 | Reduce booking uncertainty; booking integrity | NFR-004 (Approved invariant); FR-005 (Partial); AC-005 (Partial) | UC-02, UC-07 | BookingAuthority; ADR-001; P-BOOK; D-02/D-03 | TC-BOOK-01–06, TC-BOOK-07, TC-CONTRACT-01 | RISK-001 (double booking / data-owner disagreement) |
| ASR-02 | Reduce payment friction before and during visit | FR-008, FR-011 (Partial); NFR-008 (Approved invariant for logging); AC-002 (recommended) | UC-03, UC-05, UC-06, UC-07 | PaymentProviderPort; RefundService; separate RestaurantBill target; ADR-002; P-PAY | TC-PAY-01–07, TC-REFUND-01–02, TC-BILL-01 | RISK-002 (UNKNOWN/late/duplicate payment) |
| ASR-03 | Protect restaurant data and staff operations | NFR-006, AC-004 (Approved invariants); FR-012–FR-014 (Partial) | UC-04, UC-05 | Manager membership and Permission; P-STAFF; D-11 | TC-AUTH-01–02, TC-STAFF-01, TC-CALL-03 | RISK-004 (cross-restaurant access) |
| ASR-04 | Restaurant must receive confirmed information | FR-009 (Partial); AC-001, AC-005, AC-006 (Approved/recommended) | UC-02, UC-03 | POSIntegration; DeliveryStatus; outbox; ADR-002 | TC-POS-01–02, TC-ORDER-02, TC-CONTRACT-01 | RISK-003 (POS unavailable / undelivered handoff) |
| ASR-05 | Fast, predictable customer experience | NFR-001, NFR-002, NFR-009, NFR-010 (targets recorded); AC-003/NFR-007 (Partial) | UC-01, UC-02, UC-04 | Outcome-aware latency; Quality Attributes; D-08 | TC-NFR-01 | RISK-005 (unverified performance/measurement conditions) |
| ASR-06 | Booking and payment availability | NFR-003 (Partial); AC-002 (recommended) | UC-02, UC-03, UC-06 | Probes and recovery; deployment view; D-08 | TC-NFR-02, TC-REC-01 | RISK-005 (unverified availability), RISK-011 (recovery/data loss) |
| ASR-07 | Waiter call reaches staff | NFR-002 (target recorded); FR-010, FR-014 (Partial); D-07 (routing recorded) | UC-04 | StaffNotifier; P-CALL; Manager Permission; D-07 | TC-CALL-01–04, TC-NFR-01 | RISK-009 (waiter-call delivery/acknowledgement) |
| ASR-08 | Multi-restaurant architecture | AC-004 (Approved invariant); NFR-011 (Partial); NFR-006 (Approved invariant) | UC-05; onboarding verification (NFR-011) | Restaurant-scoped Manager membership; modular backend; D-01/D-02 | TC-NFR-05, TC-AUTH-01–02 | RISK-004 (cross-restaurant access), RISK-007 (scope/timeline dependency) |

## 5. Notes on status, ownership, and monitoring

- **Recorded vs proposed vs verified.** Q-answers record stakeholder targets; design choices select mechanisms; implementation and partner test evidence remain pending. No test is marked passed.
- **Test cases are references, not new requirements.** IDs point to the [Implementation and Testing Plan](../development/implementation-testing.md), consolidated from Google Docs §6.9. New regression IDs cover the selected project decisions.
- **Proposed evaluation targets** (if used in any appendix) must be labelled “Proposed evaluation target — not approved” and must not appear in stakeholder commitments or as accepted NFRs.
- **Risks** retain RISK-001–RISK-010 and the proposed RISK-011 from the Google Docs maintenance plan; residual risk is not reduced merely because a policy is recorded. Mitigation must be implemented and observed.
- **Full requirement registry** remains authoritative: FR-001–FR-027 in `functional-requirements.md`; NFR-001–NFR-012 and verification methods in `non-functional-requirements.md`; AC-001–AC-006 in `architectural-constraints.md`; D-01–D-13 and Q-01–Q-48 in `open-questions.md`. This matrix adds traceability and ASR rationale; it does not change any priority or scope.

## 6. Coverage check

| Required ASR area | Covered by |
| --- | --- |
| Concurrent booking / double booking | ASR-01 (NFR-004, FR-005, AC-005, D-02, ADR-001, RISK-001) |
| Payment consistency | ASR-02 (FR-008, FR-011, NFR-008, AC-002, D-04, ADR-002, RISK-002) |
| Restaurant isolation | ASR-03 (NFR-006, AC-004, P-STAFF, D-11, RISK-004) |
| External integration / recovery | ASR-04 (FR-009, AC-001/AC-005/AC-006, D-06, P-INTEGRATION, RISK-003); ASR-07 (waiter-call delivery, D-07, P-CALL, RISK-009) |
| Performance | ASR-05 (NFR-001/002/009/010, D-08, RISK-005) |
| Availability | ASR-06 (NFR-003, D-08, RISK-005) |
| Multi-restaurant architecture (supporting isolation and expansion) | ASR-08 (AC-004, NFR-011, D-01/D-02, RISK-004/RISK-007) |
