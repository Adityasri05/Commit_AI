# Semantic Filter Testing for Text-to-SQL Systems

## Why execution accuracy can mislead

A generated SQL query may return expected rows on one test database while still omitting a condition from the user's request. If the omitted condition happens not to change the result on observed data, ordinary execution accuracy will not expose the error.

Example request: "Show paid orders created after 1 January."

A flawed query might filter only on payment status. If every unpaid order happens to be older than the cutoff in the test fixture, the flawed query returns the same rows as the correct query.

## Counterfactual value recombination

A stronger test deliberately creates or recombines values so each requested condition matters. For the example above, include:
- a paid order before the cutoff,
- an unpaid order after the cutoff,
- a paid order after the cutoff,
- a paid order exactly on the boundary.

The expected result distinguishes correct conjunction of predicates from queries that drop or alter one condition.

## Testing procedure

1. Extract entities, measures, joins, and predicates from the natural-language request.
2. Identify each predicate's boundary and comparison operator.
3. Construct records that satisfy and violate each predicate independently.
4. Include combinations where one predicate is true and another false.
5. Execute generated SQL against a controlled database.
6. Compare returned rows with a reference query or specified result.
7. Inspect query plans and schema constraints separately from semantic correctness.

## Example test matrix

| Payment status | Created after cutoff | Expected |
|---|---|---|
| Paid | Yes | Include |
| Paid | No | Exclude |
| Unpaid | Yes | Exclude |
| Unpaid | No | Exclude |

Also test null values, timezone boundaries, duplicate rows, join multiplicity, and inclusive versus exclusive comparisons.

## Useful metrics

- Exact result-set accuracy.
- Predicate preservation rate.
- Predicate mutation sensitivity.
- Join correctness.
- Execution validity and timeout rate.
- Performance on unseen schemas and value distributions.

## Safety and implementation notes

Use read-only database credentials, statement timeouts, row limits, and schema allowlists when evaluating generated queries. Never execute untrusted SQL with production write privileges. Keep synthetic fixtures small and deterministic.

## Common pitfalls

- Using naturally occurring rows that hide missing filters.
- Checking SQL string similarity instead of query semantics.
- Ignoring NULL's three-valued logic.
- Failing to test date and timezone boundaries.
- Treating successful execution as proof of a correct answer.

## Practical exercise

Create an SQLite orders table and implement the four-row test matrix above. Compare a correct query with one that omits the date predicate. Then add tests for `NULL` dates and an exact cutoff timestamp.

## References

- [Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Text-to-SQL](https://arxiv.org/abs/1809.08887)
- [PICARD: Parsing Incrementally for Constrained Auto-Regressive Decoding](https://arxiv.org/abs/2109.05093)
- [SQLite SELECT documentation](https://www.sqlite.org/lang_select.html)

**Key takeaway:** Test the meaning of a generated query by making every requested condition observable, not merely by checking that SQL executes.