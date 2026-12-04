# Deployment & Operational View

## Proposed architecture

[Deployment diagram](../../assets/diagrams/deployment/deployment.png) · [Editable source](../../assets/diagrams/deployment/deployment.puml) · [Delivery gates and maintenance responsibilities](../development/delivery-and-maintenance.md).

Use a browser-accessible web tier for the Customer App and Staff Interface. The proposed backend is a **modular monolith** that packages the Application API, use-case modules, and integration adapters in one deployable. Carry forward the proposed Google Docs §6.5/§6.8 topology: HTTPS reverse proxy serving customer/staff web applications, Spring Boot modular backend with two production replicas, PostgreSQL on a private network, transactional outbox and reconciliation/retry job, separate encrypted backup/WAL storage, separate staging/production databases and credentials. PostgreSQL holds local pending requests, authoritative references/snapshots, attempts and recovery records; POS/designated authority owns confirmed booking writes (Q-20). Docker and GitHub Actions are proposed for reproducible packaging and checks. No Redis, message broker or Kubernetes is required for the pilot. Hosting, database failover, exact worker placement and capacity remain unverified; two replicas alone cannot establish 99.5% availability. [Architecture Map](architecture-map.md)

### Why a modular monolith for the pilot

P-SCALE records Kazan, 10 restaurants, 1,000 customers, 30 concurrent customer and 10 staff sessions, 100 reservation requests and 100 pre-orders daily, peak 3× average hourly demand (Q-02–Q-09). One backend simplifies releases/rollback; local transactions coordinate payment/refund records with outbox work, not external POS commits. A PostgreSQL exclusion constraint can enforce atomicity in a labelled local-authority simulation, not independent POS writes. Provider and POS effects still cross trust and transaction boundaries. [Pilot assumptions](../overview.md#target-businesses-and-planning-scale) · [ADR-001](adr/adr-001-authoritative-booking.md) · [ADR-002](adr/adr-002-verified-payment-and-restaurant-handoff.md)

Booking, order, payment, and call modules expose application contracts. Adapters isolate partner protocols. Shared scaling and release cycles also couple failures between modules. Consider extraction if evidence shows sustained independent scaling demand, recurring cross-module failures, or incompatible release cadences. Any extraction must preserve ownership, interfaces, and recovery invariants.

Separate staging and release configuration and credentials. Supply secrets at runtime. Track endpoint and restaurant configuration. Encrypt sensitive traffic and keep credentials and raw card data out of browser code and logs. Test provider, POS, and notification adapters against agreed contracts before enabling them.

## Release, recovery, and rollback

| Situation | Proposed operational behavior |
| --- | --- |
| Schema or configuration change | Validate migration on representative staging data and rehearse a verified restore. Preserve compatibility with the previous application version through the rollback window where feasible. Version application, schema, and non-secret configuration together for release review. For an incompatible change, plan a forward repair or controlled data recovery before deployment. Nightly backup, continuous WAL archive, RPO 15 minutes and RTO 2 hours are proposed below; retention and tested recovery remain open. |
| Booking authority result missing | Return `SOURCE_UNAVAILABLE` when Tabiora cannot obtain an authoritative result. Preserve existing confirmed reservations. A lost reply can leave the write outcome uncertain. Investigate at the authority before presenting a confirmation or repeating an uncertain operation. Use stable request ID and authoritative lookup before retry; reject integrations without verified all-channel coordination. |
| Provider timeout or lost callback | Record `UNKNOWN` when a terminal outcome cannot be verified. Query or replay verification for the same attempt reference. Apply verified effects without duplicates, preserve financial truth, and send ineligible or unresolved cases to authorized review. The designated restaurant payment operations contact investigates with provider (Q-48); notify manager and customer. Reconcile separate refunds and reserve refundable balance; exact provider contract remains D-04. |
| POS unavailable or acknowledgement delayed | Keep handoff in `PENDING` or `FAILED` as appropriate under P-INTEGRATION. Retry or reconcile using the original business reference. Mark `DELIVERED` only on agreed acknowledgement. Proposed Google Docs retry schedule: 5 s, 30 s, 2 min, 10 min; then FAILED/escalate to manager. Staff verify/manual sync or acknowledge; notify affected customers (Q-23). |
| Waiter endpoint fails or staff do not respond | Track missing receipt separately from human response. Preserve the call and its reference for repeat notification to a permitted Manager. Notify manager initially and again if unanswered (Q-34/Q-35); retain proposed 60 s unacknowledged-call alert threshold from Google Docs as an operational proposal, not a confirmed re-notification deadline. |
| Application rollback or database restore | Stop or coordinate affected dispatch and reconciliation while recovering. A code rollback cannot reverse a confirmed provider charge or restaurant acceptance. Restore local records to a verified point, reconcile external outcomes using stable references, and verify pending work before resuming dispatch. Escalate mismatches for authorized resolution under D-04/D-06. |

## Operational signals

Use redacted correlation references (NFR-008). Track booking conflicts separately from authority errors, age of `UNKNOWN` payments, handoff backlog and acknowledgement age, failed or unacknowledged waiter calls, latency, and access denials. Validate that each signal supports investigation. Recorded Q-39–Q-43 targets: 5 s booking result/pending, 3 s waiter delivery, 5 s search, 3 s essential menu, 99.5% monthly availability excluding announced maintenance. Use proposed alert thresholds below separately from stakeholder targets. See [NFR-003 measurement rules](../requirements/non-functional-requirements.md#availability-operating-hours-versus-measured-service).

## Staging release gates

| Gate | Required evidence before the affected release capability |
| --- | --- |
| Booking contract | Parallel same-table overlapping writes preserve NFR-004. Include each participating channel where supported and inject authority failure. [ADR-001](adr/adr-001-authoritative-booking.md) |
| Payments and handoff | Inject provider timeout, missing, duplicate and out-of-order callbacks, and interruption between payment recording and handoff. Inject POS delay or outage, replay with the same reference, and verify separate acknowledgement and financial outcomes. [ADR-002](adr/adr-002-verified-payment-and-restaurant-handoff.md) |
| Staff access and service | Verify receipt, human acknowledgement, and resolution as separate events. Inject notification failure and attempt an operation from an unrelated restaurant. Check explicit Permission and tenant scope, anonymous availability vs reservation detail, and manager-first delivery. [Waiter-call sequence](sequence-diagram.md#waiter-call) |
| Release and recovery | Rehearse migration, application rollback or forward repair, backup restoration, and reconciliation with a provider/POS test environment. Verify rollback preserves external outcomes and resumes pending work without duplicate effects. Label mock partner results and keep them distinguishable from partner contract evidence. [Lab 11 Deployment Plan](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.r75t8oa0l1gw#heading=h.botkhs47kfcb) |

## Retained operational proposals from Google Docs §6.8

| Area | Proposal, not implemented or independently approved |
| --- | --- |
| Release workflow | Peer-reviewed PR with FR/NFR/UC/D references; reproducible build/static/unit/module/contract tests; deploy same versioned Docker artifact to staging; fault-injection/mobile/access and restore checks; partner sandbox evidence before enabling real integrations; product/technical/test go-no-go approval; limited pilot rollout. |
| Maintenance | Recorded Q-44 preference 02:00–05:00 local, at least 48 h advance notice to restaurants, minimize weekends/holidays/peak hours. Separate planned maintenance from outage measurements. |
| Alerting | Any confirmed overlap or unauthorized mutation; UNKNOWN payment or handoff older than 10 min; call unacknowledged over 60 s during staffed service; five consecutive failed one-minute probes. These are proposed internal thresholds, not service SLAs. Add refund backlog and refundable-balance violation monitoring as a design extension. |
| Backup/restore | Nightly PostgreSQL backup and continuous WAL archive to separate encrypted storage; proposed RPO 15 min and RTO 2 h. Monthly staging restore verifies references, constraints, pending outbox work and payment reconciliation; record actual recovery results. |
| Recovery ownership | Google Docs proposes Ernest as technical incident owner, restaurant manager for restaurant-specific escalation, Masha records verification. Q-48 designated restaurant payment contact owns unknown payment investigation with provider. On-call rota and technical release/test roles remain to be confirmed. |
| Incident response | Pause affected writes on double booking, false success, duplicate charge/refund, unauthorized mutation or lost confirmed handoff; preserve references, reconcile external outcomes and obtain restart approval. Rollback never reverses external effects. |

[Original physical view](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.1wtt1kiyki6) · [Data ownership and interfaces](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.eubwrgqw41w2) · [Deployment and operation](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.900fqobxim0w). Commercial six-month horizon and academic delivery schedule are separate; detailed release gates remain in verification stage.

## Implemented / verified

Implementation, staging, partner contracts, recovery rehearsals, and production evidence remain pending. Lab tooling, deployment steps, and maintenance are proposals. [Lab 11 Test Plan](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.r75t8oa0l1gw#heading=h.suljx3hzzq1j) · [Lab 12 Maintenance Plan](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.4otosi6950iz)
