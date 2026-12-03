# XPAY Payment Lifecycle

**Document:** DOC-03  
**Status:** Draft for validation

## 1. Core model

A **Payment Intent** represents the merchant's intent to collect a defined amount in a defined currency. It is not the same as a provider execution attempt or a settled financial movement.

A Payment Intent may have one or more **Payment Attempts** over its lifecycle. Each attempt is tied to one provider connection and one provider-side operation reference. The system must preserve attempt history rather than overwrite it.

## 2. Proposed states

| State | Meaning |
|---|---|
| requires_payment_method | No usable payment method is attached |
| requires_confirmation | Ready for an explicit confirmation step |
| requires_action | Customer or external action is required |
| processing | Provider operation is in progress or awaiting final event |
| requires_capture | Authorized; capture is pending where supported |
| succeeded | Provider confirms successful completion under the defined success semantics |
| canceled | Intent was canceled before successful completion |
| failed | Terminal failure only when the system has authoritative evidence |

Do not collapse provider authorization, capture, settlement and payout into a single ambiguous “paid” status. Expose these as separate facts or financial lifecycle resources where required.

## 3. State machine

```mermaid
stateDiagram-v2
  [*] --> requires_payment_method
  requires_payment_method --> requires_confirmation
  requires_confirmation --> processing
  requires_confirmation --> requires_action
  processing --> requires_action
  requires_action --> processing
  processing --> requires_capture
  processing --> succeeded
  processing --> failed
  requires_capture --> succeeded
  requires_payment_method --> canceled
  requires_confirmation --> canceled
  requires_action --> canceled
  processing --> canceled
```

This is a conceptual first-pass diagram. Actual legal transitions, asynchronous provider behavior and terminal-state rules must be specified and tested. A provider event must not reopen a terminal state without an explicit reconciliation policy.

## 4. Execution sequence

1. Authenticate merchant and resolve tenant/environment.
2. Validate amount, currency, mode, capabilities and request policy.
3. Claim idempotency key and persist request fingerprint.
4. Create Payment Intent and an execution record.
5. Select a provider connection eligible for the intent.
6. Persist an attempt in a state that records dispatch intent.
7. Call the adapter with a stable internal operation reference.
8. Persist provider reference and normalized response.
9. Apply an allowed state transition.
10. Commit an outbox event in the same database transaction.
11. Deliver the merchant webhook asynchronously.

## 5. Unknown outcomes and retry safety

A timeout, connection reset or worker crash after dispatch creates an **unknown outcome**. It must not be immediately converted to failed and must not trigger a blind second charge.

Recovery order:
1. Load the persisted attempt and idempotency record.
2. Query the provider using its idempotency/reference mechanism where available.
3. Process any verified provider webhook event.
4. Reconcile the provider state.
5. Retry only when evidence establishes that the original operation was not executed and retry is safe.

## 6. Webhook event processing

- Verify provider signature against the raw request body before parsing/processing.
- Persist the provider event ID and payload envelope securely.
- Deduplicate by provider account + event ID.
- Acknowledge only after durable acceptance.
- Process asynchronously.
- Handle duplicate and out-of-order events.
- Fetch canonical provider object when event data is incomplete or ordering is ambiguous.
- Apply transitions through one state-machine service.
- Record source event, attempt, transition and timestamp for audit.

## 7. Refunds and capture

Refunds and captures are separate operations with their own idempotency, provider attempt references and lifecycle. A successful refund does not erase the original payment. Partial and multiple refunds must be modeled explicitly, with cumulative amount constraints enforced transactionally.

## 8. Money and ledger invariants

- Store money as integer minor units plus ISO currency.
- Never use binary floating point for monetary calculations.
- Distinguish authorization, capture, provider settlement, merchant payable and payout.
- Do not expose wallet/balance functionality until ledger semantics and accounting controls are approved.
- Every financial movement must be represented by immutable, traceable entries and reconciled to source operations.

## 9. Minimum tests

- Successful payment.
- Decline and validation failure.
- Requires-action flow.
- Manual capture where supported.
- Duplicate same-key request.
- Same key with different payload.
- Concurrent duplicate requests.
- Provider timeout before and after dispatch.
- Duplicate and out-of-order webhooks.
- Webhook signature failure.
- Worker crash/restart during processing.
- Partial and repeated refunds.
- Cross-merchant access attempt.
