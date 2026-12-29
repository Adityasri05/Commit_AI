# CPU-Offloaded Embedding Adapters for LLM Adaptation

Large language models can be expensive to adapt when GPU memory is limited. One research direction is to keep a large lexical or domain-specific embedding bank in host memory while a smaller trainable module remains on the accelerator. This is an architectural pattern, not a universal replacement for LoRA or QLoRA.

## Motivation

A frozen backbone may lack reliable representations for specialized names, identifiers, or domain vocabulary. An auxiliary embedding bank can store learned vectors for selected lexical items. At runtime, the system looks up relevant entries and combines them with token representations through a small gating or projection module.

Potential benefit: increase adaptation capacity without placing every auxiliary parameter in GPU memory.

## Data flow

1. Tokenize input with a stable tokenizer version.
2. Identify eligible lexical IDs or spans.
3. Fetch corresponding vectors from a CPU-resident bank.
4. Transfer only selected vectors to the GPU.
5. Project and gate auxiliary vectors into the model representation.
6. Train the small adapter while freezing the base model, if that is the chosen method.

The exact architecture, lookup policy, and training objective must be specified and evaluated; simply moving an embedding table to CPU does not guarantee useful adaptation.

## Systems trade-offs

- **Transfer overhead:** random host-to-device copies can dominate latency.
- **Batching:** group lookups and transfer contiguous blocks where possible.
- **Pinned memory:** may improve asynchronous transfers but consumes limited system resources.
- **Caching:** keep frequently used vectors near the accelerator, with an explicit eviction policy.
- **Synchronization:** avoid forcing the CPU to wait after every tiny lookup.
- **Capacity:** host RAM is larger but slower than GPU memory.

## Baselines to compare

Compare against:
- LoRA/QLoRA on the same base model;
- a small GPU-resident embedding adapter;
- a frozen model with retrieval augmentation, where appropriate.

Keep training data, evaluation splits, token budget, and compute budget consistent.

## Evaluation checklist

Measure task quality, peak GPU memory, host RAM, tokens per second, first-token latency, transfer volume, and training time. Evaluate both in-domain and held-out terminology. Test whether the auxiliary bank memorizes training strings without improving generalization.

## Pitfalls

- Claiming lower GPU memory while ignoring host RAM and transfer costs.
- Comparing methods with different training or inference budgets.
- Leaking evaluation vocabulary into the adapter bank.
- Failing to version the tokenizer and lexical mapping.
- Assuming a paper's reported gains transfer to a different model or workload.

## Student experiment

On a small text classifier or compact language model, implement a CPU lookup table for domain terms and a GPU projection layer. Profile random lookup versus batched lookup. Compare quality and end-to-end latency against a conventional LoRA baseline.

## References

- [PyTorch pinned memory and non-blocking transfers](https://pytorch.org/docs/stable/notes/cuda.html)
- [PyTorch Embedding documentation](https://pytorch.org/docs/stable/generated/torch.nn.Embedding.html)
- [LoRA paper](https://arxiv.org/abs/2106.09685)

**Key takeaway:** offloading trades accelerator capacity for data-movement complexity; evaluate the complete system, not parameter count alone.
