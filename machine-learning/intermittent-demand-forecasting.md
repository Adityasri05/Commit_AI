# Intermittent Demand Forecasting

## What makes demand intermittent?

Some products have many zero-demand periods and occasional non-zero orders: spare parts, specialist medicines, and low-volume inventory are common examples. Standard seasonal models can struggle because the main challenge is not only predicting magnitude; it is estimating when demand occurs.

First distinguish true zeros from missing observations, stockouts, and censored sales. A stockout is not evidence of zero customer demand.

## Croston's method

Croston's method separately smooths:

- non-zero demand sizes, \(z_t\);
- intervals between non-zero demands, \(p_t\).

When demand occurs, update both smoothed quantities using a smoothing factor \(\alpha\):

\[
\hat z_t=\alpha z_t+(1-\alpha)\hat z_{t-1}
\]
\[
\hat p_t=\alpha p_t+(1-\alpha)\hat p_{t-1}
\]

The forecast rate is \(\hat y=\hat z/\hat p\). Between demand events, estimates are generally held constant. Croston's estimator has known bias; variants such as Syntetos–Boylan Approximation (SBA) apply a correction.

## Simple implementation sketch

```python
def croston(values, alpha=0.1):
    if not 0 < alpha <= 1:
        raise ValueError("alpha must be in (0, 1]")
    if any(v < 0 for v in values):
        raise ValueError("demand cannot be negative")

    nonzero = [(i, v) for i, v in enumerate(values) if v > 0]
    if not nonzero:
        return 0.0

    first_i, first_size = nonzero[0]
    size, interval = float(first_size), float(first_i + 1)
    last_i = first_i

    for i, value in nonzero[1:]:
        gap = i - last_i
        size = alpha * value + (1 - alpha) * size
        interval = alpha * gap + (1 - alpha) * interval
        last_i = i

    return size / interval
```

This compact teaching implementation uses the first observed gap as initialization. Production implementations should document initialization, horizon behavior, and any SBA correction.

## Evaluation

Use rolling-origin time splits. Compare against zero, seasonal-naive, moving-average, Croston, SBA, and an intermittent-demand method such as TSB. Evaluate at the replenishment horizon, not only one-step ahead.

MAE and RMSE can be misleading across products with very different scales. Consider scaled errors and inventory outcomes such as service level, stockout cost, and holding cost. Avoid MAPE when actual demand can be zero.

## Common pitfalls

- Treating stockout periods as observed zero demand.
- Randomly shuffling time series into train and test sets.
- Choosing smoothing parameters on the final test period.
- Forecasting demand rate but ignoring lead time and review policy.
- Reporting only an aggregate metric that hides poor performance on rare items.

## Practice

Create a sparse monthly series with known non-zero demand sizes. Compare Croston and SBA forecasts with a seasonal-naive baseline using rolling-origin evaluation.

## References

- [Croston (1972), Forecasting and stock control for intermittent demands](https://doi.org/10.1057/jors.1972.50)
- [Syntetos & Boylan (2005), The accuracy of intermittent demand estimates](https://doi.org/10.1016/j.ijpe.2004.06.019)
