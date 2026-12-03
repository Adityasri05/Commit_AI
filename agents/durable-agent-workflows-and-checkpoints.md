# Durable Agent Workflows and Checkpoints

Agents may run for minutes, call external tools and wait for approval. A crash should not lose completed work or repeat a side effect. Durable workflows persist state and resume from a known checkpoint.

## Model each step
Record its input/output schema, status (pending, running, completed, failed, awaiting approval), attempt count, timeout, idempotency key and checkpoint version. Persist transitions before acknowledging completion.

## State machine
```text
RECEIVED -> PLAN_SAVED -> TOOL_PENDING -> TOOL_RESULT_SAVED
                                  |              |
                                  v              v
                              RETRY_WAIT     NEXT_STEP
                                                 |
                                         HUMAN_APPROVAL
                                                 |
                                             COMPLETED
```

## Recovery
Use bounded retries with exponential backoff and jitter for transient errors. Store external operation IDs and tool results. For non-idempotent actions, use provider idempotency keys or query the external system before retrying. Route exhausted failures to a dead-letter queue.

## Safety
Checkpoint data may contain sensitive prompts or results. Encrypt it, set retention limits and enforce per-user access. Require approval for irreversible actions. A resumed workflow must re-check authorization rather than inherit another user's permissions.

## Test
Simulate a crash after the external side effect but before saving its result, duplicate delivery, expired credentials, approval timeout and schema migration.

## References
- Temporal: https://docs.temporal.io/
- AWS Step Functions: https://docs.aws.amazon.com/step-functions/
