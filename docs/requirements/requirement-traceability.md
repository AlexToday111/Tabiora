# Requirement-level traceability

All checks are planned. R1 and R2 follow Q-12/Q-13. Unallocated enhancements retain their product priority. Cross-cutting checks apply when each affected feature ships. [Canonical requirements and priorities](Requirements.md) · [Sources and decisions](open-questions.md) · [Test specifications](../development/implementation-testing.md) · [ASR and risk crosswalk](ASR-Traceability%20Matrix.md).

| ID and source | Release | Design | Observable outcome and planned verification |
| --- | --- | --- | --- |
| FR-001 / S-02 | R1 | UC-01, Discovery | Matching records; empty distinct from error. TC-DISC-01 |
| FR-002 / S-02, D-01 | R1 | UC-01, Discovery | All matches satisfy filters; invalid range rejected. TC-DISC-01 |
| FR-003 / S-02, D-10 | R1 | UC-01, Discovery | Correct restaurant; missing/stale record marked. TC-DISC-02 |
| FR-004 / S-02, F-01 | R1 | UC-01/02, BookingAuthority, ADR-001 | Correct floor plan; unavailable preview never confirms. TC-DISC-02 |
| FR-005 / S-02, F-01/02 | R1 | UC-02, ADR-001 | Automatic/manual confirmation, explicit pending, conflict/invalid/outage distinct; no duplicate. TC-BOOK-01–03/05/07. Policy-eligible cancellation and basic updates: TC-CANCEL-01, TC-NOTIFY-01. |
| FR-006 / S-02, D-10 | R1 | UC-01/03, Discovery | Menu for selected restaurant; missing data marked. TC-DISC-02. R1 essential text under degraded connectivity: TC-TEXT-01. |
| FR-007 / S-02, F-02 | R1 | UC-03, Order | Owned booking, correct quantities/ready time; eligible unpaid acceptance without Payment; expired checkout restart. TC-ORDER-01/02, TC-PAY-07 |
| FR-008 / S-02, F-03 | R2 | UC-03, ADR-002 | Verified success, rejection/UNKNOWN, late review, deduplication and eligible separate refunds. TC-PAY-01–07, TC-REFUND-01–02. Late rejection versus success: TC-LATE-01. |
| FR-009 / S-02, F-03 | R1 | UC-02/03, POSIntegration, ADR-002 | Agreed receipt; failed handoff independent of booking/payment. TC-POS-01/02 |
| FR-010 / S-02, D-07 | R2 | UC-04, WaiterCall | Valid visit creates call; invalid token rejected; receipt distinct. TC-CALL-01/02/04 |
| FR-011 / S-02, D-05 | R2 | UC-06, PaymentProviderPort, POS | Correct bill/version; unknown/stale bill not marked paid; no double settlement. TC-BILL-01 |
| FR-012 / S-02, F-04 | R1 | UC-05, Access Control | Manager sees and manages scoped bookings; stale/foreign action rejected. TC-STAFF-01, TC-AUTH-01 |
| FR-013 / S-02, F-04 | R1 | UC-05, Access Control | Scoped pre-orders; forbidden change denied. TC-STAFF-01, TC-AUTH-01. Ready notification and scoped transaction download: TC-NOTIFY-01, TC-REPORT-01. |
| FR-014 / S-02, F-04 | R2 | UC-04, StaffNotifier | Receipt recorded; failure explicit; acknowledgement separate. TC-CALL-01–04 |
| FR-015 / S-02, D-09 | Unallocated | UC-08, Discovery | Current occupied/available ratio and timestamp; missing data marked. TC-LATER-01 |
| FR-016 / S-02, D-12 | Unallocated | UC-08, Discovery | Menu level matches network; text fallback. TC-LATER-02 |
| FR-017 / S-02, D-09 | Unallocated | UC-08, Customer activity | Opt-in events tied to correct customer; expired/opt-out excluded. TC-LATER-03 |
| FR-018 / S-02, D-09 | Unallocated | UC-08, Preference profile | Correct profile from retained events; empty history explicit. TC-LATER-04 |
| FR-019 / S-02, D-09 | Unallocated | UC-08, Recommendation | Uses correct profile; no invented preference on empty history. TC-LATER-05 |
| FR-020 / S-02, D-03 | Unallocated | UC-07, BookingAuthority, ADR-001 | Late changes require approval; conflict or rejection retains original. TC-BOOK-04/06, TC-LATER-06 |
| FR-021 / S-02, D-03/04 | Unallocated | UC-07, Order, ADR-002 | Change eligible items before preparation; late change needs approval; paid adjustments remain open. TC-LATER-07 |
| FR-022 / S-02, D-09 | Unallocated | UC-08, Discovery | Weekday average from comparable buckets; no data marked. TC-LATER-08 |
| FR-023 / S-02, D-09 | Unallocated | UC-08, Recommendation | Selected advice is available and relevant to dishes; no advice if unsupported. TC-LATER-09 |
| FR-024 / S-02, D-09 | Unallocated | UC-08, Order/POS | Additional dishes linked to active visit and existing bill; track staff confirmation and status. TC-LATER-10 |
| FR-025 / S-02, D-09 | Unallocated | UC-08, Preferences | Add/remove and retrieve owned favorites; foreign access denied. TC-LATER-11 |
| FR-026 / S-02, D-09 | Unallocated | UC-08, Feedback | Post-visit 1–5 star rating, optional review and moderation. TC-LATER-12 |
| FR-027 / S-02, D-13 | Excluded | UC-05, staff boundary | No blacklist management in MVP. TC-SCOPE-01 |
| NFR-001 / S-03, D-08 | Apply with feature | BookingAuthority, ADR-001 | Result or explicit pending ≤5 s; TC-NFR-01 |
| NFR-002 / S-03, D-07/08 | Apply with feature | StaffNotifier | Manager endpoint receipt ≤3 s; TC-NFR-01, TC-CALL-04 |
| NFR-003 / S-03, D-08 | Apply with feature | Physical/operational view | ≥99.5% monthly excluding announced planned maintenance; TC-NFR-02 |
| NFR-004 / S-03, F-01 | Apply with feature | ADR-001, BookingAuthority | Zero overlapping confirmations. TC-BOOK-01/04/05/06 |
| NFR-005 / S-03 | Apply with feature | PaymentProviderPort, TLS | TLS 1.2+, no sensitive plaintext. TC-NFR-03 |
| NFR-006 / S-03, F-04 | Apply with feature | Access Control | Zero unauthorized exposure/mutation; explicit permissions; public availability only. TC-AUTH-01/02, TC-CALL-03 |
| NFR-007 / S-03, D-08 | Apply with feature | Customer App | All MVP journeys on mobile matrix. TC-NFR-04 |
| NFR-008 / S-03 | Apply with feature | Payment/Booking/outbox | 100% scripted critical events correlated; no secrets. TC-NFR-03 |
| NFR-009 / S-03, D-08 | Apply with feature | Discovery | Displayed search ≤5 s. TC-NFR-01 |
| NFR-010 / S-03, D-08 | Apply with feature | Discovery | Essential usable menu ≤3 s. TC-NFR-01 |
| NFR-011 / S-03 | Apply with feature | Modular backend, AC-004/006 | Onboard without core changes. TC-NFR-05 |
| NFR-012 / S-03, D-12 | Apply with feature | Discovery, UC-08 | Text/prices usable under degraded network. TC-NFR-05 (later) |
| AC-001 / S-04 | Apply with feature | POSIntegration | Adapter contract verified. TC-CONTRACT-01 |
| AC-002 / S-04 | Apply with feature | PaymentProviderPort, ADR-002 | External card processing, no raw card storage. TC-NFR-03/TC-CONTRACT-01 |
| AC-003 / S-04 | Apply with feature | Customer App | Smartphone journeys. TC-NFR-04 |
| AC-004 / S-04 | Apply with feature | Memberships, tenant boundaries | No cross-restaurant access. TC-AUTH-01 |
| AC-005 / S-04 | Apply with feature | BookingAuthority, POSIntegration | Booking/order/availability exchange. TC-CONTRACT-01, TC-POS-01/02 |
| AC-006 / S-04 | Apply with feature | Ports/adapters | Contract and module review, core independent. TC-CONTRACT-01, TC-NFR-05 |

## Elicitation coverage

Each row points from a verbatim answer in the [register](Requirements%20Elicitation.md) to the responsible decision and specification. Context refers to [project context](Context.md). The decision register preserves implementation caveats.

| Source | Question | Decision | Specification |
| --- | --- | --- | --- |
| Q-01 | Which customer problem should the first release solve first, expressed as an outcome rather than a feature? | D-01 | FR-005/007 |
| Q-02 | Which types of table-service restaurant should the first release serve? | D-01 | Context §A.4 |
| Q-03 | Which geographical area should the first release cover? | D-01 | Context §A.4 |
| Q-04 | How many restaurants are expected at launch? | D-01 | D-01 |
| Q-05 | How many customers are expected to use the first release? | D-01 | D-01 |
| Q-06 | How many customers and staff are expected to use the system at the same time? | D-08 | D-08 |
| Q-07 | How many reservation requests are expected per day? | D-08 | D-08 |
| Q-08 | How many pre-orders are expected per day? | D-08 | D-08 |
| Q-09 | What demand is expected during the busiest periods? | D-08 | D-08 |
| Q-10 | When should the first version launch? | D-01 | D-01 |
| Q-11 | What budget is available? | D-01 | D-01 |
| Q-12 | How should functionality be introduced over successive releases? | D-01 | FR-005/007/008/010/011 |
| Q-13 | Which recorded capabilities are essential for the first usable release? | D-01 | FR-001 through FR-007, FR-009 and FR-013; TC-NOTIFY-01 |
| Q-14 | Which restaurant filters do customers need for the first release, beyond dish, price, and distance? | D-01 | FR-002 |
| Q-15a | Which restaurant-side reservation operations should Tabiora support? | D-02 | FR-012/013, AC-005 |
| Q-15b | Which restaurant-side pre-order operations should Tabiora support? | D-02 | FR-013, AC-005; TC-STAFF-01 and TC-NOTIFY-01 (R1); eligible refunds in R2 |
| Q-15c | Which restaurant-side table-availability operations should Tabiora support? | D-02 | FR-012/013, AC-005 |
| Q-16 | Which existing restaurant systems must Tabiora connect to? | D-02 | AC-001/005/006 |
| Q-17 | Which staff tasks require management access, and from which devices or contexts? | D-02 | FR-012/013, NFR-006; TC-AUTH-01 and TC-REPORT-01 |
| Q-18 | What accounting functionality, if any, is expected from Tabiora? | D-02 | FR-013 (R1 records and export), FR-008/011 (R2 financial initiation); TC-REPORT-01 |
| Q-19a | Which payment methods must be supported for prepayment? | D-04 | FR-008/011, ADR-002 |
| Q-19b | Which payment methods must be supported for bill payment? | D-04 | FR-008/011, ADR-002 |
| Q-19c | Which payment-related services are expected beyond initiation, such as verification or reconciliation? | D-04 | FR-008/011, ADR-002 |
| Q-20 | What authoritative coordination mechanism must ensure that all booking channels cannot create overlapping confirmed bookings for one table? | D-02 | FR-004/005, ADR-001 |
| Q-21 | Who maintains restaurant, menu, price, and floor-plan information? | D-10 | FR-003/006 |
| Q-22 | Which system provides the restaurant bill amount, and who owns bill adjustments? | D-05 | FR-011 |
| Q-23 | How should staff handle confirmed information that has not reached the restaurant? | D-06 | FR-009 |
| Q-24 | Which details of a confirmed reservation may a customer change? | D-03 | FR-020 |
| Q-25 | Until when may a customer change a reservation? | D-03 | FR-020 |
| Q-26 | Which details of a confirmed pre-order may a customer change? | D-03 | FR-021 |
| Q-27 | Until when may a customer change a pre-order? | D-03 | FR-021 |
| Q-28 | When may a customer cancel a visit? | D-03 | FR-005; TC-CANCEL-01 |
| Q-29 | How long should an unfinished pre-order remain available for checkout? | D-04 | FR-007/008 |
| Q-30 | What should happen to the table reservation when a customer cancels an unpaid pre-order? | D-03 | FR-005/007 |
| Q-31 | How should a received payment be handled after the visit or order is no longer valid? | D-04 | FR-008, ADR-002 |
| Q-32 | Under what circumstances should a payment be refunded? | D-04 | FR-008/011, ADR-002 |
| Q-33a | Which reservation actions may a MANAGER perform? | D-11 | FR-012, NFR-006; TC-AUTH-01, TC-CANCEL-01 |
| Q-33b | Which pre-order actions may a MANAGER perform? | D-11 | FR-013, NFR-006; TC-STAFF-01, TC-REFUND-01 |
| Q-33c | Which menu, table-availability, and waiter-call actions require explicit authorization? | D-11 | FR-004/010/012/014, NFR-006; TC-AUTH-02, TC-CALL-03 |
| Q-34 | Which staff members should receive a customer waiter call for a given restaurant/service context? | D-07 | FR-014 |
| Q-35 | What should happen when no staff member responds to a waiter call? | D-07 | FR-014 |
| Q-36 | What evidence is acceptable to confirm that a customer is on premises for a waiter call or bill payment? | D-07 | FR-010/011 |
| Q-37a | How should favorites work if this capability is selected? | D-09 | FR-025/026 |
| Q-37b | How should feedback/ratings work if this capability is selected? | D-09 | FR-025/026 |
| Q-38 | How should additional in-restaurant orders be handled if this capability is selected? | D-09 | FR-024 |
| Q-39 | How long may a customer wait for a reservation result? | D-08 | NFR-001 |
| Q-40 | How long may a customer wait for search results? | D-08 | NFR-009 |
| Q-41 | How long may a customer wait for a usable menu? | D-08 | NFR-010 |
| Q-42 | How quickly should staff receive a waiter-call notification? | D-08 | NFR-002 |
| Q-43 | How much unexpected service interruption is acceptable? | D-08 | NFR-003 |
| Q-44 | When may scheduled maintenance interrupt service? | D-08 | NFR-003 |
| Q-45a | Which mobile platforms must be supported? | D-08 | NFR-007, AC-003 |
| Q-45b | Which browser versions must be supported? | D-08 | NFR-007, AC-003 |
| Q-46 | What menu content should remain usable on a slow connection? | D-12 | FR-006 (R1 essential text), FR-016 (optional media), NFR-012; TC-TEXT-01 |
| Q-47 | How long should customer activity and preference information be retained, and who may access it? | D-09 | FR-017/018 |
| Q-48 | Who should investigate a payment whose outcome is still unknown? | D-04 | FR-008, ADR-002 |
