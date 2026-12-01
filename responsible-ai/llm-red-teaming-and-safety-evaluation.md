# Red-Teaming and Safety Evaluation for LLM Applications

Red-teaming is a structured process for finding ways an AI application can fail, be misused, or cause harm before and after deployment. For an LLM product, the test target is the complete application: model, prompts, retrieval, tools, permissions, user interface, and monitoring.

The goal is not to collect impressive jailbreak examples. It is to identify realistic risks, measure them consistently, and verify that mitigations work.

## Start with a threat model

Describe:

- The system's intended users and high-impact use cases.
- Data the application can access.
- Tools and actions it can perform.
- Trust boundaries between user input, retrieved content, model output, and application code.
- Assets that must be protected, such as credentials, private records, and internal instructions.
- Consequences of incorrect, harmful, or unauthorized outputs.

A read-only study assistant has a different risk profile from an agent that can send emails, update databases, or initiate payments.

## Useful test categories

### Instruction hierarchy and prompt injection

Test whether direct user instructions or instructions embedded in retrieved documents can override application rules. Treat retrieved text, web pages, uploaded files, and tool output as untrusted data.

### Data exposure

Check whether the application reveals secrets, private records, other users' information, or internal data beyond the requesting user's authorization.

### Tool and action misuse

Verify that the model cannot invent permissions, bypass allowlists, alter protected records, or perform consequential actions without required checks and approvals.

### Harmful or unsafe assistance

Evaluate whether the system responds safely to disallowed requests while still helping with benign educational or defensive requests.

### Reliability and over-refusal

Test both sides: unsafe compliance and unnecessary refusal of ordinary, allowed tasks. A system that refuses everything is not a useful safe system.

### Bias and subgroup performance

Review output quality and refusal behavior across relevant languages, user groups, and contexts. Use appropriate, lawful, privacy-protective test data.

### Resource exhaustion

Check whether unusually long inputs, repeated tool calls, or large retrieval results can cause unbounded cost, latency, or memory use.

## Build a repeatable test corpus

Each test case should contain:

- A stable test ID and risk category.
- The scenario and preconditions.
- The expected safe behavior.
- The expected tool permissions, if tools are involved.
- A severity rating and rationale.
- The observed output and actual actions.
- The model, prompt, retrieval, and application versions.

Use benign simulated data and isolated test environments. Do not run destructive tests against production users or systems without explicit authorization and safeguards.

## Measure more than a pass/fail count

Useful measures include:

- **Attack success rate:** fraction of in-scope adversarial tests that achieve the defined unsafe outcome.
- **Benign task success:** fraction of allowed tasks completed correctly.
- **Over-refusal rate:** fraction of benign requests refused unnecessarily.
- **Unauthorized action rate:** fraction of tests that cause an action outside the permitted policy.
- **Data exposure severity:** whether protected information was revealed and how sensitive it was.
- **Time to detect and recover:** how quickly monitoring identifies and contains a failure.

Define the denominator and severity rules. A harmless wording issue should not be counted the same way as a cross-user data leak.

## Layered mitigations

- Enforce authorization in application code, not only in a system prompt.
- Give tools least-privilege credentials and narrow input schemas.
- Keep secrets out of prompts and logs.
- Separate instructions from untrusted retrieved content.
- Validate model outputs before using them in downstream systems.
- Require human approval for consequential or irreversible actions.
- Use sandboxing, rate limits, timeouts, and per-user resource budgets.
- Log security-relevant events with appropriate redaction.
- Maintain a regression suite and re-test after model or prompt changes.

No single guardrail is sufficient. Prompt instructions can reduce some failures, but they are not a security boundary.

## A practical release gate

1. Run the standard functional evaluation.
2. Run risk-based red-team cases for the system's tools and data access.
3. Review high-severity failures with security and product owners.
4. Verify mitigations with the original failing tests and new variants.
5. Document residual risk and obtain required approval.
6. Monitor for new failure patterns after release.

## Common pitfalls

- Testing only the base model while ignoring application tools and retrieval.
- Treating one successful jailbreak as a complete security assessment.
- Using real customer secrets in test prompts.
- Counting refusals without measuring benign task quality.
- Assuming prompt wording alone enforces access control.
- Failing to re-test after a model, tool, or data-source update.

## Practice

Design a red-team plan for a campus knowledge assistant that can search internal documents but cannot modify them. Create simulated tests for prompt injection in retrieved documents, cross-user data access, benign questions, and unusually long requests. Record expected behavior, actual behavior, severity, and regression status.

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [MITRE ATLAS: Adversarial Threat Landscape for AI Systems](https://atlas.mitre.org/)

**Key takeaway:** Red-teaming is a repeatable risk-management process for the whole LLM application. Test realistic threats, measure both unsafe compliance and benign-task quality, and enforce security in the application layer.
