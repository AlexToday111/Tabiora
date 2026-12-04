# ADR-001 Use a Single Authoritative Booking Mechanism

## Status

**Project design selected; partner contract unverified.** Q-20 records POS or designated central reservation system as authoritative. Q-25 and the six project decisions establish the two-hour late-approval policy and per-restaurant automatic/manual confirmation. The original Google Docs §6.6 local Tabiora authority is a superseded pilot proposal; its atomicity and recovery mechanisms are retained.

## Context / ASR

FR-004/FR-005 require availability and timed reservations. A preview can go stale before submission. NFR-004 requires preventing overlaps. The decision must cover all channels that can book a table, including applicable restaurant integrations (AC-004/AC-005). NFR-001 requires a result or explicit pending status within five seconds under normal conditions (Q-39); workload from Q-06–Q-09 applies. Final approval latency is a separate metric.

## Decision

Use one coordinated `BookingAuthority` for every channel that can commit a reservation for the same restaurant and table. `checkAvailability` provides an advisory preview. `createIfAvailable` checks conflicts and creates the reservation as one atomic operation. `changeIfAvailable` revalidates the proposed interval and changes the existing booking atomically. Cancellation uses the authority's cancelIfPermitted operation; only verified cancellation changes local reservation status. Use a stable request ID and authoritative lookup after an ambiguous create, change or cancellation response; a repeated request must not create another booking.

| Result | Meaning |
| --- | --- |
| `PENDING_CONFIRMATION` | The request is awaiting manager approval, not a confirmed booking or capacity hold. |
| `REJECTED` | Authorized manager rejected the pending request. |
| `CONFIRMED` | The authority committed the reservation and returned its reference. The finite booking follows P-BOOK independently of checkout or restaurant handoff. |
| `CONFLICT` | An overlapping reservation prevented the requested commit. |
| `INVALID` | The authority rejected invalid input. |
| `SOURCE_UNAVAILABLE` | Tabiora cannot obtain an authoritative booking result. The operation may have committed if the reply was lost. Confirmation requires authoritative evidence. |

An authoritative preview may report table unavailability. Missing catalogue data follows UC-01.

The authority returns CONFIRMED, CONFLICT, INVALID or SOURCE_UNAVAILABLE for create/change. PENDING_CONFIRMATION and REJECTED are BookingService outcomes for the local manual approval workflow, not additional authority responses.

### Authority and confirmation are separate

Automatic mode submits to the restaurant's POS/designated authority; manual mode records a pending request, checks the manager's restaurant membership and CONFIRM_RESERVATION permission, and submits for atomic commitment only after approval. Rejection, conflict or unavailable authority cannot report CONFIRMED. An approved late change (less than two hours before original arrival) uses changeIfAvailable; the original booking remains intact until commit. Pending requests have no capacity hold in the current proposal; expiry and concurrent approval/rejection semantics must be defined before implementation.

### Retained technical proposal from Google Docs §2.2, §6.5–6.6

Half-open intervals [start, end), capacity checks, default zero buffer, configurable default visit duration of two hours, Europe/Moscow display and UTC persisted instants are proposed pilot settings, not stakeholder-approved policy. For a local authority in a simulator (or a contractually designated restaurant central system), a PostgreSQL transaction and exclusion constraint over confirmed restaurant/table time ranges can enforce the invariant. A local exclusion constraint alone cannot prevent bookings through an independent external POS. Exclude any integration that cannot demonstrate the shared atomic contract; iiko/R-Keeper remain candidates, not selected vendors. The contract must support stable request IDs, authoritative lookup after lost responses, conflict semantics, and atomic change/cancellation.

## Alternatives

- **Read availability, then insert without atomic protection.** Easy to prototype, but both requests can read free capacity and then confirm.
- **Allow Tabiora and POS to commit independently and synchronize later.** Each channel can continue locally, but reconciliation after the fact can discover two promises for the same table and interval.

## Consequences

- **Positive.** One contract enforces NFR-004, exposes conflict and outage outcomes, and isolates partner details behind a port.
- **Negative.** Availability and latency depend on the authority and any partner round trip. Every participating channel must use the contract. An ambiguous result after submission requires investigation at the authority before treating the booking as confirmed.

## Links / Verification

Test concurrent overlaps on one initially free table. At most one request confirms, with `CONFLICT` for losing valid requests when the source is healthy. Cover both confirmation modes and cross-channel POS requests, concurrent manager approvals, stale previews, invalid input, adjacent intervals, late changes, rejected changes preserving the original, outages, and a lost reply after possible commit. Verify that pending status meets NFR-001 without implying approval. An uncertain result yields `SOURCE_UNAVAILABLE` and requires authoritative evidence before confirmation. Use agreed D-08 workload and latency criteria.

[Original Lab 9 ADR-001](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.7qbrdid5xjwc#heading=h.tvb5yku6ecgt) · [Architecture Map](../architecture-map.md) · [Booking sequence](../sequence-diagram.md#table-reservation) · [UC-02](../../requirements/use-cases.md#uc-02--reserve-a-table) · [Reliability checks](../../requirements/non-functional-requirements.md#proposed-reliability-checks) · [Lab 11 Test Plan](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.r75t8oa0l1gw#heading=h.suljx3hzzq1j)
