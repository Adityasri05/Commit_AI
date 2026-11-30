# Statistical Drift Detection for ML Systems

Drift monitoring checks whether production inputs or outcomes differ from development data. An alert is evidence of change, not proof that model quality has declined.

## Drift types

- Covariate drift: input distribution P(X) changes.
- Label shift: class prior P(Y) changes.
- Concept drift: relationship P(Y|X) changes.
- Prediction drift: output distribution changes; causes may include input, model, or traffic-mix changes.

Without labels, concept drift is difficult to confirm directly.

## Statistical measures

- PSI compares binned distributions and depends on bin choices.
- Kolmogorov-Smirnov compares continuous one-dimensional distributions.
- Chi-square compares categorical frequencies when expected counts are adequate.
- Jensen-Shannon divergence is a symmetric divergence.
- Wasserstein distance measures movement of probability mass.

Consider sample size, scale, and practical effect. Tiny shifts can be statistically significant with huge samples.

## Example

~~~python
from scipy.stats import ks_2samp

statistic, p_value = ks_2samp(reference_values, current_values)
print({"ks": statistic, "p_value": p_value})
~~~

A small p-value is evidence against equal distributions under test assumptions; it is not a business-impact score.

## Monitoring workflow

Establish a representative reference window. Compare production windows using consistent preprocessing. Monitor schema, missingness, cardinality, and freshness. Segment by relevant traffic groups. When labels arrive, evaluate task metrics and calibration against delayed ground truth. Investigate before retraining or rolling back.

Use minimum sample sizes, persistence windows, and multiple-testing controls. Account for seasonality and product launches. Do not confuse prediction drift with concept drift or automatically retrain on corrupted data.

Reference: https://docs.evidentlyai.com/
