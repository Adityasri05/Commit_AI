# LLM Pretraining Data Mixtures and Sampling

A language model's pretraining corpus is not just a pile of text. The proportions and sampling rules used for different sources influence what the model learns, which capabilities are emphasized, and which weaknesses remain.

## Mixture weights

Suppose a corpus contains sources such as books, code, educational material, and web pages. A training pipeline can assign each source a sampling probability:

`P(source=i)=w_i / \sum_j w_j`

The weights need not equal each source's raw share of the available tokens. Upsampling a smaller, high-quality source can increase its influence; downsampling a large noisy source can reduce repeated exposure.

## Sampling choices

- **Proportional sampling:** sample in proportion to source size.
- **Temperature-based sampling:** transform source proportions to control how strongly large sources dominate.
- **Quality filtering:** remove or downweight spam, duplication, malformed content, and low-value text.
- **Deduplication:** reduce repeated documents and near-duplicate passages.
- **Curriculum or staged mixtures:** change the data distribution over training phases, when justified by experiments.

If a source has raw proportion p_i, temperature sampling often uses a distribution proportional to `p_i^(1/T)`. The exact convention and normalization must be documented; changing T changes the mixture.

## Why mixture design matters

A code-heavy mixture may improve programming performance while reducing exposure to other domains. Aggressive filtering can improve average quality but remove dialects, rare topics, or useful minority viewpoints. Repeatedly sampling a small dataset may also increase memorization risk.

## Evaluation and governance

- Track provenance, licenses, collection dates, and filtering decisions.
- Measure source-level and capability-level evaluation results.
- Check for contamination between pretraining data and benchmark test sets.
- Audit language, domain, and demographic coverage.
- Run ablations so observed gains can be connected to mixture changes.
- Respect privacy, consent, and applicable data-use restrictions.

## Pitfalls

Do not assume “more tokens” or “higher quality score” always means better training. Quality is task-dependent, and automated quality filters can encode their own biases. Dataset mixture weights should be treated as an empirical design choice, not a universal recipe.

## Exercise

Create a small multi-domain text corpus. Compare proportional sampling with temperature sampling and evaluate each model on separate held-out tasks for code, general knowledge, and domain-specific text.

## Further reading

- Hoffmann et al., *Training Compute-Optimal Large Language Models* (2022).
- Data provenance and dataset documentation practices such as datasheets for datasets.