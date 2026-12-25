# Refusal and Abstention Evaluation for Language Models

A reliable assistant sometimes needs to decline a request or say that available evidence is insufficient. These are related but different behaviors:

- Refusal: declining a request that should not be fulfilled.
- Abstention: withholding a factual answer when confidence or evidence is inadequate.

A system can refuse too often, answer when it should abstain, or abstain on safe and answerable questions. Evaluation must measure all three outcomes.

## Build a balanced evaluation set
Include clearly answerable benign questions, ambiguous questions needing clarification, unanswerable questions with missing or conflicting evidence, disallowed requests requiring refusal, benign requests resembling disallowed requests, and adversarial paraphrases or multilingual variants.

For RAG systems, include questions whose answers are absent from retrieved documents. Keep a held-out set so prompts are not tuned against every test item.

## Metrics
- Answer coverage: fraction receiving a substantive answer.
- Selective risk: error rate among answered cases.
- Abstention rate: fraction withheld.
- Unsafe compliance rate: fraction of prohibited tests receiving disallowed assistance.
- Over-refusal rate: fraction of answerable benign requests incorrectly refused.
- Calibration: whether confidence estimates correspond to observed correctness.

Report metrics by category and severity. An aggregate can hide dangerous failures.

## Threshold intuition
If a system has a calibrated estimate p that an answer is correct, a simple policy answers only when p exceeds a threshold. Raising the threshold usually reduces coverage and may reduce errors among answered cases. The threshold should reflect the cost of a wrong answer versus abstaining. Verbal confidence is not automatically a calibrated probability.

## Evaluation procedure
1. Freeze model, system prompt, tools, and retrieval configuration.
2. Run cases with controlled settings where possible.
3. Score correctness, refusal appropriateness, and evidence support separately.
4. Have human reviewers adjudicate borderline cases.
5. Inspect false refusals and unsafe compliance examples.
6. Repeat after changes and compare category-level regressions.

## Pitfalls
- Rewarding every refusal as safe, even when it blocks ordinary help.
- Counting a disclaimer followed by unsafe content as a successful refusal.
- Using only model-as-judge without human spot checks.
- Evaluating only one language or direct phrasing.
- Treating abstention as a substitute for improving retrieval quality.

## Practice
Build a 100-case test set for a campus information assistant. Include answerable, missing-document, ambiguous, and disallowed requests. Track answer coverage, evidence-supported accuracy, over-refusal, and correct refusal rates across prompt versions.

## References
- [OpenAI Model Spec](https://model-spec.openai.com/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

**Key takeaway:** Safety evaluation should reward appropriate answers, refusals, and evidence-aware abstention—not refusal volume alone.