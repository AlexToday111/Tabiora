# Tabiora Architecture Map

**Proposed logical design, consolidated 2026-12-04.** The draw.io source and PNG use the revised POS/designated authority, Manager permissions and payment/refund boundary. The pilot groups the API, core modules, and integration adapters in one backend deployable. [Deployment & Operational View](deployment-operational-view.md#why-a-modular-monolith-for-the-pilot) · [Editable Lab 10 map](https://drive.google.com/file/d/1uazruv4TbqWrvL1MU_owLgO34Xjf3RWy/view)

![Tabiora Architecture Map showing the Tabiora boundary, logical modules, external systems, and legend](../../assets/diagrams/architecture-map/architecture-map.png)

[Editable draw.io source](../../assets/diagrams/architecture-map/architecture-map.drawio) · [Full-size PNG](../../assets/diagrams/architecture-map/architecture-map.png)

Print the PNG at full content width on a landscape page.

Solid arrows show calls and integration requests. Dashed arrows show proposed payment reconciliation and handoff recovery. Dotted arrows show persistence access.

Traceability: smartphone access (AC-003), staff operations (FR-012–FR-014, NFR-006, AC-004), discovery and menu (FR-001–FR-004, FR-006), and operation records (NFR-008).

## State ownership

| State or record | Owner and boundary | Traceability |
| --- | --- | --- |
| Reservation | One coordinated authority determines whether a table and interval can be committed. Restaurant POS or designated central reservation system fulfils `BookingAuthority` (Q-20). Tabiora stores pending requests and authoritative references; manual manager approval and automatic POS mode use the same atomic commit. An overlap returns `CONFLICT`, invalid input returns `INVALID`, and an unobtainable authoritative result returns `SOURCE_UNAVAILABLE`. Only authoritative evidence establishes `CONFIRMED`. | FR-004–FR-005, NFR-004, AC-001, AC-004–AC-005, [ADR-001](adr/adr-001-authoritative-booking.md) |
| `Payment` and `PreOrder` | The Payment Provider is the source of verifiable financial outcomes. Tabiora tracks payment attempts and evaluates pre-order and visit eligibility. The restaurant bill follows UC-06; POS owns the final bill (Q-22). Tabiora retains quoted/versioned snapshots and does not change the original bill. | FR-007–FR-008, FR-011, NFR-005, NFR-008, AC-002, [ADR-002](adr/adr-002-verified-payment-and-restaurant-handoff.md) |
| `Refund` | Tabiora owns request/attempt state and reserved refundable balance; payment provider owns verified refund outcome. Original Payment status remains immutable. | Q-31/Q-32, FR-008, FR-013, NFR-008, ADR-002 |
| `Manager` / `Permission` | Tabiora owns restaurant-scoped membership and explicit grants; anonymous users receive availability projection only. | Q-33, NFR-006, AC-004 |
| `DeliveryStatus` | Tabiora tracks restaurant handoff separately. Agreed Restaurant/POS acknowledgement establishes `DELIVERED`. D-06 governs acknowledgement and recovery. | FR-009, AC-005–AC-006, P-INTEGRATION, [ADR-002](adr/adr-002-verified-payment-and-restaurant-handoff.md) |
| `WaiterCall` | Tabiora retains the call. Endpoint receipt establishes `NOTIFIED` under P-CALL. A Manager with active membership and HANDLE_WAITER_CALL atomically claims a NOTIFIED call; resolution checks the assigned handler and current permission. Manager receives initial/repeat notification (Q-34/Q-35); exact retry schedule remains proposed. | FR-010, FR-014, NFR-002, NFR-006, AC-004 |

Proposed PostgreSQL persistence stores Tabiora-owned records, pending requests, authoritative reservation references/snapshots and outbox. The POS/designated system owns confirmed booking writes. Handoff starts from confirmed reservations or eligible confirmed pre-orders (release 1 unpaid; release 2 verified paid if required). Candidate recovery reuses stable references and versions. Partner capabilities and acknowledgement contracts require verification. [Architecture Baseline v1.1](architecture-baseline.md) · [Proposed lifecycle model](../requirements/functional-requirements.md#proposed-lifecycle-model)

## Component responsibilities and logical interfaces (Google Docs §6.7 consolidated)

| Component | Responsibility / contract |
| --- | --- |
| Application API and access control | Validate customer ownership, active Manager membership and explicit Permission on each action. Public discovery and availability projections expose no individual booking. |
| Discovery/content | POS-managed menu/prices synchronized; manager maintains non-POS-owned content/floor plan. Cache external source, version and retrieval time; availability preview is advisory. |
| BookingService / BookingAuthority | Coordinate per-restaurant confirmation mode, pending requests, createIfAvailable(requestId, restaurant, table, interval, guestCount), changeIfAvailable, cancelIfPermitted and authoritative lookup; no independent local commit. |
| Order / Payment / Refund | Maintain order/quote and local payment/refund attempts. PaymentProviderPort initiate, verify, query and refund operations use stable references. POS bill flow is separate. |
| POSIntegration | Send/acknowledge businessRef and version; keep independent delivery state; reconcile before replay. A booking already committed by POS is not created again. |
| WaiterCall / StaffNotifier | Active visit verified with restaurant/table QR or manual fallback; notify manager first/retry manager, authorized staff handle. Endpoint receipt and acknowledgement separate. |
| PostgreSQL / recovery task | Local records, source references, transactionally persisted outbox, retry/reconciliation claims across replicas. No raw cards or duplicated external truth. |

All external interface requests validate restaurant context, use authenticated TLS and reuse stable references. Exact wire schemas and provider contracts remain unverified. [Original §6.7](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit#heading=h.lrlflfdoufxi).
