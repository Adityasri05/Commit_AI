# Hierarchical Time Series Forecasting

## Why hierarchy matters
Many forecasts must add up across levels: product → category → store → region, or city → state → country. Independently trained forecasts often violate these accounting relationships. **Forecast reconciliation** adjusts them so aggregates are coherent.

## Workflow
1. Define a hierarchy and its summing matrix \(S\). Bottom-level values are \(b_t\); all-level values are \(y_t = S b_t\).
2. Produce base forecasts at one or more levels.
3. Reconcile base forecasts to satisfy the hierarchy.
4. Evaluate both forecast accuracy and coherence on rolling time-based splits.

A common reconciliation family is MinT (minimum trace). Given base forecast errors with covariance \(W\), a generalized least-squares reconciler is
\[
\tilde y = S(S^T W^{-1}S)^{-1}S^T W^{-1}\hat y.
\]
In practice, covariance estimation can be unstable; shrinkage or diagonal approximations are often used.

## Tiny example
If two product forecasts are 12 and 8 units, the category forecast should be 20. If the independently forecast category is 25, a reconciliation method distributes the five-unit discrepancy according to its error structure rather than silently accepting inconsistent totals.

## Evaluation
Use rolling-origin evaluation and report MAE/RMSE or business-weighted loss at each level. Also test coherence: every parent should equal the sum of its children (within numerical tolerance).

## Pitfalls
- Random train/test splitting leaks future information.
- Reconcile forecasts from different horizons only when their timestamps align.
- Do not assume bottom-up is always best; noisy low-level series can make aggregates worse.
- Estimate error covariance from genuine out-of-sample forecast errors.

## References
- Hyndman et al., *Forecasting: Principles and Practice*, hierarchical forecasting: https://otexts.com/fpp3/hierarchical.html
- Nixtla hierarchicalforecast documentation: https://nixtlaverse.nixtla.io/hierarchicalforecast/
