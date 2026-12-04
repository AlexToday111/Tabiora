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

Use the [per-NFR measurement definitions](Quality%20Attributes.md#2-per-nfr-measurement-definitions) for stimulus, environment, metric, target and open conditions. The [test plan](../development/implementation-testing.md) maps these to named checks. NFR-004 must cover every participating channel, reschedule failure and no partial mutation; NFR-006 must allow public availability but deny anonymous individual reservations and all unauthorized/cross-restaurant actions. Identity/session, default grants and audit policy remain TBD. For NFR-008 correlate booking, order, payment/refund, protected actions and handoff, without secrets; event fields, readers, retention and tamper protection remain open.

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
