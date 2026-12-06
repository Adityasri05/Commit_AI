# Bayesian Optimization for Hyperparameter Tuning

Bayesian optimization searches expensive black-box objectives using a probabilistic surrogate. Instead of evaluating every configuration, it uses previous trials to choose promising experiments.

## Components
1. **Search space:** ranges and types (log-scaled learning rate, integer depth, categorical optimizer).
2. **Surrogate:** predicts objective values and uncertainty. Gaussian processes suit smaller spaces; tree-based surrogates handle mixed spaces.
3. **Acquisition:** balances exploration and exploitation.
4. **Evaluation:** train and validate a candidate, then update the surrogate.

Expected Improvement and Upper Confidence Bound are common acquisition functions. Use a fixed evaluation protocol; noisy scores may require repeated trials or robust aggregation.

## Optuna example
```python
import optuna

def objective(trial):
    lr = trial.suggest_float("lr", 1e-5, 1e-1, log=True)
    depth = trial.suggest_int("max_depth", 2, 12)
    model = make_model(learning_rate=lr, max_depth=depth)
    return evaluate_on_validation(model)

study = optuna.create_study(direction="maximize")
study.optimize(objective, n_trials=50)
print(study.best_params, study.best_value)
```
Replace helper functions with a reproducible pipeline. Never use the test set inside the objective.

## Practical improvements
Use pruning/early stopping for unpromising trials. Parallelize carefully: too many simultaneous suggestions can reduce sequential information gain. Record code, data and environment versions. Compare against random search under the same compute budget.

## Pitfalls
A sophisticated optimizer cannot fix a leaking or noisy validation split. Repeated tuning to one validation set overfits selection. Include training cost or inference latency as constraints when relevant.

## References
- [Optuna](https://optuna.readthedocs.io/)
- Snoek et al., [Practical Bayesian Optimization](https://arxiv.org/abs/1206.2944).