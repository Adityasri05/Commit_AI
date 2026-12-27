# Auditing Agent-Generated Data Integration Pipelines

Coding agents can produce complete data integration pipelines, but a large generated implementation may hide which established techniques it uses, which alternatives it discarded, and where correctness assumptions live. Reviewers need more than a successful run: they need an understandable map from business requirements to transformations and tests.

## Decompose by data responsibility

For each pipeline, identify functional units such as source discovery, schema matching, entity resolution, normalization, deduplication, joins, conflict resolution, validation, and output publication. For every unit, document:

- input and output schemas;
- keys and cardinality assumptions;
- transformation technique and rationale;
- null, duplicate, and conflict behavior;
- expected complexity and operational limits;
- invariants and tests;
- source code location and dependency versions.

This makes a generated pipeline reviewable without assuming its implementation is correct.

## Example: customer data integration

Suppose CRM records and billing records must be linked. A pipeline might normalize email and phone fields, block candidate pairs by a stable key, compute similarity features, score candidate matches, apply a threshold, and send ambiguous pairs for review.

The audit should ask: Can one CRM record match multiple billing records? Are missing emails treated as disagreement or unknown? Is normalization locale-aware? Does the matching threshold have a validation set? Can a reviewer trace a merged record back to its source rows?

## Validation strategy

Use layered checks:

1. **Schema checks:** required columns, types, nullability, and allowed values.
2. **Key checks:** uniqueness where expected and explicit many-to-many handling.
3. **Conservation checks:** row counts and aggregate totals before and after transformations.
4. **Referential checks:** no unexplained orphan records.
5. **Semantic checks:** known entity pairs, conflict cases, and edge-case fixtures.
6. **Reproducibility checks:** same versioned inputs and configuration produce equivalent outputs.

For joins, estimate cardinality before materializing large results. For entity resolution, report precision and recall on a labeled sample, not only the number of merged records.

## Review artifact

Generate a pipeline map that links each functional unit to source files, transformation names, assumptions, tests, and data lineage. Include an explicit list of alternatives the agent considered only when that information is available in its trace; never infer discarded approaches from final code alone.

## Common failure modes

- Overly broad joins that multiply rows.
- Hidden fuzzy matching thresholds.
- Use-case-specific code that duplicates standard transformations.
- Loss of provenance during aggregation or deduplication.
- Tests that validate only successful examples.
- Large generated diffs with no architecture summary.

## Practice

Build a small pipeline joining two public CSV datasets with inconsistent names and identifiers. Ask a coding assistant to implement it, then manually annotate its stages. Add duplicate, missing-key, and conflicting-record fixtures. Compare the generated pipeline's output to a simple reference implementation.

## References

- Peeters, Steiner & Bizer, *Agentic Data Integration: Towards Understanding Agent-generated Code* (arXiv:2612.28639, 17 Dec 2026): https://arxiv.org/abs/2612.28639
- Great Expectations: https://docs.greatexpectations.io/
- OpenLineage: https://openlineage.io/

**Key takeaway:** Generated data pipelines should be reviewed as data systems—with explicit transformations, invariants, lineage, and measurable quality—not merely as code that executes.