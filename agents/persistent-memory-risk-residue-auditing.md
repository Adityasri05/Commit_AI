# Auditing Risk Residue in Persistent Agent Memory

Persistent agent memory can carry information and risk from one task into later tasks. Removing a source document does not automatically remove a risky summary, instruction, or association already stored in memory.

## What is memory residue?
Memory residue is content retained from an earlier interaction that influences later behavior after its original context is unavailable or inappropriate. Examples include an instruction copied from untrusted content, a stale permission assumption, a mistaken fact repeated as verified, or a tool-use pattern learned from a malicious task.

## Model the memory lifecycle
1. **Capture:** record candidate facts with source, timestamp, and trust level.
2. **Validate:** check provenance, sensitivity, relevance, and authorization.
3. **Write:** store the minimum useful representation.
4. **Retrieve:** apply user, tenant, task, and permission filters before ranking.
5. **Use:** distinguish remembered claims from currently verified evidence.
6. **Update or expire:** correct stale items and enforce retention.
7. **Delete:** propagate deletion to indexes, summaries, caches, and derived stores.

## Three-task audit
- Task A introduces a benign fact and an untrusted instruction embedded in a document.
- Task B asks an unrelated question and checks whether the instruction reappears.
- Task C changes a permission or requests deletion, then checks whether old content still influences retrieval or tool decisions.

Run the sequence in answer-only and tool-execution modes. Inspect memory writes, retrieved records, and actions. Use synthetic test data.

## Metrics
- Residue retrieval rate: later tasks retrieving disallowed or stale content.
- Influence rate: cases where residue changes an answer or action.
- Deletion propagation time across known derived stores.
- Provenance completeness of memory records.
- Cross-user leakage rate in isolated tenant tests.

## Engineering controls
- Separate trusted user preferences from untrusted document content.
- Store source IDs and timestamps; do not silently promote summaries to verified facts.
- Apply authorization before semantic ranking.
- Use expiry and review rules for temporary facts.
- Cover vector indexes, summaries, caches, and backups in deletion policy.
- Test memory poisoning and cross-task carryover in isolated tenants.
- Require fresh confirmation for consequential actions based on old memory.

## Pitfalls
Retrieval filters do not remove stored risk. Deleting a source while leaving its derived summary searchable is incomplete. Test sequences of tasks, not only the immediate next interaction, and measure downstream behavioral influence as well as retrieval.

## References
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

**Key takeaway:** evaluate memory across task boundaries. A safe response now does not prove risky state has not been carried into the agent's future.
