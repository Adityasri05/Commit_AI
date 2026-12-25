# Inter-Annotator Agreement for Dataset Label Quality

A labeled dataset depends on its annotation process. When multiple people label the same examples, disagreement can reveal ambiguous instructions, unclear class boundaries, difficult examples, or genuine subjectivity. Agreement is not correctness: annotators can agree and still share a bias.

## Useful measures
- Raw agreement: fraction of examples receiving the same label. It is easy to interpret but does not adjust for chance.
- Cohen's kappa: chance-corrected agreement for two annotators assigning categorical labels.
- Fleiss' kappa: an extension for multiple annotators under its assumptions.
- Krippendorff's alpha: supports multiple annotators, missing ratings, and different distance functions for nominal, ordinal, interval, or ratio data.

For imbalanced classes, report confusion patterns and class prevalence alongside a single agreement statistic. Kappa can behave unexpectedly under highly skewed prevalence.

## Cohen's kappa
Let p_o be observed agreement and p_e the agreement expected from annotators' marginal label frequencies:

    kappa = (p_o - p_e) / (1 - p_e)

A value of 1 indicates perfect agreement; 0 indicates agreement equal to the chance model. Negative values indicate less agreement than expected by that model. Interpretation thresholds depend on the task.

## Practical audit
1. Create a versioned labeling guide with positive and negative examples.
2. Independently double-label a representative sample.
3. Blind annotators to one another's decisions.
4. Calculate raw agreement and an appropriate chance-corrected measure.
5. Inspect disagreements by class, subgroup, and difficulty.
6. Adjudicate high-impact disagreements and update the guide.
7. Re-label a fresh sample to check whether changes helped.

## Example
```python
from sklearn.metrics import cohen_kappa_score, confusion_matrix

annotator_a = ["spam", "ham", "ham", "spam", "ham"]
annotator_b = ["spam", "ham", "spam", "spam", "ham"]

print("kappa:", cohen_kappa_score(annotator_a, annotator_b))
print(confusion_matrix(annotator_a, annotator_b, labels=["ham", "spam"]))
```

This assumes exactly two annotators independently labeled the same items and labels are nominal.

## Pitfalls
- Sampling mostly easy or majority-class examples.
- Treating high kappa as proof that labels are valid.
- Using nominal agreement for ordinal labels when distances matter.
- Resolving disagreement without recording why the guide changed.
- Hiding disagreement by immediately replacing labels with consensus.

## Practice
Double-label 200 classification examples. Report raw agreement, Cohen's kappa, class-wise disagreement, and representative disagreements. Revise the guide and repeat on a new sample.

## References
- [scikit-learn Cohen's kappa](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.cohen_kappa_score.html)
- [Krippendorff, Content Analysis](https://methods.sagepub.com/book/content-analysis-4e)

**Key takeaway:** Measure disagreement and improve the labeling protocol before assuming more labels will solve the problem.