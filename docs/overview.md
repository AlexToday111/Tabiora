# Project Overview

**Design stage.** Tabiora, formerly DineFlow, is the Restaurant Service System described in the course materials.

## Problem and product goals

Customers need to find a restaurant, reserve a table, and plan dishes before arrival. During the visit, they need to reach staff and settle the bill. Tabiora uses a smartphone-accessible interface to coordinate these tasks with restaurant staff. Staff need a consistent view of reservations, pre-orders, and calls. Tabiora can relay a requested ready time. Any guarantee depends on the restaurant agreement.

## Roles and responsibilities

| Role | Goal | Recorded scope | Proposed allocation requiring validation |
| --- | --- | --- | --- |
| Customer | Plan a visit and obtain service | Search/filter restaurants, view information, floor plans and menus, book, pre-order, prepay, call a waiter, and pay the bill | Ownership checks for access to personal bookings/orders; identity mechanism TBD |
| Waiter | Respond to in-restaurant requests | Receive waiter-call notifications as restaurant staff (FR-014) | Acknowledge and resolve assigned calls; read relevant pre-orders for the assigned restaurant |
| Manager | Coordinate restaurant operations | Restaurant staff collectively manage reservations and pre-orders (FR-012–FR-013) | Manage restaurant-scoped reservations, pre-orders, and availability; edit non-POS-owned menu information, initiate eligible refunds, receive initial waiter calls; explicit Permission required |

P-STAFF proposes restaurant-specific Waiter and Manager roles. NFR-006 requires authorization for management. See the [permission matrix](requirements/functional-requirements.md#proposed-staff-permissions) for dual roles and access boundaries.

## Main business workflows

Customers discover a restaurant and book a table, then may pre-order and prepay. During a visit they can call a waiter or settle the separate restaurant bill. Current occupancy and personalization are Should Have. Average occupancy, dish advice, additional orders, favorites, and ratings are Could Have. [Use cases](requirements/use-cases.md)

## Product boundaries

Tabiora coordinates digital bookings, orders, payments, and calls. The restaurant handles seating, preparation, and service. Procurement, payroll, kitchen scheduling, and guarantees of dish acceptance are outside the current specification.

The Payment Provider and Restaurant/POS are external collaborators. AC-001 and AC-005 govern restaurant integration. AC-002 recommends external card processing. Authority, bill ownership, cancellation and refund answers recorded; no-show, food refusal and exact integration/policy details remain in the [decision register](requirements/open-questions.md).

## Release scope and project scale

Q-12/Q-13 phased delivery: release 1 discovery, filtering, menus, availability, reservation/confirmation/cancellation, dish pre-ordering and basic notifications; release 2 online prepayments, digital bill payments and waiter assistance. Must Have remains product priority, not a claim all Must Have features ship in release 1. Prototype simulations leave priorities intact. Should Have and Could Have features remain later candidates, and FR-027 blacklist management is excluded initially. [Functional requirements](requirements/functional-requirements.md)

## Target businesses and planning scale

The proposed audience is independent table-service restaurants and table-service branches of small chains. Reservations, pre-orders, and waiter calls drive that choice. Each restaurant is a separate business context (AC-004). Counter-service workflows are a possible future adaptation. Chain-wide administration remains unspecified.

**P-SCALE uses recorded stakeholder planning estimates (Q-02–Q-09).** Synthetic stress cases remain separate assumptions. Q-10/Q-11 record six-month MVP horizon after approval and estimated RUB 8,000,000 budget.

| Dimension | Recorded estimate or synthetic assumption | Validation needed |
| --- | --- | --- |
| Geography | Kazan, Russia | Initial service area and restaurant operating times |
| Businesses | Approximately 10 mid-range/casual table-service partners; exclude fast food and fine dining initially | Restaurant count, grouping, and onboarding variation |
| Tables | Synthetic example: 30 tables per restaurant, about 300 total (not stakeholder estimate) | Real floor plans, capacities, and turnover |
| Customer population | Approximately 1,000 registered customers | Active-customer and retention estimates |
| Concurrent use | Approximately 30 concurrent customers and 10 concurrent staff across platform | Session activity, device/connectivity mix, and peak pattern |
| Daily volume | Approximately 100 reservation requests and 100 pre-orders per day | Accepted/rejected mix, cancellations, and per-restaurant distribution |
| Peak write workload | Recorded peak: up to 3× average hourly demand; separate synthetic burst: 2 reservation requests/s and 2 pre-order creations/s | Burst duration and mix; proposed test burst is one minute, not a sustained-demand estimate |

Treat sessions, daily volume, and peak rates as separate workload dimensions. Test same-table contention independently of aggregate traffic. Search, menu, payment, and call rates remain TBD.

International expansion remains a future scenario. The [expansion assessment](architecture/README.md#geographical-expansion-assessment) covers software constraints, including China as an instructor example.
