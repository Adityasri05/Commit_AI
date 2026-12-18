# Decision-Focused Learning for Downstream Utility

Many ML projects optimize a prediction metric even though predictions are only an input to a later decision. Decision-focused learning trains or selects a predictor with the quality of that downstream decision in mind.

## Prediction loss versus decision quality

Suppose a retailer predicts demand and then chooses an order quantity. A model with lower mean squared error is not automatically the model that produces the lowest inventory cost: errors near a stockout boundary may be much more expensive than equally sized errors elsewhere.

A decision pipeline can be written as:

1. Predict an uncertain quantity or state.
2. Feed the prediction into an optimizer or policy.
3. Apply the chosen action in the real environment.
4. Measure the actual utility or cost of that action.

The relevant objective is expected downstream loss, not necessarily prediction error alone.

## A simple inventory example

Let demand be D, order quantity be q, underage cost be c_u, and overage cost be c_o. A common newsvendor cost is:

`C(q,D)=c_u\max(D-q,0)+c_o\max(q-D,0)`

The optimal order quantity is the demand quantile at probability `c_u/(c_u+c_o)`. This illustrates why predicting only the conditional mean may be insufficient when costs are asymmetric.

## Practical workflow

- Define the action space, constraints, and business utility before model training.
- Build a transparent baseline using a conventional predictive model plus a decision optimizer.
- Evaluate on held-out periods using realized decision cost, regret, and constraint violations.
- If gradients through the optimizer are available, consider differentiable optimization; otherwise use surrogate losses, black-box search, or predict-then-optimize comparisons.
- Keep a conventional prediction metric as a diagnostic, not the sole success criterion.

## Pitfalls

- Optimizing a proxy that does not match real operational costs.
- Evaluating decisions with information that would not have been available at decision time.
- Ignoring hard constraints, uncertainty, or distribution shift.
- Reporting average utility while hiding rare but severe failures.

## Exercise

Compare two demand models with similar MAE but different bias near high-demand days. Use the same inventory optimizer and compare stockout cost, excess inventory cost, and total cost on a chronological test set.

## Further reading

- Elmacht`b et al., *A Practical Guide to Decision-Focused Learning* (survey literature).
- Amos and Kolter, *OptNet: Differentiable Optimization as a Layer in Neural Networks* (ICML 2017).