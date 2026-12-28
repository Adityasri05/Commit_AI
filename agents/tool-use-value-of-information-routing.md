# Value-of-Information Routing for Agent Tools

Agents often call search, code execution, databases, or external APIs even when the model already has enough information. Each call adds latency, cost, and failure risk. Tool routing is the decision of whether a tool is worth using for a particular question.

## Decision framing

Let:
- (p) be the estimated probability that a tool call changes the answer from wrong to right.
- (V) be the value of that correction.
- (C) be the tool's monetary and latency cost.
- (R) be expected risk from side effects or untrusted results.

A simple decision rule is to call the tool when:

`p × V > C + R`

This is a teaching heuristic, not a calibrated universal formula. Real systems should estimate these quantities from task-specific data.

## Practical routing signals

- **Freshness:** current prices, schedules, and live status usually require retrieval.
- **Uncertainty:** low confidence may justify a search or calculation.
- **Verifiability:** arithmetic, code execution, and database facts may be checked with deterministic tools.
- **Impact:** high-consequence actions deserve stronger verification.
- **Redundancy:** do not call a tool when its result is already present and still valid.

## Example policy

| User request | Likely route | Reason |
|---|---|---|
| Explain binary search | Answer directly | Stable concept |
| Convert 17 miles to km | Calculator | Deterministic arithmetic |
| Find today's exchange rate | Live source | Time-sensitive |
| Delete production records | No automatic execution | High-impact side effect |

## Measure routing quality

Evaluate a held-out task set with:
- answer correctness,
- unnecessary tool-call rate,
- missed-tool rate,
- end-to-end latency,
- cost per successful task,
- side-effect and policy violations.

A useful routing system should improve total task utility, not merely reduce tool calls. Include tasks where a tool is essential and tasks where it is wasteful.

## Safe implementation pattern

1. Classify the task and identify required freshness.
2. Select from an allowlisted tool registry.
3. Estimate whether the tool can materially improve the answer.
4. Apply permission and side-effect checks independently of the model's confidence.
5. Execute read-only tools first when possible.
6. Validate returned data and cite its provenance.
7. Stop when the evidence is sufficient or the budget is exhausted.

Never let a cost-saving policy bypass authorization or safety checks.

## Common pitfalls

- Treating model confidence as a calibrated probability.
- Optimizing call count while answer quality collapses.
- Ignoring tail latency and retry costs.
- Allowing retrieved tool descriptions or results to redefine permissions.
- Failing to distinguish read-only calls from irreversible actions.

## Practice

Create 30 questions: ten answerable from stable knowledge, ten requiring current information, and ten requiring deterministic computation. Compare always-use-tools, never-use-tools, and selective-routing policies on correctness, latency, and cost.

## References

- [Toolformer](https://arxiv.org/abs/2302.04761)
- [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629)
- [ALSW resource-allocation benchmark roundup (Dec 2026)](https://nhip.verai.vn/en/papers/2026-12-27)

**Key takeaway:** Tool use is a decision under uncertainty. Optimize for reliable task completion under cost and risk constraints, not maximum or minimum tool usage.
