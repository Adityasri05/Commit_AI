# Saga Pattern for Long-Running Agent Workflows

An agent workflow may perform several side effects: reserve inventory, create an order, charge a payment provider, or notify a user. One database transaction cannot usually cover all external services. The Saga pattern coordinates local transactions and compensating actions.

## Structure
A saga is a sequence \(T_1\to T_2\to\cdots\to T_n\). If a later step fails, the orchestrator may execute compensations in reverse order: \(C_{k-1}\to\cdots\to C_1\).

A compensation is a new business action, not a magical rollback. A sent email cannot be unsent; a refund is not identical to reversing a card charge.

## Example: booking workflow

| Forward action | Possible compensation |
|---|---|
| Hold hotel room | Release room hold |
| Reserve flight | Cancel reservation, subject to policy |
| Charge payment | Request refund |
| Send itinerary | Send correction/cancellation notice |

Persist each step's status and external reference before proceeding.

## Reliability requirements
- **Idempotency keys:** retries must not create duplicate orders or charges.
- **Durable state:** resume after worker crashes.
- **Timeout handling:** distinguish unknown outcome from definite failure.
- **Compensation policy:** define reversible actions and authorization.
- **Audit trail:** record inputs, outcomes, timestamps, and tool identity.
- **Human approval:** require confirmation before irreversible/high-impact actions.

The language model may propose a plan, but deterministic workflow code should enforce allowed transitions, authorization, deadlines, and compensation rules. Tool output is untrusted data and cannot rewrite policy.

## Failure scenarios to test
- Crash after external action but before recording success.
- Provider timeout after processing.
- Compensation failure.
- Duplicate event delivery.
- User cancellation mid-workflow.
- Retry after credentials or permissions change.

For a short operation within one transactional database, a normal transaction is simpler. Sagas add eventual consistency and operational complexity.

## References
- Garcia-Molina & Salem, *Sagas* (1987): https://doi.org/10.1145/38713.38742
- AWS Saga pattern: https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html

**Practice:** draw a state machine for a three-step workflow and specify idempotency and compensation for every transition.
