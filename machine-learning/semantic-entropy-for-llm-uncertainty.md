# Semantic Entropy for LLM Uncertainty

A language model can generate several wordings that express the same answer. Token-level probability or string disagreement may therefore overstate uncertainty. Semantic entropy estimates uncertainty over meanings rather than exact sequences.

## Basic idea

1. Sample multiple answers to the same question.
2. Group answers that have equivalent meanings.
3. Sum probability mass within each meaning cluster.
4. Compute entropy over the resulting semantic distribution.

If most samples express one meaning, semantic uncertainty is low even when wording varies. If samples express conflicting claims, uncertainty is higher.

## Why clustering matters

Exact string matching treats “Paris” and “The capital is Paris” as different outputs. Semantic equivalence requires an entailment model or careful comparison procedure. That component can make mistakes, especially with numbers, negation, and qualifiers.

## Practical evaluation

Create questions with known answers and ambiguous or out-of-scope cases. Sample multiple responses at a fixed temperature and token budget. Cluster semantically, then compare uncertainty with correctness and abstention decisions.

Report calibration or risk–coverage curves, error-detection AUROC, sampling cost, clustering cost, and sensitivity to sample count.

## Limitations

Semantic entropy is not a truth detector. A model can confidently repeat the same incorrect answer. The method also requires multiple generations and a reliable semantic comparison stage.

## Reference

Kuhn et al., *Semantic Uncertainty: Linguistic Invariances for Uncertainty Estimation in Natural Language Generation*: https://arxiv.org/abs/2302.09664

**Takeaway:** Measure disagreement over meanings when wording variation is irrelevant, and validate the semantic clustering stage as carefully as the model itself.