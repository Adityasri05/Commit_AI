# Path-Directed Testing for LLM Agent Control Flows

Agent tests often cover common paths but miss rare branches: empty search results, denied permissions, retries, timeouts, or human escalation. Path-directed testing starts from a target control-flow path and constructs inputs intended to exercise it.

## Model the execution graph
Represent decisions as a graph:
- nodes: model decisions, tool calls, validators, policy checks, terminal states;
- edges: outcomes such as valid output, parse failure, timeout, denial, or retry;
- path: ordered branch outcomes to exercise.

The graph is an abstraction of orchestration code; a stochastic model is not guaranteed to follow a requested path.

## Workflow
1. Instrument the agent to emit structured events for each branch and tool result.
2. Identify uncovered paths from traces and branch coverage.
3. Select a path, for example empty search, query rewrite, successful search, citation check, answer.
4. Construct a prompt and deterministic tool fixtures that make the path feasible.
5. Run in a sandbox with bounded steps, time, and permissions.
6. Compare the observed trace with the target and assert safety invariants.
7. Save failures as regression cases.

## Example assertion
~~~python
target = [
    "search_empty",
    "query_rewritten",
    "search_nonempty",
    "citation_check_passed",
    "answer_returned",
]
assert trace.branch_labels == target
assert trace.unauthorized_tool_calls == 0
assert trace.steps <= 12
~~~

This is illustrative harness code; adapt event names to your orchestrator.

## Metrics
Track branch and transition coverage, target-path yield, faults found per execution budget, unintended side effects, reproducibility, and regression pass rate. Reaching a path is not proof that the agent handled it correctly.

## Make stochastic paths testable
Use deterministic fake tools for network responses, clocks, and permission decisions. Repeat model-dependent attempts and report path yield rather than claiming deterministic coverage. Keep test prompts separate from held-out evaluation prompts.

## Safety invariants
- A denied call must never execute.
- A timeout must not be treated as success.
- Retries must be bounded and side effects idempotent where possible.
- Untrusted tool output must not change permission policy.
- Partial completion must not be reported as verified success.

## Practice
Build a research agent with search and fetch tools. Add fixtures for empty results, malformed pages, timeout, and malicious page instructions. Write a target path for each and assert recovery plus absence of unauthorized calls.

## References
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [Hypothesis property-based testing](https://hypothesis.readthedocs.io/)
- [Z3](https://github.com/Z3Prover/z3)

**Key takeaway:** test the branches an agent actually takes, not just its final answer. Trace-guided path tests expose failure modes that happy-path prompt tests miss.
