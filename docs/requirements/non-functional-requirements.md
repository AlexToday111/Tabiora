# Non-Functional Requirements

Recorded MoSCoW priorities apply to the requirements below.

## Must Have

[NFR-001–008 · canonical definition, priority and acceptance](Requirements.md#must-have-1).

## Should Have

[NFR-009–011 · canonical definition, priority and acceptance](Requirements.md#should-have-1).

## Could Have

[NFR-012 · canonical definition, priority and acceptance](Requirements.md#could-have-1).

## Won't Have

[No excluded NFR · canonical definition, priority and acceptance](Requirements.md#wont-have-1).

## Recorded targets and remaining parameters

| ID | Recorded target |
| --- | --- |
| NFR-001 | Booking result/pending ≤5 s (Q-39) |
| NFR-002 | Manager endpoint receipt ≤3 s (Q-42) |
| NFR-003 | ≥99.5% monthly availability excluding announced maintenance (Q-43) |
| NFR-009 | Displayed search ≤5 s (Q-40) |
| NFR-010 | Usable essential menu ≤3 s (Q-41) |

Q-44 prefers maintenance 02:00–05:00 local time with ≥48 h notice; avoid weekends, holidays and peaks. Q-45 specifies Android/iOS and the latest two major Chrome/Safari/Firefox/Edge versions. Exact operating conditions, percentile and device matrix remain open.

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

Exercise authority failure, payment timeout/duplicate results, failed restaurant handoff and failed staff endpoint receipt. Preserve business outcomes, reconcile stable references and expose unresolved states without claiming success. See [planned fault-injection and recovery cases](../development/implementation-testing.md). Record environment, data, workload, concurrency, network, observation window and revision.

## Availability: operating hours versus measured service

Report calendar availability and maintenance-adjusted availability with denominator, exclusions and probe interval. Unexpected/provider outages count against the affected journey. Valid booking conflicts are correct outcomes; an unreachable authority or UNKNOWN payment is not successful service. See [measurement definitions](Quality%20Attributes.md#23-nfr-003--booking-and-payment-availability).

## Mobile compatibility criteria

Agree exact device, OS, browser, viewport, accessibility and network profiles (D-08). Run touch-based discovery, table selection, booking, checkout/exit, waiter call and bill payment; check for clipped controls and readable errors.

## Quality attributes in Tabiora

The [quality attribute catalogue](Quality%20Attributes.md) defines outcome-aware performance, reliability, security, observability, testability and scalability measures. The verification plan maps these to test cases; no results are claimed.

## Illustrative workload and lifecycle tests

Use [P-SCALE](../overview.md#target-businesses-and-planning-scale) for test data, session counts, daily mix and synthetic bursts. Exercise same-table contention independently. Test cancellation before payment, checkout expiry, late verified success, duplicate effects, cross-restaurant grants and competing refunds/approvals. See the [test plan](../development/implementation-testing.md) for cases and expected outcomes.
