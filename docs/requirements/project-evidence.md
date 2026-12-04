# Project description and elicitation evidence

## Original project brief · Restosam

Original wording supplied by the project team on 4 December 2026. Tabiora is the team’s project name. The commercial release split is defined by Q-12/Q-13.

> Restosam Are you familiar with long waits, struggling to find a waiter, slow service and poor quality? The system currently under development is designed to resolve these issues. It must allow customers to book a table and order dishes for a specific time, with prepayment by bank card or via a payment system. By the time they arrive at the restaurant, everything will be ready. Bookings can be made using a floor plan showing the layout, table locations, and the current and average occupancy for that day of the week. When selecting dishes for pre-ordering, customers can view a multimedia menu (with varying levels of detail depending on connection speed) and receive advice on choosing dishes. In addition, it is necessary to provide the option to select a restaurant based on the range of dishes they would like to have for dinner or lunch, price, distance and other parameters. Inside the restaurant, customers should be able to call a waiter via their phone and pay the bill. The system tracks and logs the customer’s actions and, based on this, creates a preferences profile and suggests where to go and what to eat tomorrow or later in the week.

[Early team transcription at 690ad20](https://github.com/AlexToday111/Tabiora/blob/690ad20/docs/overview.md).

## Mock records

### MR-01 — Mock requirements meeting — illustrative 29 October 2026, Day 2 of a mid-semester Sprint

| Field | Simulated record |
| --- | --- |
| Duration and roles | 75 minutes; four developers (one acting as Product Owner and Scrum Master and one QA engineer), restaurant manager representative, and customer representative. |
| Goal and source | Refine UC-02/UC-03, FR-005/FR-007–FR-009 and NFR-004 for a floor-plan booking and checkout prototype. |
| Questions asked | Which system owns table availability across walk-ins and online bookings (Q-20/D-02)? When can a visit be cancelled (Q-28/D-03)? How long may an unpaid draft remain (Q-29/D-04)? What confirms restaurant receipt (Q-23/D-06)? |
| Simulated outcome | Team drafts separate CONFLICT, INVALID, and SOURCE_UNAVAILABLE booking examples and a payment-timeout example. No partner or stakeholder answer is claimed. |
| Follow-up and evidence | Owner of D-02/D-03/D-04/D-06 must obtain decisions; the developer responsible for testing drafts concurrent-booking and timeout cases; developers prepare a labelled mock authority/provider interaction. Record the question log and revised acceptance cases before Sprint Review. |

### MR-02 — Mock Sprint Review — illustrative 10 November 2026, Day 10 of the same mid-semester Sprint

| Field | Simulated record |
| --- | --- |
| Duration and roles | 60 minutes; team and available product, restaurant staff, and customer representatives. |
| Demonstration | Walk through restaurant search, table selection and a simulated concurrent booking; show checkout with a provider timeout and a separate restaurant-delivery status. All integrations are explicitly labelled as mocks. |
| Simulated observation | The scripted conflict path shows one CONFIRMED booking and one CONFLICT; the timeout path shows UNKNOWN and no paid confirmation. This describes the intended review script, not an observed test run. |
| Open decisions | Booking authority across all channels (D-02), checkout expiry/review owner (D-04), POS acknowledgement (D-06), and numerical targets (D-08) stay open. No production readiness is inferred. |
| Backlog update | Split the candidate booking item into availability UI, atomic BookingAuthority contract, conflict/error presentation, and concurrency test tasks. Split payment into attempt persistence, verified-result handling, same-reference reconciliation, and timeout/duplicate tests. Product ordering and acceptance remain pending. |

F-01 (MR-01): a common booking authority prevents competing confirmations → FR-004/005, NFR-004, ADR-001. F-02 (MR-01): checkout abandonment must not cancel a reservation → FR-005/007/008, P-BOOK/P-PAY. F-03 (MR-02): provider timeout and POS acknowledgement require distinct outcomes → FR-008/009, NFR-008, ADR-002. F-04 (recorded modelling revision): one Manager type can cover different duties through explicit permissions → FR-012–014, NFR-006, P-STAFF. The findings come from simulated scenarios and recorded design revisions.

These October/November scripts precede the December answers.
