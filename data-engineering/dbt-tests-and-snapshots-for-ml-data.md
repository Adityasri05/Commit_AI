# dbt Tests and Snapshots for ML Data Pipelines

dbt expresses transformations as version-controlled SQL models and tests assumptions about analytical data. For ML, it creates a transparent layer between raw events and feature datasets.

## Tests that protect features
- `not_null`: required feature keys and timestamps exist.
- `unique`: primary keys are not duplicated.
- `relationships`: foreign keys refer to known entities.
- `accepted_values`: categorical fields stay within a defined domain.

Add custom tests for business invariants, such as non-negative quantities or timestamps not in the future. Schema tests do not prove a feature is leakage-free; temporal correctness needs dedicated checks.

## Example YAML
```yaml
version: 2
models:
  - name: customer_features
    columns:
      - name: customer_id
        data_tests:
          - not_null
          - unique
      - name: order_count_30d
        data_tests:
          - not_null
```

## Snapshots
dbt snapshots preserve changes to mutable records using timestamp or check strategies. They can support historical reconstruction, but correctness depends on source update behavior and configuration. For point-in-time training, use the record version available at prediction time—not today's profile joined to yesterday's example.

## Workflow
1. Stage raw sources with explicit types and timestamps.
2. Build deterministic intermediate models.
3. Test keys, nullability, accepted values and temporal rules.
4. Snapshot mutable dimensions when historical versions matter.
5. Materialize training features with an explicit as-of timestamp.
6. Record code revision and source freshness with the dataset.

## Pitfalls
Define row grain before testing uniqueness. Snapshotting is not a substitute for immutable raw storage. Backfills can change historical outputs; version inputs and compare results.

## References
- [dbt data tests](https://docs.getdbt.com/docs/build/data-tests)
- [dbt snapshots](https://docs.getdbt.com/docs/build/snapshots).