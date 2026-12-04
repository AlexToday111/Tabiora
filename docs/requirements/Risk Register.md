# Risk Register


## 1. Scoring criteria

### Probability (no random numeric percentages)

| Level | Meaning |
| --- | --- |
| Low | No known trigger in the current design; would require a decision or external event that is not currently pending. |
| Medium | Plausible within the project timeline; depends on an open D-ID, an unconfirmed decision, or an external party whose behaviour is not yet agreed. |
| High | Expected to occur unless a decision, design change, or agreement is made; triggered by one or more currently open D-IDs or known unmitigated dependencies. |

### Impact

| Level | Meaning |
| --- | --- |
| Low | Local inconvenience; recoverable within minutes; no customer money at stake; no data exposure. |
| Medium | One or more customers or one restaurant affected; recoverable within the same day; limited financial impact; no confirmed cross-boundary data leak. |
| High | Customer-facing double charge or double booking; restaurant unable to serve confirmed guests; cross-restaurant data exposure; extended booking/payment outage; or any event that blocks a Must Have requirement. |

### Residual risk

Residual risk = likelihood × impact **after** the listed mitigation is in place and its detection signal is being observed. Where mitigation depends on an open D-ID, residual risk is stated for “mitigation partially applied” and must be re-scored once that decision is recorded.

## 2. Risk register

Updated 2026-12-04 against recorded Q-answers and unified Manager model. Original risk IDs, impact categories and proposed owners retained; re-scoring is a design-stage proposal awaiting team review.

| Risk ID | Event / cause | Probability | Impact | Mitigation | Detection / monitoring | Owner (proposed) | Residual risk |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RISK-001 | Independent booking channels or unverified authoritative contract (Q-20). | High until shared partner contract verified | High — customer arrives to a table that is not available; violates NFR-004 invariant. | Use POS/designated authority for both modes; stable request ID, authoritative lookup after lost reply, atomic change and concurrent approval tests TC-BOOK-01–07. | Same-table contention test at the agreed concurrency; production-style alert on any `CONFIRMED` reservation that overlaps an existing `CONFIRMED` for the same table/interval; periodic reconciliation of confirmation counts. | Architecture Owner + Integration Owner | High pending evidence; reassess after partner tests and monitored invariant. |
| RISK-002 | Unknown/late/duplicate payment or excessive/duplicate refund (Q-29/Q-31/Q-32/Q-48). | High while provider behavior unverified | High — double charge or invisible charge; financial truth and customer trust at stake. | Reconcile same attempt; block new charge while unresolved; preserve SUCCEEDED; eligible refund or review; atomically reserve refundable balance and reconcile same refund reference. TC-PAY-01–07, TC-REFUND-01–02. | Reconciliation backlog/age, duplicate provider effect and refundable-balance violation alerts; fault injection. Multiple legitimate failed attempts alone are not duplicate charges. | Payment/Integration Owner + Operations Lead | High pending provider and regression evidence; no reduction based on documentation alone. |
| RISK-003 | POS unavailable or confirmed order/reservation unacknowledged (Q-23). | High — external dependency | Medium–High — restaurant prepares without customer data, or customer arrives without restaurant being informed. | Transactional outbox, same reference/version, acknowledgement required; proposed retry 5 s/30 s/2 min/10 min; Manager verifies/manual sync and affected customer updates. TC-POS-01–02. | `DeliveryStatus` dashboard per restaurant; `FAILED` count and age; inject POS-outage test per recorded failure-injection checks; alert when undelivered items exceed the operational follow-up window (window itself TBD under D-06). | Integration Owner + Restaurant Manager (staff side) | High pending contract/recovery evidence. |
| RISK-004 | Manager accesses another restaurant or acts without explicit Permission (Q-33). | Medium pending identity/grant implementation | High — cross-restaurant exposure; potential trust and legal consequences. | Active Manager membership and required Permission on each action; anonymous availability projection only; deny foreign and missing grants. TC-AUTH-01–02, TC-CALL-03, TC-STAFF-01. | Permission denial matrix and audit of restaurant scope; alert on unauthorized access/mutation. | Security Owner + Architecture Owner | High impact remains; reassess after denial tests and monitored audit. |
| RISK-005 | Recorded NFR targets missed or measurement conditions/partner SLA not verified (Q-06–09/Q-39–45). | Medium–High pending measurement | Medium–High — verification cannot pass or fail; performance and availability claims are unsubstantiated; Proposed evaluation targets may be mistaken for agreed ones. | Use recorded 5/3/5/3-second and 99.5% targets, separate proposed internal benchmarks; record workload, network and outcome distributions; TC-NFR-01–02. | Traceability check: every NFR has (a) a measurement definition, (b) a status, (c) a target, and (d) an approval record. Gap report regenerated each baseline review. | Product Owner + QA/Test Owner | Medium–High pending representative measurement; no passed SLA claimed. |
| RISK-006 | External API changes, missing regression coverage, or the integration partner is unavailable for integration checks. | Medium — provider contracts and POS APIs are not yet selected (D-02, D-04, D-06) | Medium–High — silent breakage of booking, handoff, or payment; regression escapes to release. | Define logical ports (BookingAuthority, POSIntegration, PaymentProviderPort, StaffNotifier) with contract tests; pin provider versions and record change notices; maintain integration test doubles for partner-unavailable windows; require an integration evidence pack per partner before any release gate. Mitigation is **partially applied** until partners are selected. | Contract-test run on each build; version-drift alert from provider changelog; scheduled partner-unavailable drills; test-report review at each sprint review. | Integration Owner + QA/Test Owner | Medium once contract tests and doubles exist; High while no partner is selected. |
| RISK-007 | Academic schedule or commercial release slips due to unresolved contracts, scope or conflicting baselines. | Medium–High pending release planning | Medium — reduced quality of Must Have verification; late discovery of blocked work; Proposed evaluation targets used as commitments. | Separate academic 12-week proposal and recorded six-month commercial MVP; release 1 without mandatory online payment, release 2 payment and service calls; track open technical dependencies and gates. | Sprint review checks that in-progress items reference an approved D-ID where required; dependency dashboard for open D-IDs; scope-delta report against P-* proposals. | Product Owner + Project Coordinator/Scrum Master | Medium pending review of delivery plan. |
| RISK-008 | Diagrams and models drift from the requirements and decision register (e.g. a diagram shows P-* behaviour as if approved, or contradicts FR/NFR text). | Medium — multiple P-* proposals and open D-IDs increase divergence chance | Medium — misleading readers of the Final Report; risk of building against stale diagrams. | Treat the requirements and decision register as the source of truth; require a model-review step in each release cycle; label proposed diagrams as `Proposed` and rejected/deferred ones as `Deferred — not approved`; keep IDs stable across documents. | Cross-reference audit: each diagram element traced to an FR/NFR/AC or a P-*/D-ID; diff of identifiers between diagram and register at each baseline review. | Architecture Owner + Project Coordinator | Low once the audit is part of each baseline review. |
| RISK-009 | Manager endpoint offline, call lost or dispatch misrepresented as receipt/acknowledgement (Q-34–36/Q-42). | Medium — endpoint and staffing dependency | Medium–High — customer believes service is coming; no responsible Manager actually notified; restaurant reputation hit. | Verify active visit; manager-first/repeat notification; preserve call ID and pending visibility; separate dispatch/receipt/human response. TC-CALL-01–04. | Endpoint-receipt metric per restaurant; `DELIVERY_FAILED` alert; review of customer-facing copy against the three-state model; endpoint-failure injection test per recorded reliability checks. | Operations Lead + Restaurant Manager (staff side) | Medium pending endpoint contract and tests. |
| RISK-010 | POS-owned menu/price or manager-owned content is stale/conflicting/unavailable (Q-21). | Medium — freshness contract pending | Medium — customers see unavailable or wrong tables/dishes; pre-order cannot be placed against a fresh menu. | Record source/version/retrieval time; synchronize POS-owned content and permit updates to non-POS-owned fields; show unavailable/stale data honestly. TC-DISC-02. | Freshness probe per restaurant; unavailable-data error rate reported per NFR-010-style outcome; customer-support flags for wrong/incomplete content. | Product Owner + Integration Owner | Medium pending freshness monitoring and integration evidence. |

| RISK-011 | Database failure, corrupted backup or incompatible schema migration loses local records or pending reconciliation work (Google Docs §8, original R-06). | Medium — hosting and restore evidence pending | High — financial references, access data or confirmed handoff records lost; release blocked. | Nightly backup, continuous WAL archive to separate encrypted storage, migration rehearsal, monthly staging restore; proposed RPO 15 min and RTO 2 h. Verify authoritative references and pending outbox/payment work before resuming writes. TC-REC-01. | Backup/WAL age, restore success and measured RPO/RTO, reconciliation backlog after recovery; missed target blocks promotion. | Ernest (technical recovery), Masha (verification), proposed; M6 | High impact remains; reassess after observed restore and recovery rehearsal. |

## 3. Notes on ownership and detection

- **Owner roles are proposals.** Product Owner, Architecture Owner, Integration Owner, Security Owner, QA/Test Owner, Operations Lead, Project Coordinator/Scrum Master, and Restaurant Manager (staff side) are role labels used for planning. They are **not** production on-call assignments and do not imply staffing commitments.
- **Detection signals must be observable.** “No detection” is not an acceptable residual state for any High-impact risk. Where the detection depends on a parameter that is still TBD (e.g. the undelivered-handoff window under D-06, the reconciliation SLA under D-04), the register states that dependency explicitly rather than inventing a value.
- **Residual risk is stated against partial mitigation.** Q-answers and project decisions are recorded, but implementation and detection evidence are pending. Mitigations described here are planned, not demonstrated. Residual risk is downgraded only after mitigation is implemented and its detection signal is observed. This keeps the register honest against the current design-stage status.
- **Cross-reference.** Each risk carries the D-IDs, Q-IDs, and FR/NFR/AC references affected. If a decision is recorded in `open-questions.md`, re-score the affected rows and note the change with a date and reviewer.

## 4. Minimum-set coverage check

| Required minimum risk | Covered by |
| --- | --- |
| Two channels book one table simultaneously / data owners disagree (D-02) | RISK-001 |
| Payment after timeout with UNKNOWN outcome, late callback, or duplicates (D-04) | RISK-002 |
| POS unavailable, message not delivered/acknowledged (D-06) | RISK-003 |
| Staff accesses another restaurant’s data (P-STAFF / NFR-006) | RISK-004 |
| Undefined NFR, unconfirmed workload and SLA (D-08) | RISK-005 |
| External API change, regression coverage, partner unavailable for integration checks | RISK-006 |
| Team/project: deadlines, unconfirmed requirements dependency, diagram staleness | RISK-007 (timeline/requirements dependency), RISK-008 (diagram staleness) |
| Additional domain risks surfaced from the recorded reliability checks | RISK-009 (waiter-call delivery/acknowledgement), RISK-010 (content ownership/freshness), RISK-011 (data loss/recovery, proposed) |
