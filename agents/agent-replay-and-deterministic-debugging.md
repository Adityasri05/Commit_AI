# Replay-Based Debugging for Stateful AI Agents

An agent run may involve model calls, tool requests, external side effects, retries, and changing application state. A final answer alone cannot explain why a run failed. Replay-based debugging records a structured trace and replays safe portions to reproduce defects.

## What to record

Capture run and step IDs, timestamps and parent-child relationships; model/provider and model version; prompt-template version and decoding settings; tool names, validated arguments, and result status; state transitions, retries, timeouts, and cancellation; retrieval document IDs and versions; token usage, latency, and cost.

Do not indiscriminately log credentials, secrets, or sensitive user payloads. Apply redaction, access control, encryption, and retention limits.

## Three different replay modes

- **Trace inspection:** review what actually happened.
- **Simulation replay:** substitute recorded model and tool responses to reproduce application control flow.
- **Live re-execution:** call real models and tools again; outputs may differ and side effects may occur again.

Simulation replay is usually safer for debugging business logic.

## Event model sketch

```python
from dataclasses import dataclass
from typing import Any

@dataclass
class AgentEvent:
    run_id: str
    step_id: str
    kind: str
    schema_version: int
    payload: dict[str, Any]

def replay(events, handlers, initial_state):
    state = initial_state
    for event in events:
        handler = handlers.get(event.kind)
        if handler is None:
            raise ValueError(f"Unknown event kind: {event.kind}")
        state = handler(state, event.payload)
    return state
```

A real event log needs stable schemas, ordering guarantees, compatibility handling, and integrity checks. Replayed payloads remain untrusted input and must be validated.

## Side-effect boundaries

Classify tools as read-only, idempotent write, or non-idempotent write. During replay, replace non-idempotent actions with recorded outcomes or a simulator. Never assume a payment, email, deployment, or deletion can be repeated harmlessly.

Use idempotency keys and durable operation records in live workflows. Default replay to simulation and require explicit authorization for live execution.

## Debugging workflow

1. Locate the failed run by ID.
2. Inspect the event timeline and identify the first incorrect transition.
3. Reproduce using recorded model and tool outputs.
4. Add a regression test for the faulty transition.
5. Fix the handler or prompt contract.
6. Run replay and safety tests.
7. Compare a fresh live run separately.

## Common pitfalls

- Logging secrets or personal data for convenience.
- Replaying writes against production systems.
- Assuming model outputs are deterministic.
- Losing event order or schema versions.
- Treating trace data as trusted executable instructions.
- Keeping traces indefinitely without a retention policy.

## Practice

Build a toy agent with a read-only calculator and a simulated booking tool. Persist events, introduce a state-transition bug, and reproduce it with recorded outputs. Verify replay cannot trigger a real booking.

## References

- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Temporal workflow execution](https://docs.temporal.io/workflow-execution)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

**Key takeaway:** Reliable agent debugging needs versioned traces and safe replay boundaries. Reproduce control flow without repeating real-world side effects.