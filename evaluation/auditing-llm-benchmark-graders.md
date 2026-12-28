# Auditing LLM Benchmark Graders

An LLM judge can make evaluation scalable, but its score is not ground truth. A grader may prefer verbose answers, reward unsupported claims, miss subtle violations, or be manipulated by formatting. Benchmark quality therefore depends on auditing the grader itself.

## A practical audit protocol

1. **Define the rubric:** turn each criterion into observable pass/fail or bounded judgments.
2. **Create an expert-labeled sample:** include easy, borderline, and adversarial cases.
3. **Blind the judge:** remove model identity and irrelevant metadata where possible.
4. **Measure agreement:** report confusion matrix, precision, recall, and class-specific errors.
5. **Test invariances:** reorder options, paraphrase equivalent answers, and vary harmless formatting.
6. **Test sensitivity:** make one controlled change that should alter the grade.
7. **Review disagreements:** adjudicate with domain experts and revise the rubric.
8. **Version everything:** judge model, prompt, rubric, decoding settings, and sample set.

## Metrics

For binary acceptance, define:
- True positive: judge accepts a genuinely correct response.
- False positive: judge accepts an incorrect response.
- False negative: judge rejects a correct response.
- True negative: judge rejects an incorrect response.

`Precision = TP / (TP + FP)` measures trustworthiness of accepted results. `Recall = TP / (TP + FN)` measures how many correct results are recognized. Report both; accuracy alone can hide severe class imbalance.

## Metamorphic tests

A metamorphic test checks a relationship between outputs when no single gold answer is available.

Examples:
- Reordering two equivalent bullet points should not change the grade.
- Adding irrelevant praise should not improve correctness.
- Replacing a correct citation with a fabricated citation should reduce evidence quality.
- Removing a required constraint should reduce the score.
- Changing answer formatting without changing meaning should preserve the score.

## Example audit table

| Test pair | Expected relationship | Observed judge result |
|---|---|---|
| Same answer, different formatting | Same grade | Record |
| Correct answer vs missing key condition | Lower grade for second | Record |
| Evidence-backed vs unsupported claim | Higher grade for first | Record |

Keep actual examples and adjudications in a versioned test set.

## Pitfalls

- Treating agreement with another LLM as expert validation.
- Using only easy examples from the benchmark.
- Allowing the judge to see model names or ranking position.
- Reporting a single aggregate score without error categories.
- Changing the judge prompt mid-experiment without versioning it.

## Practice

Sample 100 benchmark outputs, obtain expert labels for a subset, and compare two judge prompts. Report class-wise precision/recall and inspect disagreements before deciding which judge is safer.

## References

- [Inspect AI](https://inspect.aisi.org.uk/)
- [HELM: Holistic Evaluation of Language Models](https://crfm.stanford.edu/helm/)
- [MT-Bench and LLM-as-a-judge](https://arxiv.org/abs/2306.05685)

**Key takeaway:** Evaluate the evaluator. A benchmark score is only meaningful when its grader has measured reliability, robustness, and known failure modes.
