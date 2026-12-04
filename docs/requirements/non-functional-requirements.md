# Non-Functional Requirements

Recorded MoSCoW priorities apply to the requirements below.

## Must Have

- **NFR-001** — A table reservation request shall be processed within the agreed maximum response time.

- **NFR-002** — A waiter-call notification shall be delivered to restaurant staff within the agreed maximum time.

- **NFR-003** — Booking and payment functionality shall be available 24/7 except during scheduled maintenance.

- **NFR-004** — The system shall prevent double booking of the same table for overlapping time intervals.

- **NFR-005** — Sensitive customer and payment-related information shall be transmitted using encrypted connections.

- **NFR-006** — Restaurant management functionality shall require authenticated and authorized access.

- **NFR-007** — Customer-facing functionality shall be usable on supported modern mobile devices.

- **NFR-008** — Important booking, order and payment operations shall be logged.

## Should Have

- **NFR-009** — Restaurant search results should be returned within the agreed target response time.

- **NFR-010** — Menu content should load within the agreed target response time under normal conditions.

- **NFR-011** — The architecture should support adding new restaurants without redesigning the core system.

## Could Have

- **NFR-012** — Multimedia menu content could dynamically adapt its level of detail to the user's connection quality.

## Won't Have

No confirmed non-functional requirements are excluded from the current release.

## Recorded targets and remaining parameters

| Requirement | Value to be agreed |
| --- | --- |
| NFR-001 | At most 5 seconds to result or explicit pending status under normal operating conditions (Q-39). |
| NFR-002 | At most 3 seconds to responsible staff receipt under normal operating conditions (Q-42). |
| NFR-009 | At most 5 seconds to displayed search results under normal network conditions (Q-40). |
| NFR-010 | At most 3 seconds to usable essential menu content under normal network conditions (Q-41). |

NFR-003: At least 99.5% monthly availability excluding announced planned maintenance (Q-43); 24/7 otherwise. Prefer maintenance 02:00–05:00 local time, at least 48 hours' advance notice to restaurants; minimize weekends, holidays and peak periods (Q-44). NFR-007: Android and iOS, modern mobile browsers; latest two major versions of Chrome, Safari, Firefox and Edge (Q-45a/b). Exact device versions and environment TBD. See the [open questions](open-questions.md).

## Verification conditions

Planned verification. Open parameters require agreement before acceptance.

| ID | Measurement or verification method | Open parameters |
| --- | --- | --- |
| NFR-001 | Measure valid request at Tabiora boundary through customer-visible result/pending; report final confirmation latency separately. | Percentile, normal workload/network, pending-resolution deadline TBD. |
| NFR-002 | Measure call creation to manager endpoint receipt; distinguish dispatch, receipt and human acknowledgement; measure retries separately. | Endpoint, percentile, normal conditions, offline/retry policy TBD. |
| NFR-003 | Report successful service time over monthly window excluding announced maintenance; record unexpected/provider outages. UNKNOWN is not success. | Probe cadence, provider-outage attribution, maximum maintenance allowance TBD. |
| NFR-004 | Submit simultaneous overlapping requests for one table; assert at most one CONFIRMED reservation. Repeat through every channel using the same authoritative booking source. Test rescheduling against existing bookings and verify no partial mutation on failure under P-BOOK. | Adjacent-interval/buffer policy and load profile: TBD; cross-channel guarantee depends on D-02 |
| NFR-005 | Inspect customer, staff, provider, and restaurant data paths for encrypted transport; reject insecure access carrying sensitive data. Verify logs do not expose card details or credentials in the proposed design. | Protocol configuration, certificate lifecycle, sensitive-field inventory, and security review criteria: TBD |
| NFR-006 | Exercise unauthenticated, unauthorized, and cross-restaurant requests against every management operation; deny access without changing data. Test assigned Permission sets; deny individual booking records to anonymous users, allow public availability without authentication and deny cross-restaurant access. | Identity/session mechanism, default Permission grants, audit policy: TBD |
| NFR-007 | Test core discovery, booking, checkout, call, and bill-payment tasks on the agreed mobile browser/device matrix, including readable failure messages. | Devices, browsers, viewport/connectivity profiles, usability/accessibility criteria: TBD |
| NFR-008 | Follow one correlation reference through booking, pre-order, payment results, refund transitions, permission-protected actions, and delivery failure. Confirm important transitions are attributable and duplicates can be investigated without recording secrets. | Required event fields, retention, authorized readers, and tamper protection: TBD |
| NFR-009 | Measure customer search initiation to displayed results/empty/error; record boundary latency and external lookups separately. | Percentile, normal network, dataset, filter mix and workload TBD. |
| NFR-010 | Measure customer menu request to usable names, descriptions, prices and allergens; media may load afterward. | Percentile, normal network, menu/media sizes and workload TBD. |
| NFR-011 | Walk through onboarding a second restaurant with distinct staff/menu/table data, including an attempted cross-restaurant operation. Identify configuration changes and core-code changes needed. | Supported onboarding/integration variation and acceptance boundary: TBD |
| NFR-012 | Throttle a test connection, verify chosen media detail and fallback, and compare it to FR-016 behavior. | Q-46 defines text fallback and optional progressive media; thresholds/performance criteria TBD; priorities retained |

## Proposed reliability checks

These failure-injection checks cover P-BOOK, P-PAY, P-CALL, and P-INTEGRATION.

- Inject authoritative booking-source failure: return `SOURCE_UNAVAILABLE` when no authoritative result can be obtained. Require authoritative evidence before reporting booking success.
- Inject a payment timeout and duplicate/out-of-order results: retain UNKNOWN until verified reconciliation, apply success once, and never regress SUCCEEDED.
- Inject restaurant delivery failure after booking/payment success: preserve domain status and expose a separate failed delivery for staff follow-up.
- Inject staff endpoint failure: retain the waiter call with DELIVERY_FAILED; a customer-facing acceptance message must not claim a waiter has received it.
- Verify retry/reconciliation operations are bounded by a policy once one is agreed; timeout, retry, retention, and recovery-time values remain TBD.

Record environment, dataset, workload, concurrency, network, observation window, failures, and design revision. Use results to characterize behavior against recorded targets once D-08 defines measurement conditions.

## Availability: operating hours versus measured service

NFR-003 defines a 24/7 operating window with scheduled maintenance. Report calendar availability and, separately, availability excluding approved maintenance. Record the denominator, exclusions, probe interval, and partial or provider outages. Unexpected outages remain failures. A valid booking conflict counts as a correct response. An unreachable authority is a service failure, and payment `UNKNOWN` remains a pending financial outcome. Q-43 sets 99.5% monthly availability excluding announced planned maintenance; Q-44 defines preferred window and notice. Maximum maintenance allowance and measurement details remain open.

## Mobile compatibility criteria

Agree the device, OS, browser, viewport, accessibility, and network matrix under D-08. Record exact versions and run touch-based discovery, table selection, menu, booking, checkout including cancellation and abandonment, waiter call, and bill payment. Check for clipped controls and readable error messages.

## Quality attributes in Tabiora

| Attribute | Tabiora-specific meaning | Verification evidence |
| --- | --- | --- |
| Performance | Response and notification times at the boundaries defined above, under an explicit workload | Outcome-aware latency distributions; recorded 5s/3s targets; percentile and normal test conditions TBD |
| Reliability | No conflicting confirmed booking, truthful payment outcomes, recoverable handoff, and bounded abandoned checkout lifecycle | Concurrency, timeout, late-result, cancellation-race, and failure-injection scenarios under P-BOOK/P-PAY |
| Security | Authorized restaurant-scoped operations and sensitive data protected in transit | Permission-set and cross-restaurant denial tests; encrypted-path checks |
| Observability | Trace a reservation, order, attempt, call, and restaurant handoff through relevant state changes | NFR-008 correlation records, failed-delivery/UNKNOWN/REVIEW_REQUIRED visibility; retention/alert thresholds TBD |
| Testability | Reproduce source outages, conflicts, duplicate/late events, expiry, and different staff assignments without real charges | Controlled prototype/provider/POS simulations; production integration evidence remains separate |
| Scalability | Add separate restaurants and evaluate increasing customers, sessions, request rates, and integration variation | Load/isolated-access tests based on a declared workload, not a generic medium-scale label |

## Illustrative workload and lifecycle tests

Use [P-SCALE](../overview.md#target-businesses-and-planning-scale) for synthetic accounts and tables, concurrent sessions, daily mix, and one-minute bursts. Record traffic distribution and test same-table contention independently. Search, menu, call and payment request rates and exact test conditions remain open in D-08; recorded latency and availability targets apply.

Additionally test: cancel before any payment attempt; leave a draft until its finite proposed expiry; close the app after initiation; expire/cancel the visit before a late verified success; and recover unfinished effects without rebooking or duplicate fulfilment. An expired/cancelled order receiving payment success must enter REVIEW_REQUIRED rather than disappearing or being fulfilled automatically.

Test Manager with service-call permissions only, reservation-management permissions only, both, and different grants in another restaurant. No Permission assignment crosses restaurant boundaries. Also test a manager with/without each sensitive permission, duplicate/unknown refunds against refundable balance, and concurrent manual approvals against the same authoritative table.
