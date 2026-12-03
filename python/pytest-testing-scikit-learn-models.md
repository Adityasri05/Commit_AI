# Testing Machine Learning Code with pytest

Model metrics alone do not catch broken preprocessing, incorrect feature ordering, serialization failures or API regressions. Tests make ML systems safer to refactor and deploy.

## Test layers
- Unit tests for deterministic transformations, feature names, null handling and metrics.
- Property tests for output shape, finite values and probability sums.
- Integration tests for preprocessing + model + serialization + API.
- Regression tests on small versioned fixtures using numerical tolerances.
- Data tests for schema, ranges and split integrity.

## Example
```python
import numpy as np
from sklearn.linear_model import LogisticRegression

def test_classifier_probability_contract():
    X = np.array([[0.0], [1.0], [2.0], [3.0]])
    y = np.array([0, 0, 1, 1])
    model = LogisticRegression().fit(X, y)
    probs = model.predict_proba([[0.5], [2.5]])
    assert probs.shape == (2, 2)
    assert np.isfinite(probs).all()
    np.testing.assert_allclose(probs.sum(axis=1), 1.0)
```

Run `pytest -q`. In a real project, test the saved artifact and exact preprocessing pipeline, not only a freshly fitted toy estimator.

## Avoid flaky tests
Seed randomness where appropriate, use tolerance-based assertions and keep fixtures small. Do not require a stochastic model to emit one exact output. Pin dependencies for reproducibility.

## References
- pytest: https://docs.pytest.org/
- scikit-learn common pitfalls: https://scikit-learn.org/stable/common_pitfalls.html
