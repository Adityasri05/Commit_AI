# Data Validation and Schema Evolution for ML

Data validation checks whether incoming datasets satisfy assumptions required by training and inference. Schema evolution is the controlled handling of new, renamed, removed, or retyped fields and changed semantics.

## Four validation layers

1. Structural: required columns, types, nullability, nested structure.
2. Statistical: ranges, distributions, category frequencies, uniqueness, freshness.
3. Semantic: business invariants such as non-negative amounts and valid timestamps.
4. Cross-field: relationships such as start_time <= end_time.

A dataset can pass a schema check and still be invalid because its meaning changed.

## Example with pandas

~~~python
import pandas as pd

def validate_orders(df):
    required = {"order_id", "amount", "created_at"}
    missing = required - set(df.columns)
    if missing:
        raise ValueError(f"Missing columns: {sorted(missing)}")
    if df["order_id"].isna().any() or df["order_id"].duplicated().any():
        raise ValueError("order_id must be present and unique")
    if (df["amount"] < 0).any():
        raise ValueError("amount cannot be negative")
    dates = pd.to_datetime(df["created_at"], errors="coerce", utc=True)
    if dates.isna().any():
        raise ValueError("Invalid created_at timestamps")
~~~

Production contracts should define timezone, currency, precision, and missing-value policies explicitly.

## Compatibility

Adding an optional field is often backward-compatible if consumers tolerate unknown fields. Adding a required field can break old producers. Renaming/removing fields is breaking without migration. Type widening may affect precision. Semantic changes can break consumers even if physical types stay the same.

Version contracts, document migration windows, and use dual-read/write only with clear consistency rules.

## ML-specific checks

Test training-serving parity, label delay, point-in-time correctness, drift, and historical backfills. Store validation results with dataset version, partition, code version, and timestamp. Separate hard failures from warnings and assign owners. Never silently coerce malformed data into plausible values.

Tools: https://pandera.readthedocs.io/ and https://docs.greatexpectations.io/
