# Efficient pandas: Vectorization and GroupBy Patterns

Pandas is convenient for tabular ML preparation, but row-by-row Python loops often become a bottleneck. Vectorized operations and well-designed groupby pipelines are usually faster and clearer.

## 1. Prefer vectorized expressions
```python
import pandas as pd

df = pd.DataFrame({"price": [100, 80, 120], "quantity": [2, 3, 1]})
df["revenue"] = df["price"] * df["quantity"]
```
This is preferable to iterating with `iterrows()` and assigning one row at a time.

## 2. GroupBy: aggregate vs transform
```python
orders = pd.DataFrame({
    "customer": ["A", "A", "B", "B"],
    "amount": [10, 20, 7, 13],
})
summary = orders.groupby("customer")["amount"].agg(
    total="sum", average="mean", count="size"
)
orders["customer_mean"] = (
    orders.groupby("customer")["amount"].transform("mean")
)
```
- `agg` reduces each group to summary rows.
- `transform` returns values aligned to original rows.
- `filter` keeps or removes whole groups based on a condition.

## 3. Avoid leakage
A customer statistic computed using the entire dataset can leak future information into historical training rows. For time-dependent features, use only events available before the prediction timestamp and validate with temporal splits.

## 4. Performance habits
Select required columns before expensive operations; use categorical dtype for repeated low-cardinality strings where appropriate; avoid unnecessary copies and repeated merges; prefer built-in GroupBy operations over Python `apply`; measure memory and runtime on representative data.

## 5. Pitfalls
Understand GroupBy behavior for null keys and sorting. Integer downcasting can overflow. Use explicit `loc` rather than ambiguous chained assignment. Vectorization does not make an algorithm leakage-safe or correct.

## References
- pandas GroupBy guide: https://pandas.pydata.org/docs/user_guide/groupby.html
- pandas performance guide: https://pandas.pydata.org/docs/user_guide/enhancingperf.html

**Practice:** replace a row-wise feature loop with vectorized and GroupBy code, then compare outputs and benchmark runtime on larger synthetic data.
