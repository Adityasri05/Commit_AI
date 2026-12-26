# Structured State Handoffs Between Agents

## The handoff problem

In a multi-agent workflow, one model may research a task while another implements or verifies it. Passing a long natural-language summary is convenient, but important state can be omitted, reinterpreted, or buried in prose.

A handoff should transfer the minimum sufficient state needed for the next agent to continue safely.

## Prefer explicit fields

A useful contract can include:

```json
{
  "task_id": "issue-184",
  "status": "partially_complete",
  "goal": "Add pagination to the search endpoint",
  "completed": ["Added page and page_size validation"],
  "remaining": ["Add database offset/limit", "Add tests"],
  "constraints": ["Preserve existing response fields"],
  "evidence": ["tests/test_search.py::test_invalid_page"],
  "changed_files": ["app/routes/search.py"],
  "risks": ["Large page_size may cause expensive queries"],
  "next_action": "Implement bounded database pagination"
}
```

This is an illustrative schema, not a universal standard.

## Contract design principles

- **Separate facts from suggestions.** Mark observations, assumptions, and proposed next steps distinctly.
- **Preserve provenance.** Attach file paths, tool outputs, test identifiers, or source links to claims.
- **Represent uncertainty.** Use explicit unknown or unverified states rather than guessing.
- **Carry constraints forward.** Include security, authorization, scope, and compatibility requirements.
- **Keep it bounded.** Transfer relevant state rather than the entire conversation.
- **Validate the schema.** Reject missing required fields and invalid status transitions.

## Handoff validation

Before accepting a handoff, the receiving agent should:
1. Validate its structure and task identifier.
2. Confirm referenced artifacts still exist.
3. Re-check high-impact claims against source evidence.
4. Verify permissions independently; a handoff cannot grant authority.
5. Identify unresolved decisions before taking irreversible actions.

## Measuring handoff quality

Evaluate task completion after handoff, omitted constraints, factual errors, unsupported claims, duplicate work, tokens transferred, and time to recover missing context. Use tasks with controlled hidden state so a fluent summary cannot receive credit for missing essential information.

## Common pitfalls

- Treating generated summaries as ground truth.
- Passing credentials or secrets in handoff text.
- Omitting why a decision was made.
- Confusing completed work with work merely attempted.
- Allowing a receiving agent to trust another agent's authorization claims.

## Practical exercise

Create two simple agents: one plans a coding task and one executes it. Compare free-form prose handoffs with a validated JSON contract. Measure task success, missing constraints, duplicated tool calls, and handoff token count.

## References

- [State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs](https://arxiv.org/abs/2612.41000)
- [JSON Schema](https://json-schema.org/learn)
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification)

**Key takeaway:** Treat an agent handoff like an API between services: define fields, validate them, preserve provenance, and never transfer authority through prose.