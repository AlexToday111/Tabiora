# Tabiora Architecture Map

**Proposed logical design.** The pilot deploys the API, domain modules and integration adapters together. [Deployment & Operational View](deployment-operational-view.md#why-a-modular-monolith-for-the-pilot) · [Editable Lab 10 map](https://drive.google.com/file/d/1uazruv4TbqWrvL1MU_owLgO34Xjf3RWy/view)

![Tabiora Architecture Map showing the Tabiora boundary, logical modules, external systems, and legend](../../assets/diagrams/architecture-map/architecture-map.png)

[Editable draw.io source](../../assets/diagrams/architecture-map/architecture-map.drawio) · [Full-size PNG](../../assets/diagrams/architecture-map/architecture-map.png)

Solid arrows show calls and integration requests. Dashed arrows show proposed payment reconciliation and handoff recovery. Dotted arrows show persistence access.

Traceability: smartphone access (AC-003), staff operations (FR-012–FR-014, NFR-006, AC-004), discovery and menu (FR-001–FR-004, FR-006), and operation records (NFR-008).

## State ownership

| Record | Owner / invariant | Traceability |
| --- | --- | --- |
| Reservation | POS/designated authority commits the interval; Tabiora tracks requests and references | FR-004/005, NFR-004, AC-001/004/005, [ADR-001](adr/adr-001-authoritative-booking.md) |
| Payment / PreOrder | Provider verifies payment; Tabiora owns eligibility and attempts; POS owns the bill | FR-007/008/011, NFR-005/008, AC-002, [ADR-002](adr/adr-002-verified-payment-and-restaurant-handoff.md) |
| Refund | Separate attempt and reserved refundable balance; provider verifies outcome; original charge remains successful | Q-31/32, FR-008/013, NFR-008, ADR-002 |
| Manager / Permission | Active restaurant membership and explicit grants; public availability only | Q-33, NFR-006, AC-004 |
| DeliveryStatus | Matching restaurant acknowledgement establishes DELIVERED | FR-009, AC-005/006, P-INTEGRATION, ADR-002 |
| WaiterCall | Endpoint receipt, atomic claim and human acknowledgement remain distinct | FR-010/014, NFR-002/006, AC-004 |

PostgreSQL stores local records, references and outbox work. The [baseline](architecture-baseline.md) and [lifecycle model](../requirements/functional-requirements.md#proposed-lifecycle-model) define outcomes, guards and recovery rules.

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
