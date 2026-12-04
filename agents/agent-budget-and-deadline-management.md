# Agent Budget and Deadline Management

## Why agents need budgets
An agent can loop, call expensive tools repeatedly, or spend its latency budget on low-value exploration. Production agents need enforced limits and safe stop behavior.

## Budget dimensions
- maximum tool calls and model turns;
- generated-token or monetary budget;
- wall-clock deadline;
- per-tool timeout and retry count;
- maximum parallel tasks.

A call-count limit alone is insufficient: one slow tool can consume the entire deadline.

## Shared execution context
```python
from dataclasses import dataclass
import time

@dataclass
class Budget:
    deadline: float
    calls_left: int

    def before_tool(self):
        if time.monotonic() >= self.deadline:
            raise TimeoutError("Agent deadline exceeded")
        if self.calls_left <= 0:
            raise RuntimeError("Tool-call budget exhausted")
        self.calls_left -= 1
```

Use a monotonic clock for elapsed-time deadlines. This guard is not a complete scheduler; production code also needs cancellation propagation, per-tool timeouts and durable state.

## Stop conditions
Stop when work is verified, approval is required, a budget is exhausted, policy blocks the next action, or repeated failures make progress unlikely. Return a structured partial result and distinguish completed work from unfinished work.

## Observability
Log run ID, step, tool, elapsed time, remaining budget, retry count and termination reason. Avoid logging credentials, private reasoning traces or unnecessary sensitive payloads.

## Pitfalls
- Retrying non-idempotent actions can duplicate side effects.
- Parallel calls need shared concurrency and budget controls.
- A model cannot be trusted to enforce its own limits; enforce them in code.
- Reserve time for final verification.
- Budget exhaustion is not task success.

## Further reading
- Temporal workflows: https://docs.temporal.io/workflows
- Python monotonic clock: https://docs.python.org/3/library/time.html#time.monotonic

**Practice:** Add a 10-call and 15-second budget to a toy research agent. Test success, timeout and exhausted-call paths.