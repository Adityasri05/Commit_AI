# Batch Composition Bias in LLM-as-a-Judge Evaluation

An LLM judge can score the same candidate differently depending on which other answers share its prompt. This is a measurement confound: the score depends on unrelated batch companions as well as the candidate and rubric.

## Why it happens
Long neighboring responses can consume context and attention. Ordering, position, and contrast effects can also change perceived quality. Average agreement with human raters does not prove that individual scores are stable under batch changes.

## Controlled audit
1. Freeze judge version, rubric, prompt, decoding settings, and target answer.
2. Score the target alone and with short, long, strong, and weak neighbors.
3. Rotate its position and randomize neighbor order.
4. Repeat each condition and retain raw scores and prompts.
5. Compare scores and ranks while the target remains unchanged.
6. Use a human-rated subset to see whether instability changes decisions.

## Metrics
- Within-target score range across batch contexts.
- Rank variance and pairwise comparison flip rate.
- Agreement with blinded human labels by condition.
- Calibration drift across batch sizes and token lengths.

Use paired comparisons and report distributions, not one example.

## Mitigations
- Score independently when absolute scores matter.
- Keep batch composition and token budgets controlled if batching is necessary.
- Randomize order and test position swaps.
- Calibrate thresholds on the same protocol used in production.
- Avoid truncating the candidate; use human adjudication for high-impact borderline cases.

## Practice
Create 20 fixed answers with human ratings. Score each under several batch compositions, changing only its neighbors and position. Plot each answer's score distribution. Wide distributions indicate batch context is part of the measurement system.

## Pitfalls
Do not compare scores produced with different batch sizes, change the rubric during the audit, or rely only on average agreement, which can hide unstable individual cases.

## References
- [MT-Bench and LLM-as-a-judge](https://arxiv.org/abs/2306.05685)
- [RewardBench](https://huggingface.co/spaces/allenai/reward-bench)

**Key takeaway:** freeze the candidate and perturb only its batch companions. If its score moves materially, batch construction is not a harmless implementation detail.
