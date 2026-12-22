# Data Contracts and Safe Schema Evolution

A data contract is an explicit agreement between producers and consumers about a dataset's structure, meaning, quality, and delivery behavior. It prevents silent upstream changes from corrupting analytics and ML pipelines.

## What a contract specifies

- Field names, types, nullability, units, and allowed values.
- Semantic meaning, ownership, and sensitivity classification.
- Freshness, volume, and completeness expectations.
- Primary keys, uniqueness, and referential constraints.
- Compatibility policy and deprecation process.
- Delivery cadence and incident notification expectations.

A schema alone is not a complete contract: a numeric field may remain a float while its unit silently changes from dollars to cents.

## Schema evolution

Common changes include:

- **Backward-compatible:** Adding an optional field with a safe default, depending on consumer behavior.
- **Potentially breaking:** Renaming/removing a field, changing its type or meaning, or making a nullable field required.
- **Semantic breaking:** Keeping the same shape while changing units, definitions, or business logic.

Compatibility depends on whether old readers can process new data and whether new readers can process old data. State which direction the system promises.

## Safe rollout pattern

1. Publish the proposed schema and compatibility assessment.
2. Add the new field while preserving the old field.
3. Update and test consumers.
4. Backfill historical data if needed.
5. Monitor both old and new paths.
6. Deprecate the old field after consumers migrate.
7. Remove it only after an announced support window.

## Validation in pipelines

Use schema checks plus semantic checks: accepted ranges, uniqueness, freshness, distribution bounds, and cross-field invariants. Fail fast for critical violations; quarantine or route recoverable bad records rather than silently coercing them.

## ML-specific risks

A changed category encoding, unit, label definition, or null policy can create training-serving skew. Version feature definitions and transformations alongside model artifacts. Validate that historical training data and online inference use compatible semantics.

## Practice

Write a contract for a customer-events table. Include event timestamp, customer ID, currency amount, and event type. Propose one compatible and two breaking changes, then define tests and a migration plan.

## References

- [Open Data Contract Standard](https://github.com/bitol-io/open-data-contract-standard)
- [Great Expectations documentation](https://docs.greatexpectations.io/)

**Key takeaway:** Treat data meaning as an API. Version changes, validate semantics, and migrate producers and consumers deliberately.
