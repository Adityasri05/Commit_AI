# Contrastive Predictive Coding (CPC)

Contrastive Predictive Coding is a self-supervised representation-learning method. An encoder maps observations to latent vectors, a context model summarizes the past, and prediction heads score future latent vectors against negative candidates.

## Main components

1. **Encoder:** maps observations xₜ to latent representations zₜ.
2. **Context model:** summarizes preceding latents into cₜ.
3. **Prediction head:** estimates a future latent representation from cₜ.
4. **Contrastive loss:** ranks the true future representation above sampled negatives.

For a positive candidate z⁺ and negative candidates zⱼ, InfoNCE is commonly written:

    L = -log [ exp(score(c, z⁺)) / Σⱼ exp(score(c, zⱼ)) ]

The denominator includes the positive and negative candidates. Scores may be dot products or learned similarities, often scaled by a temperature.

## Loss implementation sketch

```python
import torch
import torch.nn.functional as F

def info_nce(context, candidates, temperature=0.1):
    # candidates[:, 0] is the positive for each context.
    # context: [batch, dim], candidates: [batch, candidates, dim]
    context = F.normalize(context, dim=-1)
    candidates = F.normalize(candidates, dim=-1)
    logits = torch.einsum("bd,bkd->bk", context, candidates)
    logits = logits / temperature
    labels = torch.zeros(context.size(0), dtype=torch.long,
                         device=context.device)
    return F.cross_entropy(logits, labels)
```

This is only the objective. A complete system must construct context and future latents, sample negatives correctly, and prevent future information leaking into the context representation.

## Negative sampling

Easy negatives may provide little learning signal. False negatives—samples that are actually semantically related—can push useful representations apart. Batch composition and sampling policy therefore influence what the model learns.

## Applications

CPC has been explored for speech and audio, video, and other sequential data. It is useful when unlabeled sequences are plentiful but downstream labels are scarce.

## Evaluation

Test learned representations on downstream tasks using frozen linear probes and fine-tuning. Compare with random initialization and relevant supervised baselines. Split data by speaker, recording, subject, or source when adjacent windows could otherwise leak across train and test.

## Common pitfalls

- Sampling correlated windows as independent negatives.
- Letting future observations leak into the context encoder.
- Comparing methods with different data splits or compute budgets.
- Treating contrastive loss as proof of downstream usefulness.
- Ignoring temperature and batch-size sensitivity.

## Practice

Generate sequences with repeating temporal patterns. Train a small encoder and context model with InfoNCE, freeze the encoder, and test whether a linear classifier can identify the pattern family.

## References

- van den Oord, Li, and Vinyals, *Representation Learning with Contrastive Predictive Coding* (2018): https://arxiv.org/abs/1807.03748
- [PyTorch CrossEntropyLoss](https://pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html)

**Key takeaway:** CPC learns sequence representations by predicting future latent structure through a contrastive objective. Negative sampling and leakage-safe evaluation are essential.