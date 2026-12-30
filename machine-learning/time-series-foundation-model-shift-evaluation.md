# Evaluating Time-Series Foundation Models Under Subject and Class Shift

A time-series model may perform well on familiar sensors or people but fail on a new device, patient, machine, or operating environment. Evaluation should separate generalization to unseen subjects from detection of classes absent during training.

## Define the shift axes
- **Subject shift:** test sequences come from identities or entities excluded from training.
- **Class shift:** one or more event labels are absent from training.
- **Temporal shift:** test observations come later or under a changed regime.
- **Sensor shift:** hardware, sampling rate, placement, or calibration differs.

State which shifts the experiment measures; they can occur together.

## Leakage-resistant splits
1. Identify the true grouping unit: person, machine, site, or device.
2. Assign complete groups to train, validation, and test.
3. Preserve chronological order when future deployment is the target.
4. Reserve explicit unseen-class examples for open-set evaluation.
5. Fit normalization and transforms on training data only.
6. Record group IDs, label availability, sensor metadata, and split timestamps.

Randomly splitting overlapping windows can leak nearly identical signal segments across partitions.

## Evaluate capabilities separately
For known classes, report macro-F1, per-class recall, balanced accuracy, and confusion matrices. For unseen classes, measure rejection using AUROC/AUPRC where appropriate, false-positive rate at a chosen operating point, and open-set recognition metrics.

Break results down by subject, device, site, and time period. Aggregate scores can hide failure on one deployment group.

## Compare representations fairly
Compare a linear probe, regularized classifier, nearest-neighbor baseline, and fine-tuned model where compute permits. Use identical group splits and preprocessing. Tune only on validation groups.

## Practice
Use a public wearable-activity or industrial-sensor dataset. Hold out subjects or machines entirely. Train a linear probe on frozen embeddings, then evaluate known-class recognition and an unknown-class rejection rule. Repeat with a chronological split to measure temporal drift separately.

## Pitfalls
Avoid random window splits, micro accuracy on imbalanced labels, treating unseen classes as ordinary noise, tuning rejection thresholds on test data, and ignoring sensor calibration.

## References
- [UCR Time Series Classification Archive](https://www.timeseriesclassification.com/)
- [sktime](https://www.sktime.net/en/stable/)
- [scikit-learn GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html)

**Key takeaway:** test unseen entities and unseen classes as separate questions. A random split cannot establish robust time-series generalization.
