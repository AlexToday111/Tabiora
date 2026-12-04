# Delivery and maintenance

Proposed academic schedule of six two-week Sprints. The six-month commercial MVP horizon begins on project approval. The estimated RUB 8 million covers development, testing, deployment and initial support.

| Milestone | Date | Accountable | Dependency | Reviewable deliverable |
| --- | --- | --- | --- | --- |
| M1 | 20 Dec 2026 | Zakhar | Start 7 Dec | Requirements baseline, partner requests, acceptance cases |
| M2 | 3 Jan 2027 | Ernest | M1 | Staging build, schema, adapter contracts |
| M3 | 17 Jan 2027 | Nikita | M2 | Discovery and booking increment, contention evidence |
| M4 | 31 Jan 2027 | Ernest | M3, partner sandbox | Unpaid pre-order and handoff (R1), separate payment/reconciliation demonstration (R2) |
| M5 | 14 Feb 2027 | Nikita | M2, M3 | Scoped staff operations (R1) and waiter assistance demonstration (R2) |
| M6 | 28 Feb 2027 | Masha | M3–M5 | Integrated demonstration, staging acceptance and restore rehearsal |
| Readiness | 28 Feb 2027 | Ernest | M6, operational and partner gates | Internal readiness decision and recorded blockers |

Missing contracts restrict the demonstration to labelled simulations. Re-estimate dependent milestones at the next Sprint Review. Production promotion requires partner evidence.

## Recurring ownership and incident response

Ernest monitors automated alerts, checks backups daily, reviews capacity monthly and rotates credentials every 90 days or after a compromise. Nikita reviews dependencies each Sprint and applies confirmed critical patches within 24 hours, subject to incident review. Masha rehearses restoration monthly and runs contract and regression checks before releases. Zakhar reviews the risk register each Sprint. The maintenance log records job and alert results, the release revision, restore time and owner. Before release, the team must agree on support hours and an on-call rota; continuous human coverage is not assumed.

Monitoring covers request latency and errors, booking authority outages, the age of the oldest UNKNOWN payment, failed or delayed POS handoffs, unacknowledged calls, access denials and backup age. Ernest is the proposed technical incident owner; the restaurant manager receives restaurant-specific escalations, and Masha records verification. An alert is raised for any overlapping confirmed reservation or unauthorized mutation, an UNKNOWN payment or handoff older than 10 minutes, a call unacknowledged for more than 60 seconds during staffed service, or five consecutive failed one-minute probes. If a critical integrity violation occurs, suspend the affected writes and retain their references for reconciliation. Continuous human support is not assumed until an on-call rota is agreed.

The backup plan calls for a nightly PostgreSQL backup and continuous WAL archiving to separate encrypted storage. The proposed targets are an RPO of 15 minutes and an RTO of two hours. Once a month, restore a backup to staging and verify the recovered references, booking constraints, pending outbox work and payment reconciliation. Record the recovery time and data-loss interval in the release log. We still need infrastructure test results to establish recovery and availability.

Record the trigger, accountable owner, action, observed recovery and next review in the incident ticket. See the [risk register](../requirements/Risk%20Register.md) and [operational design](../architecture/deployment-operational-view.md).
