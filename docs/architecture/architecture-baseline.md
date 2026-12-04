# Architecture Baseline v1.1

**Design-stage team reference; consolidated 2026-12-04.** No implementation, production readiness, or external stakeholder approval is inferred from this revision.

## System boundary and sources

Tabiora coordinates discovery, booking, pre-orders, payments, and waiter calls through the Customer App and Staff Interface. The Payment Provider supplies verifiable financial outcomes, the Restaurant/POS exchanges agreed information, and the staff endpoint provides notification receipt evidence. The restaurant handles seating, preparation, and service. [Architecture Map](architecture-map.md)

FR-001–FR-014 retain product Must Have priority. Q-12/Q-13 place discovery, reservation and pre-order (without mandatory online prepayment) in release 1, and online prepayments, bill payment and waiter assistance in release 2. A confirmed release-1 pre-order must be deliverable without a successful online Payment; the proposed CONFIRMED_UNPAID state represents eligible accepted orders without payment; exact acceptance and cancellation semantics remain open. In release 2, when online payment is required, only eligible verified paid orders are handed off as paid. Prototype scope leaves priorities intact. [FRs and acceptance checks](../requirements/functional-requirements.md) · [NFRs](../requirements/non-functional-requirements.md) · [ACs](../requirements/architectural-constraints.md) · [Use cases](../requirements/use-cases.md) · [P-/D-IDs](../requirements/open-questions.md)

The pilot proposes one Spring Boot modular backend deployable, PostgreSQL, a separate HTTPS web tier and background outbox/reconciliation processing, carried forward from Google Docs §6.5/6.7. [Deployment rationale](deployment-operational-view.md#why-a-modular-monolith-for-the-pilot)

## Invariants and lifecycle vocabulary

| Invariant | Traceability |
| --- | --- |
| At most one reservation can be confirmed for overlapping intervals on the same restaurant table. Under P-BOOK, a POS/designated central reservation system owns the atomic commit for each restaurant (Q-20). Automatic POS or manual manager approval uses the same authority; pending requests are not confirmed capacity. Late changes require approval and preserve the original until an atomic change succeeds. | FR-004, FR-005, NFR-004, AC-004–AC-005, UC-02 |
| `CONFLICT` means an overlap prevented the commit. `INVALID` means the input failed validation. `SOURCE_UNAVAILABLE` means Tabiora cannot obtain an authoritative result. `PENDING_CONFIRMATION` denotes a manual request awaiting approval; `REJECTED` denotes manager denial. An uncertain authority result leaves confirmation unestablished and is reconciled by stable request ID. | FR-005, NFR-004, UC-02, [ADR-001](adr/adr-001-authoritative-booking.md) |
| Only a verified provider result establishes payment success. Timeout yields `UNKNOWN`; reconcile existing attempt before another charge. A separate Refund records verified refund outcomes; authorized or policy-driven refunds reserve refundable balance atomically and never regress Payment.SUCCEEDED. | FR-008, NFR-005, NFR-008, AC-002, UC-03 |
| `DELIVERED` requires agreed restaurant acknowledgement. Handoff remains separate from the reservation and payment outcomes. | FR-009, AC-005–AC-006, P-INTEGRATION |
| Each staff action checks active restaurant membership and explicit Permission. Manager is the only employee type; no StaffRole enum or separate Waiter actor. Anonymous access exposes table availability only. Verified active-visit QR or manual fallback gates waiter calls and bill payments; manager receives initial/repeat notification. Endpoint receipt and human acknowledgement remain distinct. | FR-010, FR-012–FR-014, NFR-002, NFR-006, AC-004, UC-04–UC-05 |

Canonical [states and transitions](../requirements/functional-requirements.md#proposed-lifecycle-model) and [staff permissions](../requirements/functional-requirements.md#proposed-staff-permissions) are in the functional requirements.

## Open dependencies

| ID | Open decision |
| --- | --- |
| D-02 | POS/designated authority selected by Q-20; exact all-channel atomic contract, stable references, timezone/buffer and pending-request expiry remain partner/design gates |
| D-03 | Two-hour late-approval rule recorded; exact cancellation/refund policy, request expiry and default visit duration remain open or proposed |
| D-04 | 30-minute checkout and payment operations contact recorded; provider contracts and exact refund execution details remain open; same-draft restart is proposed |
| D-05 | POS bill ownership recorded; version/quote/credit/settlement contract remains proposed |
| D-06 | Restaurant acknowledgement, retry limits, and escalation |
| D-07 | QR/manual verification and manager-first routing recorded; token/security, re-notification and escalation intervals proposed |
| D-08 | Q-06–09/Q-39–45 workload and targets recorded; exact test/measurement conditions and infrastructure evidence open |
| D-11 | Unified Manager and Permission model selected; grants, identity and assignment audit remain open |

## Consolidation sources and precedence

- [Stakeholder answers](../requirements/Requirements%20Elicitation.md), updated by Zakhar in [d53d583](https://github.com/AlexToday111/Tabiora/commit/d53d58311acafa30e67df83358d109618bbaf333) and [d5550f5](https://github.com/AlexToday111/Tabiora/commit/d5550f598fe2c524ad4343a21994334eb9415759), supply the recorded business and quality targets. His [9897eaa](https://github.com/AlexToday111/Tabiora/commit/9897eaac268476e206a40d88ce0d3b3601b4779d) supplies the context, ASR, quality measurement and risk baseline; those documents retain their identifiers and have been consolidated in the verification stage.
- [Google Docs §2.2](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.x79p8b4d40si), [§6.1](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.gtgswb606mbw), [§6.5](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.6xrjhrx5t7j6), [§6.6](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.jt5cyj412hr0), [§6.7](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.lrlflfdoufxi) and [§6.8](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.usnfck7yzl8a) supply the technical proposals: modular monolith, deployment, transaction boundaries, interface references, recovery, release gates and monitoring. Keep compatible proposals explicitly labelled; supersede contradictory earlier proposals with the later recorded Q-answers and six project choices.
- The Google Docs local-Tabiora authority, 60-minute modification deadline, 15-minute checkout, waiter-first routing, manual-only refunds, role-only authorization, 20-restaurant sizing and all-Must-Have first-release scope do not describe the consolidated target. A local authority may be used for labelled simulations only, unless the restaurant designates it and all channels use its verified contract. The 12-week academic delivery schedule is distinct from the six-month commercial MVP horizon. Technical proposals do not constitute stakeholder approval or completed evidence.
- UML sources and their exports, the use-case catalogue and verification registers use the revised design. The [ASR crosswalk](../requirements/ASR-Traceability%20Matrix.md#2-use-case-catalogue-canonical-crosswalk) preserves Zakhar's original compact IDs without silently renumbering the canonical catalogue. Google Docs is the assembled report; GitHub holds the maintained sources. Neither is evidence of implemented application behavior.

Update the baseline when a contract or invariant changes. Record approvals and affected requirements in the [decision register](../requirements/open-questions.md#decision-completion-rule).
