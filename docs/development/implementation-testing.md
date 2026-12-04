# Implementation and Testing Plan

**Status: proposed design-stage plan.** Tabiora has no implemented application, application CI/CD pipeline, staging evidence, verified partner contracts or production environment in this repository. A documentation-only workflow compiles and exports UML. This plan describes work and release conditions; it does not claim that the listed tools, tests, targets, or deployments are already in use. It follows the [architecture baseline](../architecture/architecture-baseline.md), [functional requirements](../requirements/functional-requirements.md), [non-functional requirements](../requirements/non-functional-requirements.md), and [open decisions](../requirements/open-questions.md).


## Implementation Plan

### System Components

These are **logical components**. The [proposed deployment view](../architecture/deployment-operational-view.md) groups the API, core modules, and adapters in one modular backend deployable for a pilot; names such as `PaymentService` do not imply separate microservices. The Payment Provider, Restaurant/POS, and staff notification endpoint remain external.

| Component | Responsibility | Dependencies | Implementation note | Evidence before release |
| --- | --- | --- | --- | --- |
| Customer App | Search and filter restaurants, show floor plan/menu, book a table, prepare a pre-order, pay, call a waiter, and initiate the separate bill-payment flow | Application API; approved mobile browsers | Show conflict, unknown payment, and delivery states honestly; FR-001–FR-011 | Mobile task results and end-to-end traces |
| Staff Interface | Show restaurant-scoped reservations, pre-orders, and waiter calls | Application API; staff identity and membership | Single Manager with restaurant-scoped Permission; no cross-restaurant data | Permission and tenant-access tests |
| Application API and access control | Validate request context and enforce customer/staff scope | Core modules; identity mechanism TBD | Recheck active Manager membership and required Permission on each staff operation; NFR-006 | Unauthorized and cross-restaurant denial traces |
| Discovery and content module | Query restaurant records, menus, floor plans, filters, and availability preview | Data source/content owner D-10; BookingAuthority for authoritative result | Preview is advisory, not a booking commit; FR-001–FR-004/FR-006 | Search/filter and missing-data cases |
| Booking module and `BookingAuthority` port | Validate interval/capacity and coordinate atomic create-if-available | POS/designated authority (Q-20); local simulation only unless designated | One confirmed booking for overlapping requests across participating channels; FR-005/NFR-004 | Concurrent and authority-failure cases |
| Pre-order and payment coordinator | Maintain draft/attempt lifecycle, verify provider outcomes, reconcile `UNKNOWN`, and keep bill payment separate | Payment Provider adapter; booking eligibility; quote source D-05 | Never infer success from initiation or timeout; P-PAY proposed | Timeout, duplicate, late-result, cancellation-race cases |
| Restaurant handoff adapter | Send confirmed bookings and eligible CONFIRMED_UNPAID or PAID pre-orders; track `PENDING`/`DELIVERED`/`FAILED` separately | Restaurant/POS contract D-02/D-06 | Preserve business reference on recovery; acknowledgement defines `DELIVERED` | Outage, retry, duplicate and acknowledgement cases |
| Waiter-call module and notifier | Store call state, dispatch to staff endpoint, distinguish receipt from human acknowledgement | Visit-context and routing decisions D-07; staff endpoint | P-CALL proposed; FR-010/FR-014/NFR-002 | Delivery-failure and authorized-acknowledgement cases |
| Data store and recovery task | Persist Tabiora-owned records, correlation references, and pending recovery work | Proposed PostgreSQL, private network and backup/WAL policy; hosting, retention and restore evidence open | Store local pending requests and external references; transactional outbox; confirmed writes belong to authority | Migration, restore and reconciliation rehearsal |

Optional profile, recommendation, and occupancy capabilities retain their FR-015–FR-026 priorities; they do not block the initial Must Have workflows unless the release scope changes under D-01.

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

This is the **first real-user release after a milestone**, separate from the repeated workflow. No hosting provider or date is selected.

| Release concern | Required decision or action before launch |
| --- | --- |
| Target and topology | Name the pilot restaurants, region, target environment, network boundaries, browser-facing tier, one backend deployable, data store, and recovery-task placement. Confirm whether booking authority is local or Restaurant/POS (D-01/D-02). |
| Partner readiness | Confirm Payment Provider and Restaurant/POS contracts, signed sandbox/production credentials, callback authenticity, idempotency/acknowledgement semantics, test references, and a support contact (D-02/D-04–D-06). Disable an integration whose contract is not verified. |
| Configuration and secrets | Keep production credentials outside source/images, provide runtime access only to needed components, verify encrypted customer/staff/partner transport, and document rotation and restaurant-specific configuration (NFR-005). |
| Data and migration | Inventory Tabiora-owned records and external references; take a verified backup; rehearse schema migration and restore with representative staging data; choose compatibility window, rollback versus forward repair and retention; evaluate proposed RPO 15 minutes and RTO 2 hours. |
| Rollout and ownership | Assign product approver, technical release owner, tester, on-call/restaurant escalation route, release window and go/no-go record. Start with a limited pilot and explicitly decide expansion after observed checks. |
| Verification after switch | Exercise one search, booking, pre-order payment, restaurant handoff, waiter call, and separate bill-payment flow where enabled. Check correct records, external acknowledgement, truthful visible status, logs and alerting. Never use a real charge as an unapproved smoke test. |
| Incident response | Stop affected capability if double booking, false payment success, duplicate charge, unauthorized access, or lost confirmed handoff appears. Preserve references, reconcile external outcomes, restore/repair local state, notify owners, and record restart approval. |

The [Deployment & Operational View](../architecture/deployment-operational-view.md) holds the proposed modular-monolith topology and recovery invariants. Provider, POS, backup, staffing, and availability details need architectural and stakeholder review before a production release.

## Test Plan

### Testing Policies — proposed

| Policy | Required evidence |
| --- | --- |
| Change coverage | Every behavior change links to a requirement/use case and adds or updates a normal, boundary, or failure case. Booking, payment, handoff, waiter notification, and authorization changes include the corresponding invariant regression. |
| Merge gate | Peer review, reproducible build, static checks, relevant unit/module and integration/contract tests, and the coverage policy below pass. A test skipped because an adapter is unavailable is recorded as unverified, not passed. |
| Staging gate | Run end-to-end journeys and fault injection against the release artifact. Simulators verify Tabiora behavior only; they do not establish live provider/POS compatibility. Use partner sandbox or contract evidence for any enabled production integration. |
| Release gate | Do not promote when a critical invariant case fails, an agreed coverage gate fails, a security check fails, or a required partner contract is unverified. Product and technical owners record exceptions with scope, reason, risk, compensating check, owner and expiry; no exception may waive false payment success, double booking, duplicate charge, or cross-restaurant access. |
| Test data and evidence | Use isolated restaurants, tables, memberships, time intervals and synthetic provider references. Reset state between tests. Record artifact revision, environment, mock/partner mode, input, observed output, persisted state, external effect, and result. Redact personal/payment data (NFR-008). |

The test-case template is: **Test ID; Input/preconditions; Expected observable result; Mock/test data; Related FR/NFR; Component.** Each test is executable only after the listed open business decisions and contracts have been fixed for that release. Proposed lifecycle names below refer to P-BOOK/P-PAY/P-CALL/P-INTEGRATION.

| Check before promotion | Candidate tool and concrete use |
| --- | --- |
| Unit/module and branch checks | JUnit/Mockito plus JaCoCo if Java/Spring Boot is selected; exercise booking validation, payment-state guards, handoff deduplication and restaurant-scoped authorization. Other stacks require equivalent tools. |
| Adapter/contract integration | Spring Boot Test if Java is selected, or an equivalent integration runner; validate provider callbacks/query, POS acknowledgement, database migration and staff endpoint receipt against a sandbox or recorded contract. Mocks remain separately labelled. |
| API and browser journeys | Bruno/Postman collections for outcomes and state inspection; Playwright for customer/staff paths, mobile viewport, conflicts and error messages. |
| Performance and reliability | JMeter or an equivalent load runner with saved workload/data/network settings; fault injection for provider timeout, authority failure, POS outage and notification failure. |
| Non-execution review | Peer walkthrough of state changes, requirement/UML consistency, secrets and logs; static analyzer selected with the implementation stack. |

The original black-box capacity example is retained as an **illustrative P-BOOK equivalence partition** for a table that seats four. It is a proposed validation rule, not an approved restaurant policy.

| Equivalence class | Input / precondition | Expected observable result |
| --- | --- | --- |
| Invalid lower boundary | Guest count `0`, capacity `4` | Return `INVALID` for guest count; create no reservation or restaurant handoff. |
| Valid range | Guest count `1` through `4`, table and interval otherwise available | In automatic mode return `CONFIRMED` after authoritative commit; in manual mode show pending until approved and committed. Track handoff separately. |
| Invalid upper boundary | Guest count `5`, capacity `4` | Return `INVALID` for capacity; create no reservation or restaurant handoff. |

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

| Requirement | Measurement boundary and workload | Acceptance status |
| --- | --- | --- |
| NFR-001 booking latency | From valid request receipt to customer-visible result or explicit pending, including authority time; final approval latency separate. | Q-39 ≤5 s under normal conditions; percentile/test profile pending. |
| NFR-002 waiter-call delivery | Stored call creation to permitted Manager endpoint receipt; dispatch/receipt/human acknowledgement separately. | Q-42 ≤3 s under normal conditions; retry/offline profile pending. |
| NFR-003 availability | Monthly booking/payment probes; report calendar availability and planned-maintenance-excluded availability separately; UNKNOWN not success. | Q-43 ≥99.5% excluding announced planned maintenance; Q-44 preferred 02:00–05:00, 48 h notice. |
| NFR-004 no double booking | Concurrent same-table overlapping writes, including each participating channel and a failed authority result; inspect the authoritative record. | Zero pairs of overlapping `CONFIRMED` bookings; cross-channel scope depends on D-02. |
| NFR-005/NFR-006 security | Check encrypted customer/staff/partner paths and deny unauthenticated or cross-restaurant management requests without state change. | No sensitive plaintext transport, no unauthorized data exposure or mutation; exact protocol/identity details **TBD**. |
| NFR-007 mobile | Run selected release journeys on Android/iOS modern mobile browsers; latest two major Chrome/Safari/Firefox/Edge. | Q-45 browser scope recorded; exact device/viewport and usability checks pending. |
| NFR-008 auditability | Trace booking, payment, handoff and denial by redacted correlation reference; inspect logs for secrets/card data. | Required events present and attributable; no raw card data or credentials in logs; retention **TBD**. |
| NFR-009/NFR-010 search/menu time | Measure customer-visible search results and usable essential menu independently from media completion. | Q-40 search ≤5 s; Q-41 essential menu ≤3 s under normal network conditions; exact test profile pending. |

Keep the approved result, actual observed value, test environment, dataset, workload, artifact revision, and sign-off together. The [NFR verification rules](../requirements/non-functional-requirements.md#verification-conditions) define the detailed measurement questions. Recorded numerical targets apply; exact measurement conditions, partner contracts and actual evidence are still required before acceptance.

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
