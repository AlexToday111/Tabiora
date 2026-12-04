# Measurable Quality Attributes

Definitions:

- **Approved** — invariant or agreed baseline behaviour from the recorded NFR/AC text.
- **Proposed evaluation target** — a numerical target suggested as a starting point for measurement, with stated rationale, explicitly not stakeholder-approved.
- **TBD** — no agreed value; measurement method is defined but acceptance threshold remains open.

Workload reference: P-SCALE records 10 restaurants, 1,000 customers, 30 concurrent customer and 10 Manager sessions, 100 reservations and 100 pre-orders daily, peak 3× average hourly demand (Q-04–Q-09). Synthetic contention/burst cases remain separate test assumptions.

## 1. Measurement conventions

All latency measurements are **outcome-aware**: fast failures are not counted as successful samples. For each NFR, report per-outcome distributions (success, conflict, empty, error, unavailable) and a separate **end-to-end** figure that includes authoritative external time. Invalid-input handling is reported separately from valid-request latency. Environment, dataset, traffic mix, network profile, observation window, and design revision must be recorded with every measurement.

Unless stated otherwise, latency is reported as **p95 and p99 in seconds**, and success metrics as **fraction of attempts within the agreed window**.

## 2. Per-NFR measurement definitions

### 2.1 NFR-001 — Reservation response

- **Scenario:** Receive a valid reservation request (customer, restaurant, table, interval, guest count) at Tabiora's boundary; stop at customer-visible result or explicit PENDING_CONFIRMATION. Report invalid requests separately.
- **Verification:** P-SCALE fixtures, same-table contention and non-contending reservations; use an integrated or labelled simulated authority. Include authority time; report p95/p99 per outcome, success/conflict/source-unavailable rates and final approval latency separately.
- **Target/status:** ≤5 s to result or pending in normal conditions (Q-39); measurement conditions and evidence pending. SOURCE_UNAVAILABLE is an error, not a successful latency sample.

### 2.2 NFR-002 — Waiter-call delivery

- **Scenario:** Create a valid waiter call (FR-010) for a restaurant/table; stop at responsible Manager endpoint receipt, not dispatch or human acknowledgement.
- **Verification:** Single calls, bursts and offline endpoints; measure p95/p99 including routing/retry, receipt success and DELIVERY_FAILED rate. Report human acknowledgement separately; failed delivery is not a slow successful sample.
- **Target/status:** ≤3 s to endpoint receipt under normal conditions (Q-42); endpoint and measurement profile pending.

### 2.3 NFR-003 — Booking and payment availability

- **Scenario:** Separate scheduled booking/payment probes; record success, correct business outcomes (e.g. valid conflict), and failures including unavailable authority/provider.
- **Verification:** Successful-probe fraction and outage minutes over at least the reporting period; report calendar and maintenance-adjusted availability separately. State cadence and exclusions; record unexpected/provider outages and inject partner outages separately. UNKNOWN is pending financial truth, never success.
- **Target/status:** ≥99.5% monthly excluding announced planned maintenance (Q-43); preferred 02:00–05:00 local with 48 h restaurant notice (Q-44). Infrastructure evidence and probe conditions pending.

### 2.4 NFR-004 — No double booking

- **Scenario:** Concurrent valid overlapping requests through every participating channel, for one table; inspect final authoritative outcomes. Also test conflicting reschedule, same-table contention separately from aggregate load, and agreed D-08 concurrency.
- **Verification:** Count CONFIRMED reservations and report SOURCE_UNAVAILABLE independently; authority failure must not create a confirmed result.
- **Target/status:** At most one confirmation (approved NFR-004 invariant); cross-channel guarantee requires D-02 coordination. Adjacent interval/buffer policy TBD.

### 2.5 NFR-005 — Security of sensitive data in transit

- **Scenario and verification:** Inventory sensitive customer/staff/provider/restaurant paths, inspect transport, certificates and logs. Any insecure transport or leaked card details/credentials fails, regardless of latency.
- **Target/status:** Zero insecure sensitive-data paths and zero secrets in logs (NFR-005/AC-002 invariant); sensitive-field inventory, certificate lifecycle, protocol configuration and review criteria TBD.

### 2.6 NFR-006 / AC-004 — Authentication, authorization, multi-restaurant access

- **Scenario and verification:** Test every management operation (reservations, orders, availability, menus, call receipt/handling) across unauthenticated, missing-permission, foreign-restaurant, service-only, booking-only and combined grants. Inspect response, mutations, leaks and restaurant attribution.
- **Target/status:** Zero successful breaches or incorrectly scoped reads/writes (NFR-006/AC-004 invariant); default grants, identity and approved matrix pending D-11.

### 2.7 NFR-007 / AC-003 — Mobile usability

- **Scenario:** Run discovery, table selection, menu, booking, checkout/cancel/abandonment, waiter call and bill payment by touch on the agreed mobile matrix; record completion, abandonment and failure.
- **Verification:** Task completion rate/time per profile, clipped controls and unreadable/missing errors; record exact OS/device/browser/viewport/connectivity. External failures must produce readable outcomes, not blank screens; task time is separate from individual NFR latency.
- **Target/status:** Android/iOS modern browsers and latest two major Chrome/Safari/Firefox/Edge versions (Q-45); all selected journeys completable, no clipped controls, readable errors proposed. Exact D-08 matrix/thresholds pending.

### 2.8 NFR-008 — Logging / observability

- **Scenario and verification:** Follow one correlation reference from booking/order creation through payment and delivery resolution or window close, injecting duplicate/late results. UNKNOWN, DELIVERY_FAILED and REVIEW_REQUIRED must remain visible. Measure fraction of defined transitions traceable and count secrets in logs.
- **Target/status:** 100% traceability of agreed events, zero secrets; invariant approved, event list/retention/readers/tamper protection TBD.

### 2.9 NFR-009 — Search latency

- **Scenario and verification:** Measure search receipt at Tabiora boundary to customer-visible results/empty/error. Use P-SCALE data, Q-14/D-01 filter mix, stated traffic and network; report per-outcome p95/p99, distribution and external-lookup time (included in end-to-end). Failures are not fast successes.
- **Target/status:** ≤5 s to displayed search under normal network conditions (Q-40); measurement conditions pending.

### 2.10 NFR-010 — Menu latency

- **Scenario and verification:** Measure menu request receipt to usable essential content, separately from complete multimedia. Report p95/p99 for each and unavailable-menu error rate; unavailable data is not an empty menu. Use P-SCALE and agreed D-12/Q-46 sizes/network.
- **Target/status:** ≤3 s for names, descriptions, prices and allergens under normal conditions (Q-41); media may load progressively; measurement conditions pending.

### 2.11 NFR-011 / AC-004 — Multi-restaurant architecture

- **Scenario and verification:** Onboard a second restaurant with distinct staff/menu/table data; inspect configuration count/type, required core-code changes and attempted foreign access from first-restaurant membership. Any core-code change within agreed onboarding scope or cross-restaurant leak fails.
- **Target/status:** Zero core-code changes and zero breaches within the agreed D-01/D-02 boundary; capability/invariant accepted, boundary and evidence partial.

### 2.12 NFR-012 — Adaptive multimedia

- **Scenario and verification:** Throttle a connection at an agreed D-12/Q-46 profile; inspect selected/rendered detail level, fallback availability and completion. Fallback succeeds only when it matches the profile.
- **Target/status:** Essential text remains usable on slow/unstable links, including R1 FR-006; compressed progressive images and optional multimedia under FR-016/NFR-012. Behavior recorded; throttle thresholds pending.

## 3. Focus-area call-outs

### 3.1 Reservation response (NFR-001)

See §2.1: include authority time at the application boundary; p95/p99 are diagnostic until a percentile threshold is approved.

### 3.2 Waiter-call delivery (NFR-002)

See §2.2: dispatch is not endpoint receipt; human acknowledgement is a separate D-07 operational metric.

### 3.3 Booking/payment availability (NFR-003)

See §2.3: 24/7 operating hours do not mean 100% uptime. Q-43 supersedes the earlier 99.9% proposal; no measured availability is claimed.

### 3.4 Search and menu latency (NFR-009, NFR-010)

See §2.9–2.10: report customer-visible timings, internal/external processing and multimedia completion separately.

### 3.5 Security (NFR-005, NFR-006)

See §2.5–2.6: security acceptance is invariant-based, not percentile-based.

### 3.6 Multi-restaurant access (NFR-006, AC-004, NFR-011)

See §2.6 and §2.11: test different grants for the same person in separate restaurants. No Permission assignment crosses restaurant boundaries.

## 4. Acceptance conditions and approval of remaining proposals

Recorded Q-39–Q-46 targets supersede earlier conflicting numerical proposals. For any stricter internal benchmark or remaining proposed threshold, approval requires a decision record under the relevant D-ID (D-08 mainly, plus D-02, D-04, D-07, D-12) containing: selected value, rationale, owner, date, observation window, workload, network profile, percentile choice, and affected FR/NFR/AC references. Until then, any report using these numbers must label them **Proposed evaluation target — not approved**, and must not present them in a Final PDF or stakeholder deck as agreed NFRs.

## 5. Status summary

Recorded targets, invariant status and remaining parameters are listed with each NFR in §2. All verification is planned.
