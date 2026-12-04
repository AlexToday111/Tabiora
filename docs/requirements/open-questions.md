# Open Stakeholder Questions and Decisions

**Design-stage register.** It tracks stakeholder questions, recorded requirements, and proposals. Instructor feedback informs revisions. Stakeholder answers and approvals require a decision record.

## Stakeholder questions

The [elicitation register](Requirements%20Elicitation.md) preserves the complete answers, including split IDs. The decision table below interprets them and tracks outstanding implementation or partner choices.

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
