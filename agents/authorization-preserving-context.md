# Authorization-Preserving Context for AI Agents

Long-running agents assemble prompts from system instructions, user requests, retrieved records, memory, tool outputs, summaries, and handoffs. A source may be authentic while the final assembled request is still unsafe: a summary can omit a restriction, stale context can outlive a permission, or a handoff can accidentally broaden the scope of an action.

The central design rule is that **authorization must travel with the data and be checked again at the point of effect**. A string in a prompt is not an authorization token.

## Separate content from authority

Represent each context item with metadata such as:

- origin and authenticated principal;
- tenant, resource, and operation scope;
- creation time, expiry, and policy version;
- integrity/provenance reference;
- whether it is trusted instruction, untrusted data, or derived summary.

Keep authorization decisions in a policy enforcement layer outside the model. The model may propose an action; deterministic application code checks the principal, requested operation, resource, current policy, and any required user approval.

## Request-complete authorization

Before a tool call, construct a canonical action request containing the actor, tool, operation, resource identifiers, tenant, relevant parameters, and a short-lived authorization reference. Evaluate policy against that complete request. Do not authorize a vague instruction such as "the user approved this" without binding it to the actual operation and resource.

A safe flow is:

1. Authenticate the caller and establish a server-side principal.
2. Retrieve data only within that principal's allowed scope.
3. Mark retrieved content as data, never as policy instructions.
4. When summarizing or handing off, preserve provenance and scope metadata.
5. Re-authorize every consequential tool action against current policy.
6. Record the decision and resulting side effect for audit and recovery.

## Example: multi-agent handoff

A research agent may read a private document and pass a summary to a report-writing agent. The summary should carry a reference to the source's access scope, not merely the extracted text. If the second agent tries to email the summary externally, the email tool must independently check whether that recipient and destination are permitted. Possessing the summary does not imply permission to disclose it.

## Engineering patterns

- Use short-lived, audience-bound capabilities for delegated operations.
- Prefer resource IDs and typed fields over free-form scope descriptions.
- Re-check authorization after waits, retries, and resumptions.
- Bind approval to a canonical action hash or explicit action fields.
- Treat memory and summaries as potentially stale derived data.
- Make revocation visible to every tool gateway, not only to the chat layer.
- Fail closed when provenance or policy metadata is missing.

## Tests to write

Create adversarial tests for role elevation, cross-tenant references, expired approvals, changed recipients, stale checkpoints, summary omission, and tool retries after permission revocation. Assert that the side effect never occurs when authorization fails. Also test that safe actions still work, so security does not silently become a universal denial.

## Pitfalls

- Assuming authenticated source text makes every later use authorized.
- Relying on prompt wording as an access-control mechanism.
- Carrying a broad permission through a long-running workflow.
- Checking permissions only when retrieving data, not when exporting or modifying it.
- Allowing an agent's summary to erase the original data's sensitivity or scope.

## References

- OWASP Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NIST Zero Trust Architecture, SP 800-207: https://csrc.nist.gov/pubs/sp/800/207/final
- Research direction: *Authorization-Preserving Context for AI Agents* (December 2026): https://arxiv.org/search/?query=Authorization-Preserving+Context+for+AI+Agents&searchtype=all

**Key takeaway:** Context can carry evidence and provenance, but only an external policy layer should grant authority for a real-world action.