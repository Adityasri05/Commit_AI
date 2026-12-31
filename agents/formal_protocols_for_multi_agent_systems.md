# Formal Interaction Protocols for Multi-Agent Systems

Multi-agent LLM applications often define roles and message schemas, but those alone do not guarantee that agents communicate in a valid order. One agent may wait forever, another may act before approval, or a required decision may never reach the coordinator.

Formal interaction protocols describe which messages are permitted, who may send them, and what must happen next.

## From workflow graph to protocol

A workflow graph describes tasks and dependencies. A protocol adds communication rules and legal state transitions.

Example for a code-review workflow:

```text
Developer -> Reviewer: Submit(diff, revision)
Reviewer -> Developer: RequestChanges(comments)
Developer -> Reviewer: Resubmit(diff, revision)
Reviewer -> Coordinator: Approve(revision)
Coordinator -> Runner: RunTests(revision)
Runner -> Coordinator: TestResult(revision, status)
```

The runner must not receive an unapproved revision. The coordinator must not publish a result for a different revision than the one tested.

## State-machine model

Represent each participant as a state machine. A message is valid only when it is allowed by the sender's current state and the receiver can handle it. Attach a correlation ID and immutable revision ID to every message.

Useful invariants include:
- only an authorized reviewer can approve;
- tests run only against the approved revision;
- every request eventually receives a response or explicit timeout;
- a terminal state cannot silently transition back to active;
- retries do not create duplicate side effects.

## Static and runtime enforcement

**Static validation** checks the protocol definition for unreachable states, missing handlers, and invalid transitions before deployment.

**Runtime enforcement** validates every message against the current protocol state, checks identity and permissions, applies timeouts, and records transitions. The language model should not be the authority that decides whether a transition is legal.

## Testing strategy

Test valid conversations, early messages, wrong participants, duplicates, out-of-order messages, timeouts, cancellation, stale revision IDs, and replayed approvals. Track protocol violations, deadlocks, completion, retries, latency, and token cost.

## Common pitfalls

- Treating JSON schema validation as protocol validation.
- Trusting a role name supplied inside an untrusted message.
- Omitting cancellation and timeout transitions.
- Allowing an LLM to bypass the deterministic controller.
- Failing to bind approvals to a specific artifact revision.

## Practice

Implement a two-agent approval workflow with a deterministic coordinator. Store states in an enum, validate transitions in ordinary code, and write tests for every legal and illegal transition. Add a timeout and idempotency key before connecting real tools.

## Further reading

- [ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols](https://arxiv.org/)
- [Multiparty Session Types](https://www.microsoft.com/en-us/research/publication/multiparty-session-types/)
- [OWASP LLM Application Security](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

**Key takeaway:** Let agents propose and interpret messages; let a deterministic protocol controller decide whether those messages are legal.