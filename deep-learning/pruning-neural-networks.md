# Neural Network Pruning

Pruning removes or zeros parameters judged less important to reduce model size, compute or memory traffic. Actual speedup depends on whether hardware and kernels exploit the resulting sparsity.

## Approaches
- **Unstructured:** remove individual weights, creating irregular sparsity.
- **Structured:** remove channels, filters, heads or blocks, yielding smaller dense operations.
- **Magnitude pruning:** use weight magnitude as a simple importance heuristic.
- **Gradient-based methods:** use training signals to estimate removable parameters.

A common workflow is train → prune → fine-tune → evaluate → export.

## PyTorch example
```python
import torch.nn.utils.prune as prune

prune.l1_unstructured(model.linear, name="weight", amount=0.30)
# Fine-tune, then make the mask permanent for export:
prune.remove(model.linear, "weight")
```
A mask does not automatically make dense matrix multiplication faster. Benchmark the exported model on the target runtime.

## Evaluation
Compare task metrics, serialized size, peak memory and real latency. Test representative batch sizes and sequence lengths. Keep a dense baseline and record pruning configuration.

## Pitfalls
Large pruning ratios can damage rare capabilities. Fine-tuning may recover quality but can overfit. Ordinary dense checkpoints still store zeros unless sparsity is encoded. Structured pruning can change tensor shapes and require compatible inference kernels.

## References
- [PyTorch pruning tutorial](https://pytorch.org/tutorials/intermediate/pruning_tutorial.html)
- Han et al., [Learning both Weights and Connections](https://arxiv.org/abs/1506.02626).