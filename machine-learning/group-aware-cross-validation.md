# Group-Aware Cross-Validation and Leakage Prevention

Random row splitting assumes examples are independent. That fails when many rows belong to the same patient, customer, device, author, household, or session. Related records in both training and validation sets let a model exploit entity-specific patterns instead of learning relationships that generalize.

## When groups matter
Examples include repeated medical visits from one patient, transactions from one customer, images from one physical object, sensor readings from one device, and documents from one author. The split unit should match the unit expected to be unseen at deployment.

## Common strategies
- GroupShuffleSplit holds out complete groups for one or more holdout evaluations.
- GroupKFold keeps each group in exactly one validation fold.
- StratifiedGroupKFold attempts to preserve class proportions while keeping groups intact.
- Leave-one-group-out evaluates generalization to each held-out group and can be expensive.

A group split is not automatically a time split. If deployment predicts future outcomes, respect chronology too.

## Scikit-learn example
```python
from sklearn.model_selection import GroupKFold, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipeline = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))
cv = GroupKFold(n_splits=5)
scores = cross_val_score(
    pipeline, X, y, groups=customer_id, cv=cv, scoring="roc_auc"
)
print(scores.mean(), scores.std())
```

Keep preprocessing inside the pipeline so scalers and imputers are fitted only on each training fold.

## Verify group separation
```python
for train_idx, valid_idx in cv.split(X, y, groups=customer_id):
    assert set(customer_id[train_idx]).isdisjoint(
        set(customer_id[valid_idx])
    )
```

## Pitfalls
- Splitting rows before grouping related entities.
- Including an identifier that leaks identity.
- Ignoring class imbalance when groups have very different sizes.
- Reporting only the mean while hiding fold-to-fold variability.

## Practice
Compare ordinary K-fold with GroupKFold on repeated-customer data. Measure the performance gap and investigate whether a random split exploited customer-specific information.

## References
- [Scikit-learn grouped cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html#cross-validation-iterators-for-grouped-data)
- [GroupKFold API](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html)

**Key takeaway:** Split at the level of independence required by deployment, not merely at the row level.