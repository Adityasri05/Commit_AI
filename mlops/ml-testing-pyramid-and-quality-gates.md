# The ML Testing Pyramid and Quality Gates

Machine-learning systems need tests for both software behavior and statistical behavior. A useful testing pyramid puts many fast, deterministic checks at the bottom and fewer expensive end-to-end checks at the top.

The goal is not to prove that a model is correct for every possible input. It is to catch known classes of failure before they reach users.

## 1. Unit tests: test small deterministic functions

Test preprocessing, feature calculations, label transformations, metric implementations, and post-processing independently.

~~~python
def make_ratio(numerator, denominator):
    if denominator == 0:
        return 0.0
    return numerator / denominator

def test_make_ratio_handles_zero():
    assert make_ratio(3, 0) == 0.0

def test_make_ratio_calculates_value():
    assert make_ratio(6, 2) == 3.0
~~~

Keep functions pure where possible. Pure transformations are easier to test with small fixtures and edge cases.

## 2. Data and schema tests

Check that incoming data satisfies the assumptions made by the pipeline:

- Required columns and compatible types exist.
- IDs are unique where uniqueness is required.
- Values fall within valid ranges.
- Null rates and category distributions are within expected bounds.
- Timestamps and label windows follow the intended rules.
- Train and evaluation splits do not share prohibited entities or future information.

A schema-valid dataset can still be statistically wrong, so combine structural checks with distribution and domain checks.

## 3. Feature and model behavior tests

Test feature order, missing-value behavior, output shape, probability ranges, and model signatures. Use carefully chosen behavioral properties such as invariance to irrelevant input changes or monotonic behavior when the domain requires it.

Do not encode arbitrary expectations about exact floating-point outputs across different hardware. Use numerical tolerances and document nondeterminism.

For model quality, evaluate on a protected, versioned dataset and compare against a baseline. Use task-specific metrics and slices; one aggregate score can hide failures for important groups.

## 4. Integration tests

Exercise the complete path through the feature pipeline, model loader, API, and storage dependencies. Use a small test model or fixture so the test remains fast and predictable.

Check malformed requests, missing features, model-version mismatches, timeouts, and dependency failures.

## 5. Deployment and operational tests

Before promotion, verify that the container starts, the model loads, health and readiness checks behave correctly, and a representative request succeeds. Load tests should measure latency percentiles, throughput, memory, and error rates under realistic concurrency.

## Quality gates

A release pipeline can require:

1. Code style, type checks, and dependency/security checks pass.
2. Unit and schema tests pass.
3. Feature and inference contracts remain compatible.
4. Candidate model quality meets pre-agreed thresholds on a fixed evaluation set.
5. Important slices and safety cases show no unacceptable regression.
6. Integration and smoke tests pass.
7. A rollback artifact and model lineage are available.

Thresholds must be defined for the actual product. A universal accuracy or latency threshold is not meaningful across all ML tasks.

## Avoid flaky ML tests

- Use small, versioned fixtures for unit and integration tests.
- Fix random seeds where practical, but do not assume every GPU operation is deterministic.
- Compare floating-point outputs with tolerances.
- Separate fast pull-request checks from expensive training and evaluation jobs.
- Version the evaluation data and document any changes.
- Avoid tests that rely on live third-party APIs unless they are isolated and explicitly scheduled.

## Common pitfalls

- Testing only that training completes without checking the resulting model.
- Running evaluation on data used to tune the model.
- Using a single metric threshold for every dataset slice.
- Writing exact-value tests for nondeterministic training runs.
- Letting integration tests replace small unit tests.
- Failing to test the deployed artifact rather than only the in-memory model.

## Practice

Create a small ML repository with pytest tests for preprocessing, a data schema, model output shape, and an API endpoint. Add a CI workflow that runs fast tests on every pull request and a separate evaluation job on a fixed dataset before model promotion.

## References

- [Google: Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [scikit-learn: Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [pytest documentation](https://docs.pytest.org/en/stable/)

**Key takeaway:** Test ML systems at multiple levels: code, data, features, model behavior, integration, and operations. Keep fast checks frequent and make expensive quality gates reproducible.
