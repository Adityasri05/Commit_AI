# Learning with Delayed Feedback and Label Maturity

In many real systems, the target is not known immediately after a prediction. Fraud outcomes may take weeks to confirm, loan defaults take months, and customer retention can only be measured after a future observation window.

This creates a distinction between a recent prediction and a mature training label.

## Why delay matters

Imagine a model predicts whether a transaction is fraudulent. A transaction from yesterday may be marked “not fraud” simply because no investigation has finished. Treating this provisional state as a true negative introduces label noise and can make recent model performance look artificially good.

Define:
- **Event time:** when the prediction or underlying event occurred.
- **Label availability time:** when the target becomes observable.
- **Maturity window:** the period required before a label is considered sufficiently complete.

A training example should be included only when its label was available at the simulated training cutoff.

## Build a time-correct dataset

For each row, store at least `prediction_time`, `label_available_at`, and `label`. At a training cutoff T, include examples satisfying:

`prediction_time < T` and `label_available_at <= T`

The second condition prevents future outcomes from leaking into historical training. For metrics, evaluate only cohorts whose outcome window has matured, and report the excluded recent cohort separately.

## Operational strategies

1. **Mature-cohort training:** train only on fully observed labels.
2. **Delayed evaluation:** compute final metrics after the agreed label window.
3. **Provisional monitoring:** track early indicators separately from final quality.
4. **Survival or censoring-aware methods:** when time-to-event and incomplete follow-up are central, model censoring explicitly rather than forcing an early binary label.
5. **Replay simulation:** reproduce what the pipeline could actually have known at each historical date.

## Pitfalls

- Counting “not yet observed” as a negative.
- Randomly splitting rows when labels arrive over time.
- Comparing a mature historical cohort with an immature current cohort.
- Using eventual labels in a backtest that claims to simulate past decisions.

## Exercise

Create a transaction dataset with event and label-availability timestamps. Simulate weekly retraining and verify that no training row uses a label that arrived after the simulated cutoff.

## Further reading

- Survival analysis and right censoring.
- Delayed-feedback learning in online advertising and fraud detection.
- Google’s Rules of ML: data freshness and training-serving consistency.