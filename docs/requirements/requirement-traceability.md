# Requirement-level traceability

All checks are planned. R1 and R2 follow Q-12/Q-13. Unallocated enhancements retain their product priority. Cross-cutting checks apply when each affected feature ships. [Canonical requirements and priorities](Requirements.md) · [Sources and decisions](open-questions.md) · [Test specifications](../development/implementation-testing.md) · [ASR and risk crosswalk](ASR-Traceability%20Matrix.md).

| ID and source | Release | Design | Observable outcome and planned verification |
| --- | --- | --- | --- |
| FR-001 / S-02 | R1 | UC-01, Discovery | Matching records; empty distinct from error. TC-DISC-01 |
| FR-002 / S-02, D-01 | R1 | UC-01, Discovery | All matches satisfy filters; invalid range rejected. TC-DISC-01 |
| FR-003 / S-02, D-10 | R1 | UC-01, Discovery | Correct restaurant; missing/stale record marked. TC-DISC-02 |
| FR-004 / S-02, F-01 | R1 | UC-01/02, BookingAuthority, ADR-001 | Correct floor plan; unavailable preview never confirms. TC-DISC-02 |
| FR-005 / S-02, F-01/02 | R1 | UC-02, ADR-001 | Automatic/manual confirmation, explicit pending, conflict/invalid/outage distinct; no duplicate. TC-BOOK-01–03/05/07 |
| FR-006 / S-02, D-10 | R1 | UC-01/03, Discovery | Menu for selected restaurant; missing data marked. TC-DISC-02 |
| FR-007 / S-02, F-02 | R1 | UC-03, Order | Owned booking, correct quantities/ready time; eligible unpaid acceptance without Payment; expired checkout restart. TC-ORDER-01/02, TC-PAY-07 |
| FR-008 / S-02, F-03 | R2 | UC-03, ADR-002 | Verified success, rejection/UNKNOWN, late review, deduplication and eligible separate refunds. TC-PAY-01–07, TC-REFUND-01–02 |
| FR-009 / S-02, F-03 | R1 | UC-02/03, POSIntegration, ADR-002 | Agreed receipt; failed handoff independent of booking/payment. TC-POS-01/02 |
| FR-010 / S-02, D-07 | R2 | UC-04, WaiterCall | Valid visit creates call; invalid token rejected; receipt distinct. TC-CALL-01/02/04 |
| FR-011 / S-02, D-05 | R2 | UC-06, PaymentProviderPort, POS | Correct bill/version; unknown/stale bill not marked paid; no double settlement. TC-BILL-01 |
| FR-012 / S-02, F-04 | R1 | UC-05, Access Control | Manager sees and manages scoped bookings; stale/foreign action rejected. TC-STAFF-01, TC-AUTH-01 |
| FR-013 / S-02, F-04 | R1 | UC-05, Access Control | Scoped pre-orders; forbidden change denied. TC-STAFF-01, TC-AUTH-01 |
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
