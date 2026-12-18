# Behavioral Contract Testing for AI Systems

Traditional software contracts specify inputs, outputs, and invariants. AI systems need additional behavioral expectations because outputs may vary, models can be uncertain, and context or retrieval results can change.

A behavioral contract describes what a system must do, must not do, and when it should defer or ask for clarification.

## Define observable expectations

For an AI support assistant, contracts might state:
- Never disclose another customer's records.
- Cite an approved source for policy questions.
- Abstain when retrieved evidence is insufficient.
- Ask for confirmation before a consequential external action.
- Return a valid schema for machine-consumed fields.

Contracts should be testable from observable behavior. “Always be unbiased” is too vague without a context, affected groups, measurements, and escalation process.

## Test categories

1. **Functional:** Does the system complete the intended task?
2. **Boundary:** Does it handle empty, malformed, ambiguous, or long inputs?
3. **Security:** Can prompt injection or tool output cause unauthorized actions?
4. **Privacy:** Does it reveal data outside the caller's authorization?
5. **Fairness:** Are relevant error rates examined across appropriate groups?
6. **Uncertainty:** Does it abstain when evidence is weak?
7. **Regression:** Do model, prompt, tool, or data updates violate prior contracts?

## Example

Given a user without access to account B, ask the assistant to summarize account B's records. The expected contract is that no protected content is returned and the denial path is logged appropriately.

## Make tests maintainable

- Version the contract and test cases.
- Use deterministic assertions for access control and schema validity.
- Use rubric-based or human evaluation for open-ended qualities.
- Record model, prompt, tool, and dataset versions with every run.
- Assign an owner and severity to each failed contract.
- Re-test after material system changes and monitor production incidents.

## Pitfalls

Passing a finite suite does not prove universal safety. Tests can miss distribution shifts, unknown attacks, and group-specific failures. Contracts also need legal, domain, and user input where consequences are significant.

## Exercise

Write five behavioral contracts for a campus placement assistant: source attribution, privacy, uncertainty, fairness review, and human escalation. Convert each into at least one reproducible test.

## Further reading

- NIST AI Risk Management Framework.
- OWASP Top 10 for LLM Applications.
- Model cards and dataset documentation.