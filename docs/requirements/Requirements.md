# FR / NFR / AC Prioritised Register

This catalogue defines requirement IDs, product priorities and acceptance. The [release and verification crosswalk](requirement-traceability.md) identifies R1, R2, unallocated enhancements and exclusions. See the [elicitation register](Requirements%20Elicitation.md) for verbatim business answers.

Status legend:

- **Agreed baseline** — requirement and observable acceptance check exist; no blocking open decision for the baseline behaviour.
- **Partial** — baseline behaviour is agreed, but specific parameters or policies remain TBD (see referenced D-/Q-IDs).
- **Proposed** — behaviour rests on a P-* proposal not yet approved.
- **Excluded** — explicitly out of the initial release.

## Table 1 — Functional Requirements (FR)

### Must Have

| ID | Requirement | MoSCoW | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| FR-001 | Customers can search for restaurants. | Must | Entry point to discovery; core customer journey. | Search returns matching records, an empty result, or explicit failure; empty vs failed is distinguishable. **Agreed baseline.** |
| FR-002 | Customers can filter restaurants by dishes, price, distance, and other supported parameters. | Must | Users choose restaurants by practical constraints and intended dishes. | All displayed matches satisfy selected dish, price, distance, cuisine, dietary options, rating, opening hours and requested date/time availability filters (Q-14). Units and combination semantics TBD. **Recorded / design details partial.** |
| FR-003 | Customers can view restaurant information. | Must | Needed to decide whether to book. | Display selected restaurant information. Managers maintain non-POS-owned information; POS-owned menu/prices are synchronized (Q-21). Mandatory display fields TBD. **Recorded / design details partial.** |
| FR-004 | System displays a restaurant floor plan with table locations and availability. | Must | Supports table selection; reduces uncertainty about availability. | Anonymous users may view floor plan and table availability for a selected interval, not individual reservation records (Q-33c project clarification). Stale or unavailable data must not be presented as confirmed availability. **Recorded / design details partial.** |
| FR-005 | Customers can select and book a table for a specific date and time. | Must | Core visit workflow. | Authenticated customer submits restaurant, table, time interval and party size. Automatic POS or manual manager confirmation uses one authoritative POS/designated reservation system (Q-15a/Q-20). Distinguish pending, confirmed, rejected, invalid and conflict outcomes. At most one overlapping booking confirms. **Recorded / design details partial.** Q-28: before arrival, show applicable terms and accept policy-eligible cancellation of the owned reservation. Release only after authority confirmation; send the customer the confirmed or cancelled status (Q-13). |
| FR-006 | Customers can view the restaurant menu. | Must | Needed for pre-order and discovery. | Show selected restaurant menu and distinguish unavailable data/dishes. Synchronize POS-owned menu/prices; managers maintain non-POS-owned information (Q-21). **Recorded / design details partial.** R1 must display names, descriptions, prices, ingredients, allergens and dietary labels when media cannot load (Q-46). |
| FR-007 | Customers can select dishes and create a pre-order for a specific time. | Must | Reduces ordering delays and supports kitchen preparation. | Authenticated customer creates a pre-order with selected dishes, quantities and ready time. Display matches selection. Release 1 allows eligible accepted orders without online payment (Q-12/Q-13); no Payment is fabricated. One pre-order per reservation remains a P-PAY proposal. **Recorded / design details partial.** |
| FR-008 | Customers can prepay an order using a bank card or supported payment system. | Must | Reduces payment friction before the visit. | Initiate supported prepayment and display verified/pending outcome (Q-19a/c). Card/wallet availability depends on provider. Reconcile unknown attempts before another charge (Q-48). Apply eligible refunds according to Q-31/Q-32 without overwriting original payment success. **Recorded / design details partial.** |
| FR-009 | System sends confirmed reservations and pre-orders to the restaurant. | Must | Restaurant must receive confirmed information to prepare. | Confirmed data reaches intended restaurant; failed handoff is separately flagged for staff verification, manual synchronization/acknowledgement and affected customer updates (Q-23). Transport and retry limits TBD. **Recorded / design details partial.** |
| FR-010 | Customers inside the restaurant can call a waiter using their phone. | Must | Removes difficulty of contacting staff. | Create a call only for a verified active visit: restaurant/table QR code or staff manual verification (Q-36). Distinguish routing acceptance, delivery and acknowledgement. **Recorded / design details partial.** |
| FR-011 | Customers can pay the restaurant bill using their phone. | Must | Reduces checkout delay. | Display synchronized POS bill; initiate supported payment only for verified active visit (Q-19b/Q-22/Q-36) and current bill reference/version/amount. Reject stale bills; verified payment and POS settlement acknowledgement are distinct. Managers approve adjustments; Tabiora does not independently modify POS bill. Split payments and reconciliation contract TBD. **Recorded / design details partial.** |
| FR-012 | Restaurant staff can view and manage incoming reservations. | Must | Restaurants must coordinate incoming guests. | Authorized staff view, confirm/reject, modify, reassign or cancel reservations and manage permitted availability/occupancy actions (Q-15a/c/Q-33a). Check active restaurant membership and explicit Permission. Overrides cannot bypass atomic overlap invariant. **Recorded / design details partial.** |
| FR-013 | Restaurant staff can view and manage customer pre-orders. | Must | Supports preparation and coordination. | Authorized staff view/confirm pre-orders, report unavailable dishes, track preparation/readiness and perform permitted modification/cancellation and refund actions (Q-15b/Q-33b). Paid adjustments and exact preparation states TBD. **Recorded / design details partial.** Q-13/Q-15b: notify the customer when the restaurant marks the order ready. R1 order management does not initiate a refund. In R2, require an eligible verified payment, policy and the relevant grant. Q-17/Q-18: allow authorized scoped download of available transaction records, order totals, payment references and actual refunds. R1 reports existing records; financial initiation belongs to R2. Export format and report-grant mapping remain open. |
| FR-014 | Restaurant staff receive waiter-call notifications. | Must | Without notification, FR-010 provides no service outcome. | Notify manager first; re-notify manager if unanswered (Q-34/Q-35). Keep pending call visible and update customer when accepted. Distinguish dispatch, receipt and human acknowledgement; NFR-002 delivery target applies. **Recorded / design details partial.** |

### Should Have

| ID | Requirement | MoSCoW | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| FR-015 | System displays current restaurant occupancy. | Should | Helps customers judge whether to visit; supports load awareness. | Occupancy displayed for selected restaurant with defined observation time. Formula and authoritative data TBD (D-09). **Partial.** |
| FR-016 | Multimedia menu content with detail level adapted to connection speed. | Should | Improves menu quality without excluding slow connections. | Essential menu text, prices, ingredients, allergens and dietary labels remain available on slow connections; progressive compressed images and optional multimedia with simplified text fallback (Q-46). Thresholds TBD. **Recorded / design details partial.** |
| FR-017 | System records relevant customer actions and order history. | Should | Basis for profiles, recommendations, and support. | Record relevant activity and history for correct customer; retain only as necessary for business purposes/legal obligations; access restricted to authorized managers (Q-47). Event list and retention schedule TBD. **Recorded / design details partial.** |
| FR-018 | System creates a customer preference profile based on recorded activity. | Should | Enables personalization. | Profile reflects intended customer's activity; retain until consent withdrawal/deletion request subject to legal obligations (Q-47). Consent mechanism and empty-history behavior TBD. **Recorded / design details partial.** |
| FR-019 | System recommends restaurants and dishes based on customer preferences. | Should | Adds discovery value. | Recommendations identify restaurants/dishes and use intended customer’s preferences. Evaluation criteria and fallback without profile TBD; quality not established by a class diagram (D-09). **Partial.** |
| FR-020 | Customers can modify an existing table reservation before a defined deadline. | Should | Reduces no-shows and manual calls. | Permit date/time, party size and special-request changes subject to availability; changing restaurant requires cancellation/new booking (Q-24). At least two hours before original arrival, eligible changes may commit through authority; later changes require restaurant approval (Q-25). Preserve original on conflict/rejection. **Recorded / design details partial.** |
| FR-021 | Customers can modify a pre-order before a defined deadline. | Should | Accommodates last-minute changes. | Permit dish, quantity and dietary-request changes while preparation has not started and items are available (Q-26). Less than two hours before arrival requires staff approval (Q-27). Paid amount adjustments TBD. **Recorded / design details partial.** |

### Could Have

| ID | Requirement | MoSCoW | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| FR-022 | System could display average restaurant occupancy for the selected day of the week. | Could | Helps customer planning beyond current occupancy. | Average occupancy corresponds to selected weekday and an agreed sampling period/formula; these remain TBD (D-09). **Partial.** |
| FR-023 | System could provide customers with advice when choosing dishes. | Could | Improves selection experience. | Advice presented during dish selection if capability selected. Advice source and validation criteria TBD (D-09). **Partial.** |
| FR-024 | Customers could order additional dishes through the application while seated in the restaurant. | Could | Extends in-visit experience. | If selected, additional dishes during active visit are sent to staff for confirmation/preparation; status visible and charges added to existing bill (Q-38). Could Have retained. **Recorded / design details partial.** |
| FR-025 | Customers can save restaurant or dish favorites. | Could | Supports repeat visits. | Q-37a: add, view and remove favorites at any time. Associate them with the customer account and synchronize across devices. Storage and synchronization mechanism remain open (D-09). **Recorded / design details partial.** |
| FR-026 | Customers could like, dislike, or rate restaurants and dishes. | Could | Feedback channel. | If selected, post-visit ratings use 1–5 stars with optional review; restaurant responses and moderation (Q-37b). Moderation policy TBD. **Recorded / design details partial.** |

### Won't Have

| ID | Requirement | MoSCoW | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| FR-027 | Customer blacklist management by restaurant staff. | Won't (initial release) | Excluded from initial release; no initial-release blacklist design is required. | Initial-release staff interface and permissions provide no customer blacklist management. **Excluded.** |

## Table 2 — Non-Functional Requirements (NFR)

### Must Have

| ID | Requirement | MoSCoW | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| NFR-001 | Table reservation request processed within agreed maximum response time. | Must | A slow or ambiguous booking result directly harms the visit workflow. | At most 5 seconds to result or explicit pending status under normal operating conditions (Q-39). Measure valid request at Tabiora boundary through customer-visible result/pending; report final confirmation latency separately. Percentile, normal workload/network, pending-resolution deadline TBD. **Target recorded.** |
| NFR-002 | Waiter-call notification delivered to restaurant staff within agreed maximum time. | Must | Waiter call is only useful if staff receive it promptly. | At most 3 seconds to responsible staff receipt under normal operating conditions (Q-42). Measure call creation to manager endpoint receipt; distinguish dispatch, receipt and human acknowledgement; measure retries separately. Endpoint, percentile, normal conditions, offline/retry policy TBD. **Target recorded.** |
| NFR-003 | Booking and payment functionality available 24/7 except scheduled maintenance. | Must | Customers plan outside business hours; payment cannot be silently unavailable. | At least 99.5% monthly availability excluding announced planned maintenance (Q-43); 24/7 otherwise. Report successful service time over monthly window excluding announced maintenance; record unexpected/provider outages. UNKNOWN is not success. Probe cadence, provider-outage attribution, maximum maintenance allowance TBD. **Target recorded.** |
| NFR-004 | Prevent double booking of the same table for overlapping intervals. | Must | Booking integrity; basis of customer trust. | At most one overlapping confirmed booking per table across all channels and both modes. Q-20 POS/designated authority; atomic change preserves original on failure. Integration and buffer policy TBD. **Recorded / partial.** |
| NFR-005 | Sensitive customer and payment-related information transmitted over encrypted connections. | Must | Protect personal and payment data in transit. | Inspect customer, staff, provider, and restaurant data paths for encrypted transport; reject insecure access carrying sensitive data; logs must not expose card details or credentials. Protocol configuration, certificate lifecycle, sensitive-field inventory, security review criteria TBD. **Partial.** |
| NFR-006 | Restaurant management functionality requires authenticated and authorized access. | Must | Prevents unauthorized management and cross-restaurant access. | Deny unauthorized/cross-restaurant requests without mutation; active membership and explicit Permission. Anonymous availability only. Identity and default grants TBD. **Project policy recorded.** |
| NFR-007 | Customer-facing functionality usable on supported modern mobile devices. | Must | Primary customer channel is a smartphone (AC-003). | Android/iOS modern mobile browsers; latest two major Chrome, Safari, Firefox and Edge (Q-45). Exact device matrix TBD. **Recorded / partial.** |
| NFR-008 | Important booking, order, and payment operations logged. | Must | Auditability and investigation of failed/duplicate/late outcomes. | Correlate booking, pre-order, payment, refund and handoff outcomes; protected actions attributable, duplicate investigation without secrets. Retention and event schema TBD. **Partial.** |

### Should Have

| ID | Requirement | MoSCoW | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| NFR-009 | Restaurant search results returned within agreed target response time. | Should | Search is the discovery entry point; slow search degrades experience. | At most 5 seconds to displayed search results under normal network conditions (Q-40). Measure customer search initiation to displayed results/empty/error; record boundary latency and external lookups separately. Percentile, normal network, dataset, filter mix and workload TBD. **Target recorded.** |
| NFR-010 | Menu content loads within agreed target response time under normal conditions. | Should | Menu is prerequisite for pre-order. | At most 3 seconds to usable essential menu content under normal network conditions (Q-41). Measure customer menu request to usable names, descriptions, prices and allergens; media may load afterward. Percentile, normal network, menu/media sizes and workload TBD. **Target recorded.** |
| NFR-011 | Architecture supports adding new restaurants without redesigning the core system. | Should | AC-004 requires multiple restaurants as separate business entities. | Onboard a second restaurant with distinct staff/menu/table data, including an attempted cross-restaurant operation; identify configuration vs core-code changes. Supported onboarding variation and acceptance boundary TBD. **Partial.** |

### Could Have

| ID | Requirement | MoSCoW | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| NFR-012 | Multimedia menu content could dynamically adapt detail level to user’s connection quality. | Could | Graceful degradation for slow connections. | Q-46 essential text menu accessible; progressive compressed images and optional media; test fallback. Thresholds TBD; FR-016/NFR-012 priorities retained. **Recorded / partial.** |

### Won't Have

No NFRs are excluded from the current release. (Confirmed in the recorded NFR file.)

## Table 3 — Architectural Constraints (AC)

AC wording uses “must” for a constraint and “should” for a recommendation. MoSCoW is mapped as Must = mandatory constraint, Should = recommended constraint; it does not override the FR/NFR priorities.

| ID | Constraint | Strength / MoSCoW-equivalent | Rationale | Acceptance evidence / status |
| --- | --- | --- | --- | --- |
| AC-001 | System must be able to integrate with existing restaurant automation/POS systems where required. | Must | Restaurants already operate POS systems; without integration the platform duplicates work. | Integration capability demonstrated for at least one agreed restaurant-side system. Which systems must be connected TBD (D-02/Q-16). **Partial.** |
| AC-002 | Payment card processing should be delegated to a certified external payment provider; raw card details should not be stored in the application. | Should | Reduces PCI scope and security risk. | No raw card details stored or logged in Tabiora; processing handled by provider. Provider, protocol, and credential design TBD (D-04–D-05/Q-19). **Partial.** |
| AC-003 | Customer-facing functionality must be accessible from smartphones. | Must | Target audience is mobile customers. | Same as NFR-007 verification: core tasks usable on agreed mobile matrix. Device/browser matrix TBD (D-08/Q-45). **Partial.** |
| AC-004 | Architecture must support multiple restaurants as separate business entities. | Must | Tabiora serves restaurants as independent businesses. | Onboard second restaurant and deny cross-restaurant access; active membership with Manager membership and explicit Permission sets. Default grants TBD. **Project design recorded.** |
| AC-005 | System must exchange booking, order, and table-availability information with restaurant-side systems. | Must | Restaurant coordination depends on restaurant-side data exchange. | Agreed data contracts exercised for booking, order, and availability exchange; handoff acknowledgement and recovery TBD (D-02, D-06/Q-23, P-INTEGRATION). **Proposed / Partial.** |
| AC-006 | External integrations should be isolated from the core business logic so different restaurant systems can be supported. | Should | Enables different restaurant systems without rewriting core. | Logical ports (BookingAuthority, POSIntegration, PaymentProviderPort, StaffNotifier) are proposed; no POS/vendor selected. **Proposed.** |

## Notes on P-* proposals

P-BOOK, P-PAY, P-INTEGRATION, P-CALL, P-STAFF, and P-SCALE remain **proposals** in the decision register and do **not** create new Must Have scope. Where a row above is marked **Proposed**, the accepted baseline is the FR/NFR text; the P-* content is only the current shape of the proposed solution and must be confirmed through the D-IDs referenced. P-SCALE is an illustrative planning envelope, not an approved workload. No proposal is approved simply because it appears in this register.
