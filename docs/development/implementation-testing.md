# Implementation and Testing Plan

**Status: proposed design-stage plan.** Tabiora has no implemented application, application CI/CD pipeline, staging evidence, verified partner contracts or production environment in this repository. A documentation-only workflow compiles and exports UML. This plan describes work and release conditions; it does not claim that the listed tools, tests, targets, or deployments are already in use. It follows the [architecture baseline](../architecture/architecture-baseline.md), [functional requirements](../requirements/functional-requirements.md), [non-functional requirements](../requirements/non-functional-requirements.md), and [open decisions](../requirements/open-questions.md).

## Implementation Plan

### System Components

The [architecture map and interface catalogue](../architecture/architecture-map.md) define logical ownership and dependencies; the [deployment view](../architecture/deployment-operational-view.md) packages the API, modules and adapters in one backend. The payment provider, Restaurant/POS and staff endpoint are external.

Implementation evidence is grouped by component: Customer App and Staff Interface — mobile journeys and scoped access; API/Discovery — denial and missing-data tests; Booking — contention and authority failure; Order/Payment/Refund — quote, timeout, duplicate and late-result cases; POSIntegration — acknowledgement and replay; Call/Notifier — delivery and authorized handling; PostgreSQL/recovery — migration, restore and reconciliation. The detailed cases below specify acceptance. FR-015–FR-026 do not block R1 unless selected under D-01.

### Implementation sequence and candidate tools

1. **Foundation:** agree the authority, identity, provider, POS, and data contracts; choose a stack; create versioned schema, adapter interfaces, secret handling, and an executable build. Record contract gaps under D-02/D-04–D-07.
2. **Booking increment:** implement discovery, floor-plan preview, booking validation and atomic authority result; exercise `INVALID`, `CONFLICT`, and `SOURCE_UNAVAILABLE` before exposing `CONFIRMED`.
3. **Pre-order/payment increment:** implement draft and quote rules, payment attempt registration, verified callbacks/query, `UNKNOWN` reconciliation, and independent restaurant handoff. Implement FR-011 bill payment as its own workflow after D-05 defines its source and settlement rules.
4. **Restaurant-service increment:** implement restaurant-scoped staff access, waiter-call dispatch, endpoint receipt, acknowledgement, and resolution under the Manager permission and routing policy.
5. **Hardening:** add test evidence, mobile checks, migration/restore rehearsals, security review, operational signals, and agreed release gates before production approval.

**Candidate tooling:** GitHub for source/review; GitHub Actions for CI; Docker for reproducible packaging; Spring Boot with JUnit, Mockito, and Spring Boot Test if Java is selected; Playwright for browser journeys; Bruno or Postman for API scenarios; JMeter for load measurements; a coverage reporter and static analyzer compatible with the chosen language.

## Deployment Workflow

This is the **repeatable per-change process** proposed for both ordinary changes and a controlled release. The application CI/CD pipeline remains to be implemented.

| Step | Evidence and stop condition |
| --- | --- |
| 1. Review change | PR links FR/NFR/UC and D-IDs, identifies affected states, migrations and partner contracts, and has a peer review. Unresolved behavior cannot silently become an accepted requirement. |
| 2. Build and check | Reproducible build, static checks, unit and module tests, coverage report, and relevant integration/contract tests pass. Failed critical invariants stop promotion. |
| 3. Deploy to staging | Use versioned artifact and staging-only secrets; apply/rehearse migration on representative data; keep provider/POS simulators visibly labelled. |
| 4. Verify staging | Run affected black-box cases, mobile journeys, fault injection, access checks, and restoration/reconciliation exercises. Partner sandbox evidence is required for enabled real integrations. |
| 5. Approve release | Ernest, as Product Owner, approves behavior and open-business-rule disposition; the technical release owner and team member responsible for testing sign the recorded gate results. These two release responsibilities must be assigned. |
| 6. Controlled production rollout | Follow the milestone plan below, monitor booking conflicts, `UNKNOWN` age, handoff backlog, notification failures, access denials, and latency. Pause on incorrect outcomes. |
| 7. Recover or roll back | Revert compatible application artifact or execute planned forward repair. Reconcile provider/POS effects by stable reference before resuming dispatch; a code rollback never reverses an external charge. |

### Production Deployment Plan

Before a first real-user rollout, establish the pilot scope and [deployment topology](../architecture/deployment-operational-view.md), confirm D-02/D-04–D-06 contracts and support contacts, provision signed sandbox/production credentials and verify callback authenticity, idempotency, acknowledgement and TLS. Disable unverified integrations.

Inventory local/external records; rehearse migration and restore, agree retention and compatibility window, and select rollback or forward repair (proposed RPO 15 min/RTO 2 h). Assign release approval, technical owner, tester, on-call/escalation route and go/no-go record; no provider/date is selected. Begin with a limited pilot and decide expansion after evidence.

After switching, exercise enabled discovery, booking, pre-order/payment, handoff, waiter call and bill flows; inspect state, acknowledgements, logs and alerts. Never perform an unapproved real charge as a smoke test. On integrity failure, pause affected capability, reconcile stable references and obtain restart approval. See [operational recovery](../architecture/deployment-operational-view.md#release-recovery-and-rollback).

## Test Plan

### Testing Policies — proposed

- **Change/merge:** Link changed behavior to FR/NFR/UC and a normal, boundary or failure case; peer review, reproducible build, static/unit/module/contract tests and coverage must pass. Skips are unverified, not passed.
- **Staging/release:** Run affected end-to-end and fault-injection cases on the release artifact. Mocks are not partner compatibility evidence. Block on failed critical invariant, agreed coverage/security gate or required unverified contract. Product/technical owners record exceptions with scope, rationale, risk, compensating check, owner and expiry; never waive double booking, false payment success, duplicate charge or cross-restaurant access.
- **Evidence:** Use isolated synthetic restaurants, intervals, grants and provider references, reset between tests, record revision/environment/mock or partner mode, input, observable result, persisted state and external effect; redact personal/payment data. Test IDs, inputs, expected outcome, fixture, FR/NFR and component are the case template. Open decisions must be settled for the affected release.
- **Tools (candidates):** JUnit/Mockito/JaCoCo for Java module/branch checks; Spring Boot Test for DB and adapter contracts; Bruno/Postman for API; Playwright for browser/mobile; JMeter for workload and fault injection; static analysis and peer review of model consistency/secrets/logs. Use equivalents for another stack.
- **Illustrative capacity partition (P-BOOK):** For a four-seat table, counts 0 and 5 return INVALID without reservation/handoff; 1–4 are eligible if available. Automatic mode confirms only after authority commit; manual mode stays pending until approval/commit. This is a proposed validation rule, not approved restaurant policy.

### Black-box functional and failure cases

| Test ID | Input / preconditions | Expected observable result | Mock / test data | Related FR/NFR | Component |
| --- | --- | --- | --- | --- | --- |
| TC-DISC-01 | Search with supported dish, price and distance filters; include a no-match query | Every returned restaurant satisfies the selected filters; no match is shown as an empty result, not as a request failure; no booking is created | Seed two matching and one excluded restaurant; filter semantics D-01 | FR-001–FR-003, NFR-009 | Discovery |
| TC-BOOK-01 | Two simultaneous overlapping requests for the same table and interval | At most one request returns `CONFIRMED` with a stored authoritative reference; the other returns `CONFLICT`; no duplicate authoritative booking exists | Same table/interval, two customers, synchronized starts | FR-005, NFR-004 | Booking Authority |
| TC-BOOK-02 | Guest count zero or above table capacity; invalid interval | Request returns `INVALID`, identifies the invalid field, and creates no reservation or restaurant handoff | Capacity 4; counts 0 and 5; reversed interval | FR-005, P-BOOK | Booking |
| TC-BOOK-03 | Booking authority rejects the request as unavailable before a write | Customer sees `SOURCE_UNAVAILABLE`, not `CONFIRMED`; no reservation or restaurant handoff is created | Explicit authority-unavailable response | FR-005, NFR-004 | Booking Authority |
| TC-BOOK-04 | Change an existing reservation to an occupied interval, if FR-020 is enabled | Change is rejected with `CONFLICT`; original reservation remains confirmed and unchanged; no second booking or partial update appears | Existing booking plus overlapping target | FR-020, NFR-004 | Booking |
| TC-BOOK-05 | Authority commits a booking but its reply is lost | Customer sees `SOURCE_UNAVAILABLE` until the original reference is reconciled; the authority has exactly one `CONFIRMED` reservation; no blind retry creates a second booking | Commit succeeded, reply dropped, same reference queried | FR-005, NFR-004 | Booking Authority |
| TC-PAY-01 | Provider times out after pre-order payment initiation | Existing attempt becomes `UNKNOWN`; UI shows pending/unknown, not paid or failed; no new attempt is initiated; reconciliation uses the same reference | Timeout then query/callback simulator | FR-008, NFR-008 | Payment coordinator |
| TC-PAY-02 | Duplicate and out-of-order provider callbacks for one attempt | One verified success establishes `SUCCEEDED`; the order becomes `PAID` only if eligible; no duplicate charge/order/handoff; a later failure cannot regress success | Repeated success and stale failure for same reference | FR-008–FR-009, NFR-008 | Payment coordinator |
| TC-PAY-03 | Customer explicitly cancels an unpaid pre-order before payment initiation | Pre-order becomes `CANCELLED`; no Payment attempt or restaurant order handoff is created; the table reservation remains independent | Eligible `DRAFT`, cancellation committed first | FR-007–FR-008, P-PAY | Pre-order/payment |
| TC-PAY-04 | Verified payment success arrives after visit/order becomes ineligible | Payment remains `SUCCEEDED` as financial truth; pre-order becomes `REVIEW_REQUIRED`; no automatic rebooking or fulfilment; eligible verified refund automatically where possible or authorized review; manager notified | Late verified callback | FR-008–FR-009, NFR-008 | Payment coordinator |
| TC-PAY-05 | Provider returns a verified rejection for an eligible pre-order | Attempt becomes `FAILED`; no paid confirmation or restaurant order handoff occurs; the eligible order remains `AWAITING_PAYMENT` pending the approved retry/cancellation rule | Verified rejection for one attempt | FR-008, NFR-008 | Payment coordinator |
| TC-PAY-06 | Payment initiation commits before a simultaneous cancellation request | Cancellation is rejected while the attempt is unresolved; the order remains `AWAITING_PAYMENT`, the original attempt remains `INITIATED`, and no second attempt or fulfilment handoff is created | Controlled race, initiation committed first, no provider result yet | FR-007–FR-008, P-PAY | Pre-order/payment |
| TC-POS-01 | POS explicitly rejects a handoff after a confirmed booking or eligible accepted unpaid or paid order | Booking/payment status is unchanged; delivery becomes `FAILED`; retry uses the original business reference and does not mark `DELIVERED` without acknowledgement | Explicit POS failure, then retry | FR-009, NFR-008 | Handoff adapter |
| TC-POS-02 | POS accepts a send but acknowledgement is delayed | Booking/payment status is unchanged; delivery remains `PENDING`; later agreed acknowledgement changes only delivery to `DELIVERED` for the same reference | Send accepted, acknowledgement delayed then received | FR-009, NFR-008 | Handoff adapter |
| TC-CALL-01 | Valid visit context; dispatch succeeds, then staff endpoint receipt and Manager acknowledgement occurs | Call reference is stored; dispatch alone does not show `NOTIFIED`; endpoint receipt records `NOTIFIED`; Manager with HANDLE_WAITER_CALL records `ACKNOWLEDGED`, then `RESOLVED` separately | Staff endpoint receipt simulator | FR-010, FR-014, NFR-002 | Waiter call |
| TC-CALL-02 | Staff endpoint explicitly reports delivery failure | Call remains stored with `DELIVERY_FAILED`; customer is not told a Manager received it; repeat manager notification keeps original reference | Explicit endpoint failure | FR-010, FR-014, NFR-002 | Waiter call |
| TC-CALL-03 | Manager without required restaurant Permission tries to acknowledge a call | Request is denied; call remains in its prior state; no staff assignment is recorded; denial is logged with a redacted reference | Manager with missing permission or another restaurant membership | FR-014, NFR-006 | Waiter call/access control |
| TC-AUTH-01 | Unauthenticated staff request and a staff member acting on another restaurant | Both requests are denied; other restaurant's records are not returned or changed; denial is logged without secrets | Two restaurant memberships; Manager memberships and explicit Permission sets | FR-012–FR-014, NFR-006/NFR-008 | Access control |
| TC-BILL-01 | Customer reviews a restaurant bill and initiates phone payment under the agreed bill-source contract | Validate active visit and current POS bill version/amount; stale bill is rejected. Exactly one verified bill-payment effect; UNKNOWN blocks new attempts, POS acknowledgement is tracked separately; prepayment does not mark the bill paid | Separate bill and pre-order references; D-05 contract | FR-011, NFR-008 | Bill payment |

### Glass-box coverage and critical paths

**Proposed, awaiting team approval.** A selected language-compatible coverage reporter measures executable statements/lines and branches in the booking, pre-order/payment, handoff, waiter-call, and authorization modules. Exclude generated code and test fixtures with a published exclusion list. For a future Java implementation, JaCoCo is a candidate reporter. The proposed merge and production gate is **at least 80% statement/line coverage and 70% branch coverage in each affected critical module**, plus 100% passing tests for the critical cases above. These percentages are planning targets, not instructor requirements or measured project results. Revisit them after the first executable baseline; record approval and exact reporter semantics. No arbitrary 100% all-path promise is made.

Path coverage means the following **finite critical alternatives**, checked by named tests and code-path evidence: booking valid/conflict/invalid/authority unavailable; payment verified success/rejection/timeout/duplicate/late success/cancel-initiation race; handoff acknowledgement/outage/retry; call receipt/failure/acknowledgement; authorized/unauthorized/cross-restaurant access. The test owner maps each path to an automated case or a recorded manual execution. An unmeasurable gate at the design stage is marked **not yet measurable** with owner and due milestone; it does not count as passed. Production promotion waits for approved thresholds and evidence.

### Non-functional verification and acceptance

Use the [NFR measurement catalogue](../requirements/Quality%20Attributes.md#2-per-nfr-measurement-definitions) and [verification conditions](../requirements/non-functional-requirements.md#verification-conditions) for each target, boundary, workload and outcome definition. TC-NFR-01–05 below cover latency, availability, transport/logging, mobile journeys and tenant onboarding; TC-BOOK-01–07 and TC-AUTH-01–02 cover booking integrity and access. Compare results with approved targets; keep the observed value, environment, dataset, workload, revision and sign-off. Partner contracts and exact measurement conditions remain prerequisites.

### Additional acceptance scenarios from Google Docs §6.9 and consolidated decisions

All original IDs retained. The scenarios below preserve the existing Google Docs IDs; TC-BOOK-07, TC-ORDER-02, TC-REFUND-01–02 and TC-AUTH-02 are additional proposed regression cases for the revised design. No executions claimed.

| Test ID | Input / precondition | Expected observable result | Traceability |
| --- | --- | --- | --- |
| TC-DISC-02 | Correct restaurant; stale/unavailable menu or floor plan | Correct content; explicit unavailable/stale state; no confirmed availability inferred | FR-003/004/006 |
| TC-ORDER-01 | Owned confirmed visit; invalid/expired items/quote | Correct quantities/quote; invalid initiation blocked | FR-007/008 |
| TC-ORDER-02 | Eligible accepted release-1 order; online payment not required | CONFIRMED_UNPAID; no Payment attempt; separate delivery status | FR-007/009, Q-12, ADR-002 |
| TC-STAFF-01 | Manager with/without required grant; stale or foreign record | Only permitted scoped operation succeeds; no unauthorized mutation | FR-012/013, NFR-006 |
| TC-BOOK-06 | Change before two-hour threshold; late change with approve/reject/conflict | Early eligible atomic change; late pending approval; original intact until commit | FR-020, Q-24/25, NFR-004 |
| TC-BOOK-07 | Automatic and manual approvals contend across channels | Pending is not confirmed or held; at most one authoritative commit; rejection/no grant does not commit | FR-005, NFR-001/004, ADR-001 |
| TC-PAY-07 | Checkout starts; 30-minute expiry; unknown attempt; late success | Release session at expiry, permit eligible same-draft restart only without unresolved/successful attempt, refreshed quote/deadline and preserved attempt history; reconcile original; eligible refund/review | Q-29/31/48, FR-008 |
| TC-REFUND-01 | Eligible verified payment, repeated refund request/result, unknown refund | Separate stable refund reference; no duplicated refund; preserve Payment.SUCCEEDED; query unknown | FR-008/013, Q-31/32, ADR-002 |
| TC-REFUND-02 | Concurrent refund requests exceed remaining refundable amount; unauthorized Manager | Successful plus unresolved refunds never exceed paid amount; unauthorized request denied | NFR-006/008, ADR-002 |
| TC-CALL-04 | Invalid/foreign/expired QR; manual fallback; unanswered valid call | Active-visit verification required; authorized fallback permitted; repeat Manager notification and pending update; exact retry time proposed | Q-34–36, FR-010/014 |
| TC-AUTH-02 | Anonymous availability and individual reservation endpoints; service-only, booking-only and combined grants | Public availability allowed; individual records denied; grant-specific actions only; foreign restaurant denied | Q-33c, NFR-006 |
| TC-NFR-01 | Recorded pilot workload plus separate synthetic contention/burst; explicit normal profile | Report actual outcomes and p95/p99 against recorded targets; no assumed pass | NFR-001/002/009/010 |
| TC-NFR-02 | Monthly probes and provider-outage injection | Report availability including/excluding announced maintenance; ≥99.5% target, not assumed result | NFR-003 |
| TC-NFR-03 | Inspect transport and redacted critical logs | No sensitive plaintext, raw card data or credentials; critical reference traceable | NFR-005/008 |
| TC-NFR-04 | Selected release journeys on supported device/browser matrix | Usable controls, readable error messages; record exact versions | NFR-007 |
| TC-NFR-05 | Onboard second restaurant; later throttle menu network | No core-code change within agreed boundary, no foreign access; essential text fallback if selected | NFR-011/012, AC-004 |
| TC-REC-01 | Restore backup/WAL in isolated staging | Measure proposed RPO 15 min/RTO 2 h; verify references, constraints and pending recovery | Deployment view |
| TC-LATER-01 | Seed four equal-capacity tables, two occupied; repeat with a missing occupancy feed. | Display a current occupancy estimate with its time. Mark missing data instead of reporting an empty restaurant. | FR-015 · planned if selected |
| TC-LATER-02 | Open a menu with text and images on a throttled then interrupted connection. | On degraded service keep essential text and prices usable. Load compressed images progressively and allow optional media to wait. | FR-016 · planned if selected |
| TC-LATER-03 | Create opt-in activity for A and B; withdraw A’s consent and rerun retention processing. | Associate permitted activity with the correct customer. Exclude opted-out or expired events; retention duration requires agreement. | FR-017 · planned if selected |
| TC-LATER-04 | Create profiles for a customer with retained history and one with empty history. | Build a preference profile from retained activity. Show an empty profile for no history and handle withdrawal or deletion subject to legal duties. | FR-018 · planned if selected |
| TC-LATER-05 | Request recommendations with a known eligible profile and with no profile. | Suggest dishes or restaurants from the customer’s profile. Empty history must not produce invented preferences. | FR-019 · planned if selected |
| TC-LATER-06 | Request a free interval exactly two hours before arrival, then a conflicting or late change. | Change date, time, party size or requests if capacity permits. Inside two hours obtain restaurant approval. Rejection preserves the original booking. | FR-020 · planned if selected |
| TC-LATER-07 | Change available dishes before preparation, then submit unavailable, late and already-preparing cases. | Change available dishes, quantities or dietary requests before preparation. Inside two hours require staff approval. Paid adjustment rules remain open. | FR-021 · planned if selected |
| TC-LATER-08 | Seed comparable weekday buckets, repeat with no observations. | Show a weekday average based on comparable observations. Indicate insufficient data when no comparable sample exists. | FR-022 · planned if selected |
| TC-LATER-09 | Request advice on a supported dish, then on an unsupported choice. | Give dish advice when supported by the selected menu. Suppress unsupported advice. | FR-023 · planned if selected |
| TC-LATER-10 | Add dishes to an active visit, confirm at restaurant; repeat after visit closes. | Send extra dishes for staff confirmation and preparation during an active visit. Show progress and add charges to the existing bill. | FR-024 · planned if selected |
| TC-LATER-11 | Save favorite on device A, remove from device B, attempt a foreign-account read. | Save, remove and synchronize restaurant or dish favorites across the account. Deny access to another customer’s list. | FR-025 · planned if selected |
| TC-LATER-12 | Submit a 1-star and a 5-star rating after a completed visit; repeat before completion. | After a completed visit accept 1–5 stars and an optional review. Support restaurant replies and moderation. Reject a premature review. | FR-026 · planned if selected |
| TC-SCOPE-01 | Inspect first release | No blacklist functionality; release-2 capabilities not required for release-1 acceptance | FR-027, Q-12/13 |
| TC-CONTRACT-01 | Partner sandbox with stable references, TLS, verified authority/acknowledgement | Verified all-channel booking, provider result and acknowledgement contracts; mocks not production evidence | AC-001/002/005/006 |

Google Docs §6.9 proposes TLS 1.2+, 360–430 px portrait viewport tests, 80% line and 70% branch coverage per affected critical module; these are technical test proposals, not new stakeholder targets. Proposed stricter performance values and 99.9% availability in the old Google Docs table are superseded by recorded Q-39–Q-43 as acceptance criteria. [Original verification plan](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.yoy2pj10gl3b).

## Additional planned acceptance cases

| Case | Fixture and action | Observable result |
| --- | --- | --- |
| TC-CANCEL-01 / FR-005/Q-28 | Before arrival, cancel an owned confirmed reservation under an eligible policy. Repeat after a lost reply and attempt cancellation of another customer's visit. | Show applicable refund conditions before submission. Resolve original authority reference, release capacity once, deny the foreign request and never infer a refund. |
| TC-NOTIFY-01 / FR-005/009/013 | Confirm and cancel a booking in separate fixtures. Mark an accepted order ready. Replay each event. | Correct customer receives the applicable basic status update. Replay causes no new business transition. Check unavailable delivery separately from booking or readiness. |
| TC-REPORT-01 / FR-013/Q-17/18 | Seed two restaurants with order totals, known payment references and recorded refunds. Request a transaction download with and without scoped management access. | Authorized export matches available records for one restaurant; foreign rows and provider secrets are absent. An empty period creates no financial transaction. |
| TC-TEXT-01 / FR-006/Q-46 | Block media transfers on a slow client and open the R1 menu. | Dish name, description, price, ingredients, allergens and dietary labels remain accessible. No optional media component is required. |
| TC-LATE-01 / FR-008 | Expire checkout with an UNKNOWN attempt. In separate fixtures deliver verified rejection and verified success twice. | Rejection records FAILED and leaves the ineligible order in review. Success records SUCCEEDED once, triggers eligible refund or review and never dispatches an ineligible order. |

## Team review and handoff

Masha prepares the Development Process and Implementation & Testing sections, including the testing policy, test cases, and release-gate criteria, and passes the reviewed text to Ernest for final PDF assembly. Ernest reviews deployable topology, booking authority, partner adapters, migration/recovery, and production ownership; Zakhar checks NFR targets, workloads, traceability, and risk priority; Nikita checks state transitions and guards against the maintained UML. The team and business representatives still need to settle D-01–D-08 and D-11 where they affect release. [Lab 5 process](methodology.md) and [Lab 12 maintenance source](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.y2765f5mg2kr) are related plans. This document is ready for technical review, not a claim of team approval.
