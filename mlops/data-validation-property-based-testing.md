# Property-Based Testing for ML Data Pipelines

Example-based tests cover selected inputs. Property-based testing generates many inputs and checks invariants that should hold across the valid domain. It is useful for parsers, feature transforms and preprocessing.

## Useful invariants

- A valid normalization returns finite values.
- Sorting rows does not change order-independent aggregates.
- A filter never increases row count.
- Deterministic transforms return the same output for the same input/version.
- Train and inference preprocessing share fitted parameters.

## Hypothesis example

~~~python
from hypothesis import given, strategies as st

def minmax(values):
    lo, hi = min(values), max(values)
    if hi == lo:
        return [0.0 for _ in values]
    return [(x - lo) / (hi - lo) for x in values]

@given(st.lists(st.floats(
    allow_nan=False, allow_infinity=False, width=32
), min_size=1))
def test_minmax_range(values):
    result = minmax(values)
    assert all(0.0 <= x <= 1.0 for x in result)
~~~

For production, bound magnitudes and define empty, constant and missing-value behavior explicitly.

## Workflow and pitfalls

Write a domain-correct property, generate realistic and adversarial cases, inspect minimized counterexamples, then add regression examples. Weak properties provide false confidence. Floating-point comparisons need tolerances. Property tests complement business-rule and integration tests.

Reference: [Hypothesis documentation](https://hypothesis.readthedocs.io/)
