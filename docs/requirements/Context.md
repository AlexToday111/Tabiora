# A. Project Context

## A.1 Problem and solution boundary

Tabiora reduces friction in restaurant visits through discovery, reservations, pre-orders, service calls and digital payment. It coordinates customer/staff operations and reports verified outcomes; restaurants retain seating, preparation and service.

Core invariants: no overlapping confirmed bookings (NFR-004); encrypted sensitive transport (NFR-005); authenticated, restaurant-scoped management (NFR-006, AC-004); traceable operations (NFR-008). AC-002 recommends delegated certified card processing without storing raw card data. See the [architecture baseline](../architecture/architecture-baseline.md#invariants-and-lifecycle-vocabulary).

## A.2 Business goals and product purpose

Enable customers to plan visits and reduce avoidable waiting, while giving restaurants reliable visibility into bookings and orders. FR-001–FR-014 cover the core journey; FR-017–FR-019 optionally personalize it subject to privacy constraints (Q-47). Service targets are acceptance criteria, not measured outcomes; conversion and satisfaction measures remain open.

## A.3 Stakeholders

| Stakeholder | Interest / need | Boundary in the recorded baseline |
| --- | --- | --- |
| Customer | Discover restaurants, view information/menu/floor plan, reserve a table, pre-order, prepay, call a waiter, pay the bill from a smartphone. | Customer operations scoped to the customer’s own visit in the prototype. |
| Manager | Receive/handle service calls; view/manage bookings and orders; maintain non-POS content and issue eligible refunds when permitted. | One employee type, restaurant-scoped Permission set; identity/default grants remain open. |
| Restaurant Owner / Operator | Coordinate table-service operations and agreed integrations. | Each restaurant is a separate business entity (AC-004). Q-15a–c record booking, order and floor operations. Q-18 includes basic transaction records, refunds and downloadable reports; full accounting is deferred. Chain-wide access and partner contracts remain open. |
| POS / Restaurant Automation Provider | Exchange booking, order, and table-availability information with Tabiora. | Integration contracts and recovery rules Open (D-02, D-05, D-06, D-10); no POS/vendor selected. |
| Payment Provider | Process payments and return verifiable results/references. | Provider, protocol, settlement currency, retry/refund, and credential design Open (D-04/D-05). |

## A.4 Target organizations and audience

Target organizations are **table-service restaurants** needing customer reservation, pre-order, service-call, and bill-payment workflows. Initial target: mid-range and casual table-service restaurants (Q-02), not fast food or fine dining. The permission model also accommodates different duty sets without changing initial scope.

Target audience: mobile customers on supported modern mobile devices (NFR-007, AC-003) and restaurant staff using staff-facing management and notification workflows. Q-45 records Android/iOS and latest two major Chrome/Safari/Firefox/Edge; exact versions/device test matrix pending.

Tabiora must support multiple restaurants as separate business entities (AC-004), and staff access must be authenticated, authorized, and scoped to the staff member’s authorized restaurant (NFR-006, P-STAFF).

## A.5 Scope

Q-12/Q-13 define release allocation independently of MoSCoW priority.

| Release | Scope |
| --- | --- |
| R1 | Discovery, filters, menus, floor plan, availability, booking/confirmation/cancellation, unpaid pre-orders, basic notifications, restaurant handoff and scoped staff operations |
| R2 | Online prepayment, bill payment, waiter assistance and eligible financial operations |

FR-015–FR-026 are unallocated Should/Could enhancements; FR-027 is excluded. See the [canonical catalogue](Requirements.md), [release and lifecycle rules](functional-requirements.md) and [use cases](use-cases.md).

## A.6 Out of scope

- Customer blacklist management by restaurant staff (FR-027).
- Warehouse/inventory management, payroll, kitchen scheduling, or other restaurant ERP functions not listed in the FR registry.
- Unapproved legacy details: loyalty points, generic login APIs, tax/discount algorithms, food-refusal and refund operations (D-13).
- International rollout or country-specific expansion; China is only an example in a future expansion assessment.
- A finished implementation, final technology stack, deployment topology, or vendor selection.
- Claims that planning estimates are achieved demand or verified capacity.
- Automatic fulfilment or automatic rebooking when a late payment success arrives for a cancelled, expired, or ineligible order/visit.

## A.7 Geography, scale, and workload

Q-03–Q-11 record Kazan, approximately 10 partner restaurants, 1,000 registered customers, 30 concurrent customers and 10 staff, approximately 100 reservation requests and 100 pre-orders/day, peak demand 3× average hourly demand, six-month commercial MVP horizon and estimated RUB 8 million budget. The academic schedule is distinct. Synthetic P-SCALE stress cases are not demand forecasts.

Recorded targets: NFR-001 5 s result/pending; NFR-002 3 s manager endpoint receipt; NFR-009 5 s displayed search; NFR-010 3 s essential menu; NFR-003 ≥99.5% monthly excluding announced planned maintenance. Exact normal conditions, percentiles and partner evidence remain open. Q-45 specifies browser scope.

## A.8 Assumptions and constraints

### Approved invariants (from NFR/AC text)

See [functional and quality requirements](Requirements.md) and [architectural constraints](architectural-constraints.md). Q-20 selects a shared POS/designated booking authority; NFR-004 requires no overlap. AC-001/005 require restaurant integration and information exchange; AC-002/006 recommend external card processing and isolated integration ports. NFR-003 defines a 24/7 operating window excluding scheduled maintenance, not 100% uptime.

### Proposed, not approved

P-BOOK, P-PAY, P-INTEGRATION, P-CALL and P-STAFF specify proposed lifecycle and permission models; P-SCALE distinguishes recorded pilot estimates from synthetic stress cases. FR-020/021 are optional changes with a recorded two-hour rule; paid adjustments remain open. FR-024–026 remain Could Have. See [decisions and proposals](open-questions.md).

### Open inputs (not to be invented)

The [elicitation register](Requirements%20Elicitation.md) preserves all 56 answered entries for Q-01–48, including split IDs and intended respondent roles. Mock records remain explicitly simulated and do not establish stakeholder approval.

## A.9 Remaining design and verification dependencies

The [decision register](open-questions.md) maps D-01–D-13 to elicitation, selected policies and remaining dependencies. Key gates are booking authority (D-02), visit/change policy (D-03), payment/refund and bill contracts (D-04/05), handoff (D-06), service calls (D-07), verification conditions (D-08), optional features/privacy (D-09/12), content ownership (D-10) and staff permissions (D-11). D-13 retains explicit exclusions.
