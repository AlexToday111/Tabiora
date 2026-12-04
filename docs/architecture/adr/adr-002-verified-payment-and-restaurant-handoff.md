# ADR-002 Verified Payment and Recoverable Restaurant Handoff

## Status

**Project design selected; integration contracts unverified.** Q-19/Q-29/Q-31/Q-32/Q-48 record checkout, refund eligibility and reconciliation responsibility; Q-22 records POS bill ownership; Q-23 records handoff follow-up. Provider, exact financial policies, retry/settlement and acknowledgement contracts remain release gates. Preserve the compatible mechanisms from Google Docs §2.2 and §6.6–6.8.

## Context / ASR

FR-008 covers prepayment, FR-011 covers bill payment, and FR-009 covers restaurant handoff. NFR-005 and NFR-008 require encrypted transport and operation logging. AC-001/AC-005 govern restaurant integration. AC-002/AC-006 recommend delegated card processing and isolated integrations. Callbacks can be delayed, duplicated, lost, or out of order. Restaurant outages can follow booking or payment confirmation.

## Decision

- **Verified payment.** `PaymentService` initiates, verifies, and queries through `PaymentProviderPort`. Carry a stable attempt reference and use it for provider idempotency where supported. Keep provider references and necessary metadata. Raw card handling stays with the external Payment Provider. Only a verified terminal result can establish `SUCCEEDED` or `FAILED`. A timeout or missing trustworthy terminal result yields `UNKNOWN`. Reconcile that attempt through `PaymentService` before allowing a fresh one. Duplicate or out-of-order results may resume unfinished work but must preserve `SUCCEEDED` and avoid duplicate effects.
- **Pre-order eligibility.** Recheck the quote, order, and reservation at initiation and check current eligibility when applying the result. A late verified success for an ineligible order or visit records `Payment.SUCCEEDED` and routes the `PreOrder` to `REVIEW_REQUIRED`. The booking lifecycle continues independently. There is no automatic rebooking or fulfilment of an ineligible order. Notify manager; after verification initiate an eligible refund automatically where possible (Q-31) or route to authorized review. The designated restaurant payment operations contact investigates UNKNOWN with the provider (Q-48); Tabiora team provides technical reconciliation support. FR-011 and UC-06 retain a separate bill workflow.
- **Restaurant handoff.** Track confirmed reservations and eligible restaurant-confirmed pre-orders through `POSIntegration`. Release 1 supports pre-orders without mandatory online payment (Q-12); never mark them paid. In release 2, if online payment is required, hand off as paid only after verified eligible success. CONFIRMED_UNPAID represents the accepted unpaid order; exact acceptance and cancellation semantics remain a design dependency. Track handoff with independent `PENDING`, `DELIVERED`, and `FAILED` states. A successful send leaves acknowledgement pending. Verify any partner response against the agreed acknowledgement contract before recording `DELIVERED`. Retain the original business reference for recovery. Retain Google Docs §2.2/§6.7 proposal: persist delivery and outbox atomically with the local business change; retry the same business reference/version at 5 s, 30 s, 2 min and 10 min (proposed schedule, not SLA). After exhaustion mark FAILED and escalate to manager; allow staff to verify and manually synchronize/acknowledge with customer updates (Q-23). Reconcile before replay. If POS itself committed booking, handoff must be an idempotent acknowledgement/synchronization, not a second booking creation. `StaffNotifier` receipt and human waiter acknowledgement follow P-CALL separately.

### Checkout and refund contract

Q-29 requires checkout to remain available for 30 minutes from start; release temporary session after expiry and allow eligible restart. The proposed one-order model reopens the same expired draft after validation and starts a fresh window; retain all prior attempt records. A separate shorter quote validity (Google Docs proposed 15 minutes) may be retained only as a distinct proposed quote-refresh rule, not a checkout deadline; reconcile unknown attempts before any new charge. Cancelling unpaid checkout does not cancel the reservation (Q-30).

RefundService owns local Refund records referencing verified successful Payment, stable refund reference, amount/currency and provider result. Apply Q-32 eligibility (cancellation policy, unavailable service, erroneous/duplicate payment or legal entitlement), using original method where supported. Reserve refundable balance atomically for successful and unresolved refunds; reject duplicate/excess requests, reconcile UNKNOWN by same reference, keep Payment.SUCCEEDED immutable. Explicit ISSUE_REFUND permission gates manual requests; automatic policy decisions need attributable audit records. Exact refund amounts, allowed partial refunds and provider-specific contracts remain design gates.

### Separate POS bill

Q-22 selects POS as final bill source. Retain the Google Docs §2.2 D-05 proposal: RUB minor-unit money values, immutable quoted price snapshot, bill reference/version/remaining amount, POS applies prepayment credit, reject stale bill versions. Manager approves adjustments; Tabiora does not independently change the POS bill. Split payment and custom tax/discount algorithms remain deferred. The proposed ordering class model and [bill sequence](../sequence-diagram.md#separate-restaurant-bill-payment) now make the bill target explicit. Each Payment belongs to exactly one PreOrder or RestaurantBill. POS acknowledgement of settlement is independent of the verified payment result; no second charge while the original is unresolved or settlement is already verified.

## Alternatives

- **Handle card details inside Tabiora.** Gives more control over processing and expands sensitive data handling beyond the boundary recommended by AC-002.
- **Use a synchronous payment-to-POS chain and mark delivery on send.** Simplifies the happy path, but external downtime can obscure which action succeeded and cause duplicate or lost effects on retry.

## Consequences

- **Positive.** Financial truth survives timeout and restaurant outages. Separate records make recovery and important transitions auditable. Adapters isolate provider and POS behavior.
- **Negative.** Handoff can lag confirmation. Reconciliation, duplicate suppression, and recoverable state updates add complexity. An authorized review owner and a restaurant escalation path are needed for unresolved cases.

## Links / Verification

Inject timeouts, untrusted results, and lost callbacks. Check visible `UNKNOWN` and same-reference reconciliation. Test duplicate/out-of-order results, 30-minute checkout expiry and restart, late success after expiry with eligible automatic refund or review, duplicate/unknown/excess refunds, stale bill and interruption before handoff. Verify release-1 confirmed unpaid order handoff without a fabricated payment. Simulate a POS outage and replay the same business reference. Preserve payment and reservation outcomes, suppress duplicate effects, and require acknowledgement for `DELIVERED`.

[Original Lab 9 ADR-002](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.7qbrdid5xjwc#heading=h.zfsils3t0ksz) · [Architecture Map](../architecture-map.md) · [Ordering model](../class-diagram.md#ordering-and-payment) · [Payment sequence](../sequence-diagram.md#payment-initiation-and-outcomes) · [Canonical lifecycle](../../requirements/functional-requirements.md#proposed-lifecycle-model) · [UC-06](../../requirements/use-cases.md#uc-06--pay-the-restaurant-bill) · [Reliability checks](../../requirements/non-functional-requirements.md#proposed-reliability-checks) · [Lab 11 Test Plan](https://docs.google.com/document/d/1uYLRcOJxa0YR9Lsh4C2f--5P2zQ14fUCAJ1MeqVXjpA/edit?tab=t.r75t8oa0l1gw#heading=h.suljx3hzzq1j)
