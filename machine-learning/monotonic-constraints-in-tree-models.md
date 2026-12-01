# Monotonic Constraints in Tree-Based Models

In some prediction problems, domain knowledge gives a defensible direction for a feature's relationship with the prediction. For example, holding other inputs fixed, a higher debt-to-income ratio may be expected not to decrease a risk score.

A **monotonic constraint** tells a model that its prediction must not move in the opposite direction as a selected feature increases. This can improve consistency and make some models easier to reason about.

## What monotonicity means

For a feature x_j constrained to be increasing, the model should satisfy:

\[
x_j^{(a)}\leq x_j^{(b)}
\quad\Longrightarrow\quad
f(x_j^{(a)},x_{-j})\leq f(x_j^{(b)},x_{-j})
\]

Here x_-j represents all other features held fixed. A decreasing constraint reverses the inequality. An unconstrained feature has no monotonic direction imposed.

The constraint applies to the model's prediction, not automatically to a causal effect or to the real-world relationship.

## When it can help

- Risk models with well-established directional rules.
- Pricing or demand models where a directional response is required by policy.
- Credit or operational models where non-intuitive reversals need investigation.
- Smaller tabular datasets where constraints can reduce implausible flexibility.

Constraints should come from domain knowledge, policy, or a validated requirement—not from a guess made after inspecting favorable model outputs.

## Scikit-learn example

~~~python
from sklearn.ensemble import HistGradientBoostingRegressor

# Feature order: [income, debt_ratio, account_age]
# +1 = increasing, -1 = decreasing, 0 = unconstrained.
model = HistGradientBoostingRegressor(
    max_iter=250,
    learning_rate=0.06,
    max_leaf_nodes=15,
    monotonic_cst=[1, -1, 0],
    random_state=42,
)
model.fit(X_train, y_train)

predictions = model.predict(X_test)
~~~

The direction above is only illustrative. Confirm the feature order matches the constraint vector exactly. Check the documentation for the installed scikit-learn version and the estimator's support for monotonic constraints.

## Validation

1. Define each constrained feature and the expected direction before fitting.
2. Verify the constraint vector is aligned with the final transformed feature matrix.
3. Compare constrained and unconstrained models on the same train/validation split.
4. Measure predictive quality, calibration where relevant, and subgroup errors.
5. Probe predictions while changing one constrained feature and holding others fixed.
6. Review cases where constraints create large errors or unexpected interactions.

A monotonic constraint does not guarantee fairness, calibration, robustness, or causal validity. It only enforces a directional property of the fitted prediction function.

## Important limitations

- **Incorrect domain assumptions:** a wrong constraint can force systematic bias.
- **Correlated features:** changing one variable while holding correlated variables fixed may describe unrealistic combinations.
- **Feature transformations:** one-hot encoding, splines, and derived features can complicate the interpretation of a constraint.
- **Interactions:** a global monotonic direction may be too restrictive if the relationship changes across important contexts.
- **Target meaning:** a higher score may represent higher risk, better outcome, or something else; define the direction carefully.

## Practice

Train a gradient-boosted model to predict a synthetic risk score. Constrain debt ratio to be non-decreasing and account age to be non-increasing only if those directions are built into the data-generating process. Plot partial dependence and compare error with an unconstrained baseline.

## References

- [Scikit-learn: Monotonic constraints](https://scikit-learn.org/stable/modules/ensemble.html#monotonic-constraints)
- [XGBoost: Monotonic Constraints](https://xgboost.readthedocs.io/en/stable/tutorials/monotonic.html)

**Key takeaway:** Monotonic constraints encode a directional rule in the prediction function. They are useful only when the rule is justified, correctly mapped to features, and validated against real performance.
