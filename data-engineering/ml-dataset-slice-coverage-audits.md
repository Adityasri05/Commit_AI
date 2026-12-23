# Dataset Slice Coverage Audits for Machine Learning

A dataset can look large and balanced overall while containing too few examples for important subgroups, rare classes, or difficult operating conditions. Slice coverage audits make these gaps visible before training and evaluation.

## Define slices carefully

Slices may be based on label or class, time period or geography, device or language, acquisition source, missingness, or domain-relevant combinations. Use permitted, privacy-conscious attributes and document why each slice matters.

## Audit workflow

1. Define expected deployment populations and failure-sensitive groups.
2. Count examples and labels per slice.
3. Check missingness, duplicates, and label quality.
4. Compare train, validation, and test coverage.
5. Identify slices absent or underrepresented in training.
6. Create a data collection or targeted labeling plan.
7. Repeat after each dataset refresh.

## Example SQL

```sql
SELECT source_region, label, COUNT(*) AS examples
FROM training_examples
GROUP BY source_region, label
ORDER BY source_region, label;
```

This is a starting point; real audits should also inspect combinations, time windows, and data quality.

## What to report

Include absolute counts, proportions, confidence intervals where appropriate, label availability, and changes since the previous dataset version. Avoid relying only on percentages: a 50% share can still represent very few examples.

## Pitfalls

- Overall class balance can hide subgroup gaps.
- Slice definitions can be unstable or post-hoc.
- Oversampling does not create missing real-world diversity.
- A well-covered training slice may still be poorly represented in evaluation.
- Sensitive attributes require careful governance and access control.

## Further reading

- Datasheets for Datasets: https://arxiv.org/abs/1803.09010
- Google ML Test Score: https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/

**Takeaway:** Audit counts, labels, and quality across deployment-relevant slices before treating a dataset as representative.