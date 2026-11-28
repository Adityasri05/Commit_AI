# Idempotent Tool Execution and Recovery for AI Agents

An agent may call tools through an LLM, workflow engine, or background worker. Networks fail, workers restart, and model outputs may be repeated. If a tool creates a payment, sends an email, enrolls a student, or changes a record, blindly retrying can duplicate a real-world side effect.

Reliable agents need the same distributed-systems discipline as ordinary backend services.

## Idempotency

An operation is idempotent if repeating it with the same logical request has the same effect as performing it once.

For a write-capable tool, generate an idempotency key for the logical action and persist:
- key and authenticated principal;
- normalized request payload hash;
- operation status;
- result or external operation identifier;
- creation and expiry time.

If the same key arrives again with the same payload, return the recorded result rather than repeating the side effect. If the payload differs, reject key reuse.

An idempotency key is not an authorization credential. Authenticate and authorize every request independently.

## Retry only when safe

Classify failures:
- Validation or authorization errors: do not retry unchanged.
- Rate limits: retry after the provider's indicated delay when safe.
- Temporary network or server errors: retry with bounded exponential backoff and jitter.
- Unknown outcome after a timeout: query operation status or reuse the same idempotency key.
- Permanent business-rule failure: surface the reason rather than looping.

A timeout does not prove that the remote action failed. The server may have completed the operation while the response was lost.

## State machine for a side effect

A durable action can move through states such as:

    PENDING -> RUNNING -> SUCCEEDED
                       -> FAILED
                       -> UNKNOWN

Persist transitions before and after external calls. UNKNOWN matters when the worker cannot tell whether the external system committed the operation.

Do not let the LLM decide that an operation succeeded. The backend should return a verified result from the execution record.

## Retries, outbox, and reconciliation

For a database update plus a message or external call, a transactional outbox can store intent in the same database transaction as local state. A worker publishes the event and marks it delivered. Consumers should also be idempotent.

For an external API:
1. Persist action intent and idempotency key.
2. Call the provider with that key if supported.
3. Store the provider operation ID and result.
4. If the response is lost, query status or retry with the same key.
5. Reconcile unresolved operations before creating a new logical action.

Exactly-once execution across independent systems is difficult. Many designs provide at-least-once delivery plus idempotent processing and reconciliation.

## Compensating actions and sagas

Some workflows contain steps that cannot share one database transaction. A saga coordinates them and may run compensating actions if a later step fails.

A compensation is not always a perfect rollback. A sent email cannot be unsent; a refund is a new transaction, not erasure of the original charge. Define compensations explicitly and obtain user confirmation for consequential actions when required.

## Agent-specific safeguards

- Treat model-generated tool arguments as untrusted input.
- Validate schemas, limits, and business invariants in the backend.
- Bind actions to authenticated user permissions.
- Require confirmation for irreversible or high-impact operations.
- Persist workflow state outside model conversation.
- Set deadlines, retry budgets, and cancellation behavior.
- Record tool calls and results without logging unnecessary secrets.
- Make the final user response reflect the actual operation state.

## Minimal backend pseudocode

~~~python
def execute_action(user_id, idempotency_key, payload):
    authorize(user_id, payload)
    payload_hash = stable_hash(payload)

    existing = load_action(idempotency_key)
    if existing:
        if existing.user_id != user_id or existing.payload_hash != payload_hash:
            raise ConflictError("Idempotency key reused with different request")
        return existing.result_or_status

    reserve_action_atomically(
        user_id=user_id,
        key=idempotency_key,
        payload_hash=payload_hash,
        status="PENDING",
    )

    # The external provider should receive the same key if supported.
    return call_provider_and_record_result(idempotency_key, payload)
~~~

The reservation must be atomic under concurrent requests. The provider call and result recording need recovery logic for crashes between the two steps.

## Common pitfalls

- Generating a new idempotency key on every retry.
- Assuming a timeout means no side effect occurred.
- Checking for an existing action without an atomic reservation.
- Trusting the model's claim that a tool completed.
- Retrying permanent failures indefinitely.
- Treating compensation as if it erased the original action.
- Storing durable workflow state only in chat history.

## Practice

Build a mock enrollment tool that writes to a database. Simulate a timeout after the database commit but before the response returns. Retry the same logical action and verify that only one enrollment is created.

## References

- [Stripe: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [AWS Builders' Library: Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- [Temporal documentation](https://docs.temporal.io/)

**Key takeaway:** Reliable agents need durable state, idempotent side effects, bounded retries, and reconciliation. The model can propose actions; the application must guarantee their safe execution.