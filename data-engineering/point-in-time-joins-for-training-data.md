# Point-in-Time Joins for Leakage-Safe Training Data

Many ML features change over time: account balance, recent activity, inventory, or customer status. When building a historical training row, the feature value must be the value that was available at the prediction timestamp—not the latest value visible today.

A **point-in-time join** reconstructs what the system could have known at a historical moment. It prevents future information from leaking into training features.

## Two timestamps to distinguish

- **Event time:** when something happened in the real world.
- **Availability / ingestion time:** when the feature became available to the prediction system.

A late-arriving event may have an old event timestamp but only become available later. For realistic replay, use the timestamp that matches the information boundary of the production system.

## Example

Suppose a transaction occurred at 10:00 but arrived in the feature pipeline at 10:20. A prediction made at 10:10 must not use it. A prediction at 10:30 may use it, depending on feature computation and freshness guarantees.

A safe feature record often stores entity_id, feature_value, event_time, available_at, and source/version metadata.

## SQL pattern

```sql
SELECT
    p.example_id,
    p.entity_id,
    p.prediction_time,
    f.account_balance
FROM prediction_examples AS p
LEFT JOIN LATERAL (
    SELECT account_balance
    FROM account_features AS f
    WHERE f.entity_id = p.entity_id
      AND f.available_at <= p.prediction_time
    ORDER BY f.available_at DESC
    LIMIT 1
) AS f ON TRUE;
```

This pattern selects the latest feature record available by the prediction time. Adapt syntax for your database and handle ties deterministically with a version or sequence column.

## Validity intervals

Some features are naturally represented with valid_from and valid_to intervals. A join can require:

    valid_from <= prediction_time < valid_to

The interval convention must be consistent, especially at boundaries. If records can be corrected retroactively, preserve system-time history as well as business-valid time.

## Validation checks

- No selected feature has available_at after prediction_time.
- Every training row uses the correct entity key.
- Duplicate timestamps have deterministic tie-breaking.
- Missing historical values follow the same policy as production.
- Backfills do not silently overwrite historical availability.
- Feature definitions and transformations are versioned.

## Common pitfalls

- Joining historical examples to a current-state dimension table.
- Filtering on event_time while ignoring when the event arrived.
- Using a rolling aggregate computed with future rows.
- Losing historical versions during upserts.
- Treating a late correction as if it had been known earlier.

## Practice

Create a small event table with event_time and available_at. Build examples at several prediction times and prove that no feature arriving later is included. Add a late-arriving event and compare event-time-only logic with availability-aware logic.

## References

- [Feast: Point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins)
- [Google Cloud: Feature Store overview](https://cloud.google.com/vertex-ai/docs/featurestore/latest/overview)

**Key takeaway:** Historical training data must reproduce the information available at prediction time. A correct point-in-time join is a core defense against temporal leakage.