# Data Validation Gates for ML Pipelines

A model can fail even when code is unchanged: a source renames a column, changes units, introduces nulls or shifts categories. Data validation turns assumptions into executable checks.

## Layers
1. Schema: required columns, types and nullability.
2. Domain: ranges, units, enums and cross-field constraints.
3. Quality: null rate, uniqueness, duplicates and freshness.
4. Distribution: compare feature statistics to an appropriate reference.
5. Labels: allowed classes, balance and label delay.

## Pandas example
```python
import pandas as pd

def validate_orders(df: pd.DataFrame) -> None:
    required = {"order_id", "amount", "currency"}
    missing = required - set(df.columns)
    if missing:
        raise ValueError(f"Missing columns: {sorted(missing)}")
    if df["order_id"].isna().any() or df["order_id"].duplicated().any():
        raise ValueError("order_id must be present and unique")
    if (df["amount"].dropna() < 0).any():
        raise ValueError("amount cannot be negative")
    allowed = {"INR", "USD"}
    if not set(df["currency"].dropna()).issubset(allowed):
        raise ValueError("Unexpected currency")
```

Run deterministic checks on ingestion, deeper statistical checks before training, and request validation at serving time. Fail closed for critical schema violations; route suspicious drift to investigation rather than blocking every benign shift.

## Pitfalls
A broad range can hide a unit conversion bug. Reference distributions should be versioned and account for seasonality. Never use future labels to validate historical features. Log aggregate diagnostics without exposing personal data.

## References
- Great Expectations: https://docs.greatexpectations.io/
- TensorFlow Data Validation: https://www.tensorflow.org/tfx/data_validation/get_started
