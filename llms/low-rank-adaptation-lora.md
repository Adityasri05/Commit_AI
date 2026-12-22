# Low-Rank Adaptation (LoRA) for Parameter-Efficient Fine-Tuning

LoRA fine-tunes a large neural network by freezing its original weights and learning small low-rank update matrices. This reduces trainable parameters and optimizer-state memory compared with full fine-tuning.

## Core formulation

For a pretrained weight matrix W, represent the update as ΔW = B A, where A and B have rank r much smaller than the original dimensions. The adapted matrix is W' = W + (alpha/r)BA in a common formulation. The base matrix remains frozen.

## Workflow

1. Load a pretrained model and tokenizer.
2. Select target modules, often attention projections.
3. Configure rank, alpha, dropout, and target modules.
4. Train adapter parameters on task data.
5. Evaluate against the base model and, where possible, a full fine-tuning baseline.
6. Save the adapter with the exact base-model revision and tokenizer metadata.

## Design choices

- Rank controls adapter capacity and parameter count.
- Target modules determine where the model can adapt.
- Learning rate and warm-up affect stability.
- Dropout can regularize small datasets.
- Multiple adapters can support separate tasks, but composition is not always additive in behavior.

## Deployment options

Adapters can be loaded separately, switched per request, or merged into base weights. Merging simplifies serving but reduces flexibility and should be validated numerically. Record quantization and merge order because these can change results.

## Pitfalls

- Training on low-quality or duplicated examples.
- Choosing target modules without checking architecture names.
- Treating an adapter as standalone without its base model.
- Forgetting tokenizer, prompt template, or chat format.
- Comparing only parameter counts instead of quality and latency.

## Practice

Fine-tune a small open model with LoRA on a narrow instruction dataset. Compare base, adapter, and merged models on held-out examples. Track GPU memory and training time.

## References

- Hu et al., [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [Hugging Face PEFT documentation](https://huggingface.co/docs/peft)

**Key takeaway:** LoRA makes adaptation cheaper by constraining the update, but quality and compatibility still depend on data, configuration, and the exact base model.
