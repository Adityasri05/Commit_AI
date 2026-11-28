# Spatial Cross-Validation and Geospatial Leakage

Random train/test splitting assumes held-out examples are sufficiently independent of training examples for the intended deployment setting. Geospatial data often violates this assumption: nearby observations share weather, infrastructure, land use, population, or measurement conditions.

A random split can produce an optimistic score when the real goal is to predict in new locations.

## Why spatial dependence matters

Spatial autocorrelation means nearby observations tend to be more similar than distant observations. Examples include house prices in neighboring streets, crop yield measurements from nearby fields, pollution sensors in the same city, and satellite pixels from overlapping scenes.

If points from the same region appear in both train and test sets, the model may exploit local patterns that will not be available in a new region.

## Choose a split that matches deployment

- **Random split:** Useful when future examples are randomly drawn from the same spatial population and local dependence is not a concern. Often a poor proxy for geographic transfer.
- **Spatial block cross-validation:** Divide the area into blocks and hold out complete blocks. Block size should reflect spatial correlation and the distance over which the model must generalize.
- **Leave-one-region-out:** Hold out an entire city, watershed, farm, or administrative region. This tests transfer to a new region, but performance may vary greatly by region.
- **Buffered spatial split:** Exclude training observations within a buffer around held-out points. Choose the buffer using domain knowledge or spatial analysis, not by maximizing the test score.
- **Spatial-temporal split:** Hold out later periods and geographic regions when deployment requires prediction in new places at future times.

## Practical design checklist

1. Define the prediction geography and time horizon.
2. Map locations and inspect clusters, repeated measurements, and overlapping imagery.
3. Identify features that encode location, such as coordinates, region IDs, or spatial aggregates.
4. Decide whether the test should represent new points, neighborhoods, or entirely new regions.
5. Construct spatial blocks or groups before model fitting.
6. Fit preprocessing and feature engineering using training folds only.
7. Keep spatially derived target statistics inside each training fold.
8. Report metrics by region as well as overall.

Coordinates are not inherently leakage. They are legitimate features when location is available at prediction time. Leakage occurs when the split or feature construction allows information from held-out geography or target labels to influence training.

## Example with grouped regions

~~~python
from sklearn.model_selection import GroupKFold, cross_validate
from sklearn.ensemble import RandomForestRegressor

# X and y contain observations; region_id assigns each row to a region.
cv = GroupKFold(n_splits=5)
model = RandomForestRegressor(
    n_estimators=300, min_samples_leaf=3,
    random_state=7, n_jobs=-1
)
scores = cross_validate(
    model, X, y, groups=region_id, cv=cv,
    scoring=("neg_mean_absolute_error", "r2")
)
print("MAE:", -scores["test_neg_mean_absolute_error"].mean())
print("R2:", scores["test_r2"].mean())
~~~

GroupKFold prevents region overlap, but does not create geographically balanced or distance-aware blocks by itself. Build groups to match the spatial question and inspect each fold on a map.

## Metrics and uncertainty

Report MAE or RMSE for continuous outcomes, classification metrics for categorical outcomes, and per-region variation. Confidence intervals should respect spatial dependence; a naive row-level bootstrap may understate uncertainty. Consider resampling regions or blocks when those are the independent deployment units.

## Common pitfalls

- Using random splits for a new-region deployment claim.
- Creating spatial aggregates using all labels before cross-validation.
- Choosing block size after repeatedly checking test performance.
- Reporting only a pooled metric that hides weak regions.
- Ignoring repeated observations from the same site or sensor.
- Treating spatial cross-validation as a guarantee against every form of leakage.

## Practice

Use a public geospatial dataset with coordinates and a continuous target. Compare random splitting, region-grouped splitting, and buffered blocks. Plot the folds and report the performance gap. Explain which split best represents deployment.

## References

- [Roberts et al. (2017): Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure](https://doi.org/10.1111/ecog.02881)
- [scikit-learn: GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html)

**Key takeaway:** Validation geography must match deployment geography. A realistic spatial split is often more informative than a larger random test set.