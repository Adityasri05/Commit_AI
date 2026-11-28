# Uplift Modeling and Heterogeneous Treatment Effects

A predictive model estimates who is likely to do something. An uplift model estimates whose outcome is likely to change because of an intervention. This distinction matters in marketing, education, public programs, and product experiments: a person with a high probability of purchasing may have purchased even without a discount.

## Potential outcomes and conditional effects

For unit i, define Y_i(1) as the outcome if treated, Y_i(0) as the outcome if untreated, and X_i as pre-treatment features.

The individual treatment effect is tau_i = Y_i(1) - Y_i(0), but only one potential outcome is observed for each unit. The conditional average treatment effect (CATE) is:

    tau(x) = E[Y(1) - Y(0) | X = x]

CATE describes an average effect for units with similar observed features. It is not a directly observed personal truth for each individual.

## Why a response model is not enough

Suppose two students are both predicted to pass with probability 0.9. Extra tutoring may have almost no effect for one student but a large effect for another. Ranking students only by predicted pass probability does not identify where tutoring creates the most benefit.

## Common approaches

### T-learner

Fit one outcome model on treated units and another on control units:

    tau_hat(x) = mu_hat_1(x) - mu_hat_0(x)

This is easy to understand, but each model may extrapolate in regions with little overlap between groups.

### S-learner

Fit one model with treatment as an input feature, then predict twice for each unit: once with treatment and once without. A flexible model may ignore treatment if its signal is weak.

### X-learner

Estimate treatment effects in each group, impute missing potential outcomes, then combine effect models. It can be useful when treatment and control group sizes differ, but assumptions and implementation details matter.

### Uplift trees and forests

These methods split the feature space to find groups with different treatment effects. Use honest or out-of-fold estimates to avoid selecting noise as heterogeneity.

## Data and identification

Randomized treatment assignment is especially useful because it supports exchangeability in expectation. For observational data, treatment assignment may depend on factors related to the outcome. You need a defensible causal design and assumptions such as conditional exchangeability, positivity, and consistency.

Use only features measured before treatment. Post-treatment behavior can leak the intervention's effect into the model.

## Evaluation

A standard accuracy score does not measure uplift quality. Use randomized holdout data when possible and evaluate uplift or Qini curves, area under the uplift curve (AUUC) with its convention documented, policy value under the targeting rule, incremental cost and benefit at a chosen treatment budget, and confidence intervals across randomization units or bootstrap samples.

Uplift curves depend on sorting and baseline conventions. State how the curve and area were calculated.

## From effect estimates to a policy

A policy may treat units when estimated incremental benefit exceeds treatment cost:

    treat if estimated benefit(x) * value_per_outcome > treatment_cost(x)

Also account for capacity, fairness, uncertainty, and potential harm. A high estimated uplift is not automatically a reason to intervene.

## Common pitfalls

- Training on observational data while assuming randomization.
- Using post-treatment features.
- Evaluating on the same data used to tune the model.
- Treating noisy individual effect predictions as certain.
- Ignoring treatment cost, capacity, and adverse outcomes.
- Optimizing a targeting policy without subgroup analysis.

## Practice

Use a synthetic randomized dataset with a known treatment effect that varies by one feature. Compare a T-learner and S-learner, evaluate uplift ranking on a held-out randomized sample, and inspect whether the learned policy finds the high-benefit group.

## References

- [Causal Inference: What If — Hernán and Robins](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/)
- [EconML documentation](https://econml.azurewebsites.net/)
- [CausalML documentation](https://causalml.readthedocs.io/)

**Key takeaway:** Uplift modeling targets incremental impact, not baseline response. Its usefulness depends on a credible treatment design and honest policy evaluation.