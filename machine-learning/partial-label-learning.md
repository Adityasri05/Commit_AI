# Partial-Label Learning

## Problem setting
In ordinary supervised classification, each example has one known target. In partial-label learning (PLL), an example is associated with a *candidate set* of labels, and exactly one candidate is assumed to be correct. For example, an image may be labelled {cat, fox, dog} because an annotator could not distinguish the animal.

This differs from multi-label classification, where several labels may all be simultaneously true, and from positive-unlabeled learning, where only positive membership is observed.

## Learning objective
The learner must infer the latent true label while fitting the classifier. A simple candidate-set loss is:

```
L(x, S) = -log( sum over y in S of pθ(y | x) )
```

This rewards probability mass assigned to any candidate. It does not by itself identify which candidate is correct, so additional assumptions or regularization may be needed.

## Common approaches
- **Average-based:** use the mean prediction over candidate labels as a soft target.
- **Identification-based:** progressively select the most plausible candidate using model predictions.
- **Disambiguation-based:** estimate latent label probabilities and train with those soft assignments.
- **Consistency regularization:** encourage stable predictions under suitable augmentations, while respecting candidate sets.

## Implementation outline
1. Store candidate labels as a boolean mask of shape [batch, classes].
2. Apply softmax to logits.
3. Sum probabilities only over candidate labels.
4. Clamp the sum away from zero before taking the logarithm.
5. Validate that every example has at least one candidate and that the true label is included in the candidate set.

```python
import torch
import torch.nn.functional as F

def pll_loss(logits, candidate_mask):
    probs = F.softmax(logits, dim=-1)
    candidate_mass = (probs * candidate_mask.float()).sum(dim=-1)
    return -torch.log(candidate_mass.clamp_min(1e-8)).mean()
```

## Evaluation
Keep a clean test set with verified single labels. Measure ordinary accuracy and calibration there. Also vary candidate-set size and ambiguity rate in controlled experiments.

## Pitfalls
- If the true class is missing from a candidate set, the learning assumption is violated.
- Large candidate sets provide weak supervision.
- The model can become overconfident in an incorrect candidate without careful disambiguation.
- Do not evaluate against candidate membership as though it were ground truth.

## Further reading
- Cour et al., *Learning from Ambiguous Examples with the SVM*: https://www.jmlr.org/papers/v12/cour11a.html
- Deep PLL survey and methods: https://arxiv.org/search/?query=partial+label+learning&searchtype=all

**Practice:** Generate candidate sets by adding distractor classes to CIFAR-10 labels, then compare PLL loss with training on noisy single labels.