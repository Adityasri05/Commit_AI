# Information-Bearing Pre-Execution Checks for Tool-Using Agents

A tool-using agent can inspect a proposed call before executing it. This is useful only when the check changes the decision or reveals information that prevents an error. A generic second look is not automatically a safety mechanism.

## Two distinct questions

1. **When should a check happen?** A check before the first consequential mistake can prevent error propagation. A check after an invalid action has already changed the environment may be too late.
2. **What should the check reveal?** Repeating the proposed arguments may add no information. A schema validation result, permission decision, dry-run result, or explicit rejection reason can change the agent's next action.

## A practical preflight pipeline

```text
Draft tool call
    -> Parse and type-check arguments
    -> Check identity, scope, and authorization
    -> Validate state-dependent preconditions
    -> Dry-run when supported
    -> Execute once
    -> Verify postconditions
```

Keep deterministic checks outside the language model. The model may propose a call, but ordinary code should enforce schemas, permissions, idempotency, and resource limits.

## Example

Before an agent sends an email, a preflight service can verify that the recipient is in the approved domain, the message has a subject, the user has granted send permission, and the operation is not a duplicate. If the provider offers a draft or validation endpoint, use it before sending.

A useful rejection response is actionable: `recipient domain is not allowlisted`. Avoid exposing secrets or sensitive policy internals.

## Evaluation

Measure:
- task success and harmful-action rate;
- invalid-call rate and preventable-error rate;
- check precision: fraction of flagged calls that really need intervention;
- added latency and cost;
- performance split by error type and model.

Compare no check, a syntax-only check, and an information-bearing check. Use paired tasks and report confidence intervals. Include wrong calls that would fail loudly and wrong calls that would execute silently.

## Common pitfalls

- Treating a second model-generated opinion as independent verification.
- Checking syntax but not authorization or current resource state.
- Assuming a dry run guarantees the real operation will succeed later.
- Retrying non-idempotent actions without an idempotency key.
- Returning vague errors that do not help the agent recover.

## Practice

Build a mock file-management tool with read, write, and delete operations. Add schema validation, path allowlisting, authorization, and a dry-run mode. Test malformed calls, path traversal, stale state, and duplicate requests. Compare the failure rate and latency with and without preflight checks.

## Further reading

- [When a Second Look Helps Tool-Using Agents (December 2026)](https://arxiv.org/) — research on timing and information in pre-execution checks.
- [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

**Key takeaway:** A pre-execution check should provide trustworthy, decision-relevant information before an action crosses an irreversible boundary.