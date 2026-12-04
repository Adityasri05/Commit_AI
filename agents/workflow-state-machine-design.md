# State-Machine Design for Reliable Agents

## From prompt loop to explicit workflow
An agent often has hidden states: waiting for approval, retrying a tool, verifying an action or recovering after a crash. A finite-state machine makes transitions and failure paths explicit.

## Example states
- RECEIVED: validate request and identity.
- PLANNING: create a bounded plan.
- WAITING_FOR_APPROVAL: pause before a consequential action.
- EXECUTING: invoke an authorized tool.
- VERIFYING: independently inspect the result.
- COMPLETED: persist a verified outcome.
- FAILED / CANCELLED: terminate with a reason.

## Transition rules
Represent each transition as (current state, event) → (next state, action). Reject illegal transitions. For example, EXECUTING must not jump directly to COMPLETED if verification is required.

A persisted state record can include workflow ID, state, version, input reference, attempt count, idempotency key, timestamps and last error category. Store large payloads separately.

## Reliability properties
- **Durability:** persist progress before acknowledging it.
- **Idempotency:** duplicate events do not duplicate side effects.
- **Optimistic concurrency:** update only when state version matches.
- **Timeouts:** waiting and executing states have explicit deadlines.
- **Compensation:** define recovery for partially completed multi-step actions.

## Transition guard
```python
ALLOWED = {
    "RECEIVED": {"PLANNING", "CANCELLED"},
    "PLANNING": {"WAITING_FOR_APPROVAL", "EXECUTING", "FAILED"},
    "WAITING_FOR_APPROVAL": {"EXECUTING", "CANCELLED"},
    "EXECUTING": {"VERIFYING", "FAILED"},
    "VERIFYING": {"COMPLETED", "EXECUTING", "FAILED"},
}

def transition(current, target):
    if target not in ALLOWED.get(current, set()):
        raise ValueError(f"Illegal transition: {current} -> {target}")
    return target
```

## Testing
Test every legal and illegal transition, duplicate event, crash between side effect and persistence, stale version update, cancellation and timeout.

## Pitfalls
- A state machine does not make external side effects transactional.
- Persisting after a side effect can cause duplicate execution after a crash.
- Approval must bind to the exact action and parameters.
- Retryable and permanent failures must be distinct.

## Further reading
- AWS Step Functions: https://docs.aws.amazon.com/step-functions/latest/dg/concepts-standard-vs-express.html
- Temporal workflows: https://docs.temporal.io/workflows

**Practice:** Draw a state diagram for an agent that drafts an email, requests approval, sends it and verifies the sent message.