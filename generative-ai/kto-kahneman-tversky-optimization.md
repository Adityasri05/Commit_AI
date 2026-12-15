# Kto Kahneman Tversky Optimization

## Core idea

KTO can learn from independently labeled desirable and undesirable responses rather than requiring a chosen/rejected pair for every prompt. It uses prospect-theoretic utility relative to a reference point.

## How it works

Records can contain prompt, response, binary desirability label and provenance. A reference policy and KL-related terms constrain policy movement; independent labels do not remove annotation bias.

## Practical workflow

Start with an instruction-tuned model, curate representative labels, version the reference model, then evaluate helpfulness, factuality, refusal behavior and safety on held-out prompts.

## Pitfalls and further reading

Binary labels hide uncertainty; imbalance and annotator disagreement matter. Monitor over-refusal and reward hacking. https://arxiv.org/abs/2402.01306

When turning this note into an experiment, record library versions, dataset provenance, random seeds and the evaluation protocol. Prefer held-out or prospective evidence over training-set anecdotes.
