# Evaluation Release Gates for LLM Applications

A prompt, model, retriever, or tool change can improve one example and quietly break many others. An evaluation release gate turns a curated test set into a repeatable check before a change reaches users.

## Build a versioned evaluation set

Include representative tasks, edge cases, known failure modes, and adversarial inputs. Store expected properties rather than one exact answer when multiple responses may be valid.

Each case should record its input and context, expected behavior or rubric, risk category, dataset version, provenance, and whether human review is required. Keep evaluation examples separate from prompt-development examples to reduce overfitting.

## Use multiple checks

For a RAG assistant, measure retrieval recall, citation support, answer relevance, abstention when evidence is missing, and latency/cost. For a tool-using agent, test tool selection, argument validity, permission boundaries, and recovery from tool failures.

LLM-as-a-judge can scale rubric-based review, but judge scores are not ground truth. Calibrate judges against human labels, inspect disagreements, and use deterministic checks for schemas and safety constraints.

## Gate design

1. Run schema, unit, and deterministic regression tests.
2. Evaluate a fixed representative suite.
3. Compare metrics against the deployed version.
4. Apply minimum thresholds and maximum regression budgets.
5. Route high-risk failures to human review.
6. Canary the candidate and monitor live outcomes before full rollout.

Use confidence intervals or repeated samples when outputs are stochastic. A tiny score difference on a small test set should not decide a release by itself.

## Pitfalls

- Optimizing only one aggregate score.
- Changing the evaluation set without versioning it.
- Treating judge outputs as perfectly objective.
- Ignoring rare but severe privacy or safety failures.
- Passing offline tests while production traffic differs materially.

## Exercise

Create 30 test cases for a small RAG assistant. Define separate thresholds for citation support, answerability, schema validity, and p95 latency. Introduce a weaker prompt and verify that the gate catches the regression.

## Further reading

- NIST AI Risk Management Framework.
- HELM: Holistic Evaluation of Language Models.
- Continuous evaluation and regression testing practices for ML systems.