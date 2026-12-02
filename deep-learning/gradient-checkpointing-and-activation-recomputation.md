# Gradient Checkpointing and Activation Recomputation

During neural-network training, autograd stores intermediate activations from the forward pass so it can calculate gradients during backpropagation. For deep networks and long sequences, these activations can consume more GPU memory than the model weights.

**Gradient checkpointing** reduces activation memory by saving only selected intermediate tensors and recomputing other activations during the backward pass.

## The trade-off

- Without checkpointing: save more activations, use more memory, and avoid recomputing those forward operations.
- With checkpointing: save fewer activations, recompute selected forward segments during backward, and use more compute time.

It does not reduce the number of model parameters or optimizer states. It is also different from gradient accumulation: accumulation changes how gradients from multiple microbatches are combined, while checkpointing changes how activations are stored and recomputed.

## PyTorch example

~~~python
import torch
from torch.utils.checkpoint import checkpoint

class CheckpointedBlock(torch.nn.Module):
    def __init__(self, block):
        super().__init__()
        self.block = block

    def forward(self, hidden_states):
        return checkpoint(
            self.block,
            hidden_states,
            use_reentrant=False,
        )
~~~

Wrap only the blocks whose activations are expensive enough to justify recomputation. Many Transformer libraries expose a built-in gradient-checkpointing option, which is usually easier and safer than manually wrapping every layer.

## What to consider

- **Checkpoint boundaries:** fewer, larger segments and more, smaller segments have different memory/compute trade-offs.
- **RNG behavior:** dropout and other random operations need consistent random-state handling during recomputation. PyTorch checkpointing preserves RNG state by default in supported cases.
- **Side effects:** checkpointed functions may run again during backward. Avoid functions that mutate global state, write files, or perform external actions.
- **Inputs:** the checkpointed computation must remain differentiable for the tensors whose gradients are required.
- **Compilation and parallelism:** test the combination with your framework's compiler, distributed strategy, and model architecture.

## Benchmark correctly

Compare the same model, sequence length, batch size, optimizer, and training configuration with and without checkpointing. Record peak allocated GPU memory, step time, tokens per second, and validation behavior.

Checkpointing is most useful when activation memory is the limiting factor and extra compute is acceptable. If optimizer state or model weights dominate memory, another technique may be more effective.

## Common pitfalls

- Expecting checkpointing to reduce optimizer-state memory.
- Wrapping functions with side effects that execute again during backward.
- Assuming the method always makes training faster.
- Combining several memory optimizations without measuring their individual effects.
- Forgetting that a recomputed forward pass must be numerically and behaviorally consistent.

## Practice

Train a small Transformer at increasing sequence lengths. Measure peak GPU memory and step time with checkpointing disabled and enabled. Find the largest batch or sequence length that fits, and quantify the extra compute cost.

## References

- [PyTorch activation checkpointing](https://pytorch.org/docs/stable/checkpoint.html)
- [PyTorch memory management notes](https://pytorch.org/docs/stable/notes/cuda.html)

**Key takeaway:** Gradient checkpointing trades additional forward computation for lower activation memory. Use it when activations are the bottleneck, and benchmark the memory savings against slower steps.
