# Slowly Changing Dimensions for ML Features

## Why history matters
Customer segment, product category, account status and region change over time. Overwriting current values destroys historical context and can leak future information into training examples.

Slowly changing dimensions (SCD) are warehouse patterns for retaining attribute history.

## Common types
- **Type 1:** overwrite old value; history is lost.
- **Type 2:** add a row per change with validity start/end timestamps and a surrogate key.
- **Type 3:** retain limited previous values in extra columns.

For time-aware ML training, Type 2 is useful because a feature can be reconstructed as it was valid at prediction time.

## As-of join
```sql
SELECT f.example_id, d.customer_segment
FROM prediction_facts f
JOIN customer_dimension d
  ON f.customer_id = d.customer_id
 AND f.prediction_time >= d.valid_from
 AND f.prediction_time <  d.valid_to;
```

Use a documented convention for open-ended validity and ensure intervals do not overlap for a business key.

## Data-quality checks
- no overlapping validity intervals per key;
- exactly one applicable row for each eligible fact;
- valid_from precedes valid_to;
- late corrections have an audit trail;
- timezone and timestamp precision are consistent.

## Pitfalls
- Joining to today's dimension value leaks future information into historical examples.
- Inclusive end timestamps can double-match boundaries.
- Late corrections may require rebuilding affected training snapshots.
- Warehouse validity time may differ from when a source system first knew a value.

## Further reading
- Kimball Group, SCD techniques: https://www.kimballgroup.com/2008/08/slowly-changing-dimensions/
- Feast point-in-time joins: https://docs.feast.dev/getting-started/concepts/point-in-time-joins

**Practice:** Build a Type 2 customer table and test an as-of join at the exact boundary of two dimension versions.