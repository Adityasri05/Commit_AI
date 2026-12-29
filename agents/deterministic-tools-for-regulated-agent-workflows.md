# Deterministic Tools in Regulated Agent Workflows

An LLM is useful for interpreting requests and proposing plans, but probabilistic text generation is a poor place to execute calculations or rules that must be reproducible. A safer design separates language understanding from deterministic business operations.

## Architecture

1. **Model proposes:** extract intent and candidate parameters into a typed request.
2. **Policy validates:** authenticate the caller, check permissions, validate ranges, and enforce required approvals.
3. **Deterministic tool executes:** call a versioned function or rules engine using validated inputs.
4. **Result is recorded:** persist inputs, tool version, output, actor, timestamp, and correlation ID.
5. **Model explains:** summarize the returned result without changing it.

The model must not be able to silently replace the authoritative calculation with a generated answer.

## Example: eligibility calculation

A model may extract a customer's requested product and relevant facts. A deterministic service then:
- validates the customer and product identifiers;
- loads the approved policy version;
- evaluates explicit eligibility rules;
- returns a structured decision and reason codes.

The LLM can explain those reason codes in plain language. It cannot invent a missing rule or override a denial.

## Typed contract

A tool request should include a schema version, request ID, actor identity supplied by trusted middleware, and validated business parameters. Reject unknown fields where appropriate. Validate again inside the service; prompt instructions are not access control.

A response should contain:
- decision/result;
- reason codes;
- policy or model-independent rule version;
- input snapshot/hash where lawful;
- execution timestamp and trace ID.

## Reliability patterns

- Make state-changing operations idempotent using a client-generated idempotency key.
- Use explicit timeouts and bounded retries only for retryable failures.
- Distinguish validation, authorization, conflict, and transient service errors.
- Require human approval for high-impact or irreversible actions.
- Keep an append-only audit trail with privacy-aware retention.
- Test the deterministic function independently of the LLM.

## Testing

Use golden test vectors for boundary conditions, property-based tests for invariants, and replay tests against recorded sanitized requests. Verify that changing the model prompt cannot alter the deterministic result for identical validated inputs.

## Common mistakes

- Treating JSON schema validation as authorization.
- Allowing the model to supply its own trusted user identity.
- Retrying non-idempotent actions and creating duplicates.
- Logging secrets or unnecessary personal data.
- Letting generated explanations contradict the tool's authoritative result.

## Practice exercise

Implement a pure Python function that calculates a fee from a versioned rate table. Wrap it in an API with typed input validation, authorization middleware, idempotency keys, and structured audit events. Then connect an LLM only to request extraction and explanation.

## References

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [JSON Schema](https://json-schema.org/)

**Key takeaway:** use the model to interpret and communicate; keep regulated decisions in validated, deterministic, auditable code.
