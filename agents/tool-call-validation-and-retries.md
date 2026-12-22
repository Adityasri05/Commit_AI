# Safe Tool Calling: Validation, Idempotency, and Retries

An AI agent's tool call is an external action, not merely generated text. Reliable systems validate arguments, enforce permissions, handle failures, and prevent retries from duplicating side effects.

## Validate before execution

- Parse arguments against a strict schema.
- Reject unknown fields when appropriate.
- Enforce types, ranges, enums, and maximum lengths.
- Resolve resource IDs within the current user's authorization scope.
- Validate business rules that JSON Schema cannot express.
- Treat model-generated arguments as untrusted input.

Never use a model's claim that an action succeeded as proof; use the tool's actual response.

## Retry strategy

Retry only transient failures such as rate limits, timeouts, and selected server errors. Do not retry validation failures or authorization denials unchanged.

Use exponential backoff with jitter and a maximum attempt count. Respect Retry-After headers and total request deadlines. Record the original request and final outcome for observability.

## Idempotency

For operations such as payment creation, ticket submission, or sending a message, retries can duplicate effects. Use an idempotency key tied to the logical action, and have the service return the original result for repeated requests with that key.

If a tool does not support idempotency, use a read-before-retry reconciliation step where safe. Never assume a timeout means the remote action did not happen.

## Human approval and least privilege

Require confirmation for destructive, financial, externally visible, or sensitive actions. Give each tool the minimum permissions it needs. Separate read tools from write tools and log the actor, arguments, policy decision, and result.

## Practice

Implement a mock agent tool that creates a task. Test malformed arguments, unauthorized IDs, a timeout after the server committed, and a repeated idempotency key. Verify exactly one task is created.

## References

- [JSON Schema](https://json-schema.org/learn/getting-started-step-by-step)
- [OpenAI function calling guide](https://platform.openai.com/docs/guides/function-calling)

**Key takeaway:** Tool reliability comes from distributed-systems discipline: validate inputs, limit authority, classify errors, and make side effects safe to retry.
