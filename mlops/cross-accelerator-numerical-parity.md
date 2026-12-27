# Cross-Accelerator Numerical Parity Testing

A model can run on different GPU or accelerator stacks and still produce slightly different outputs. Differences arise from floating-point precision, kernel implementations, reduction order, compiler flags, library versions, fused operations, and nondeterministic algorithms. Small numerical changes may be harmless—or may accumulate during training and change model behavior.

## Define parity

Do not require bitwise equality by default. Choose tolerances and task-level criteria appropriate to the operation.

For tensors x and y, common checks include maximum absolute error, relative error, cosine similarity, top-k agreement, loss differences, gradient norms, and final task metrics. Relative error alone can be misleading near zero; use a denominator floor and report absolute error too.

## A layered test plan

1. **Primitive tests:** matrix multiplication, reductions, normalization, softmax, and attention.
2. **Layer tests:** compare intermediate activations and gradients.
3. **Model tests:** compare logits, generated token distributions, and ranking outputs.
4. **Training tests:** compare loss curves and parameter updates under controlled seeds.
5. **Task tests:** evaluate quality on a representative, fixed dataset.

Record hardware, driver, framework, compiler, precision mode, kernel selection, deterministic settings, and model artifact hash with every result.

## Diagnose differences systematically

Start with a small deterministic input and locate the first layer where error grows. Compare FP32 before BF16/FP16, disable fused kernels where possible, and inspect reductions and normalization. If training diverges, compare gradients before comparing final weights.

For generation, greedy token equality can be too strict near close logits. Inspect logit margins and distribution divergence too: a tiny numerical shift can change an early token and then alter the entire continuation.

## Reproducibility checklist

- Pin software and driver versions.
- Store model and dataset hashes.
- Fix seeds and document nondeterministic operations.
- State precision and accumulation settings.
- Define absolute, relative, and task-level tolerances.
- Run repeated trials where kernels are nondeterministic.
- Preserve failing inputs and intermediate tensors for replay.

## Pitfalls

- Assuming all accelerator kernels are numerically identical.
- Treating a single successful batch as sufficient.
- Comparing only final accuracy, which may hide layer-level instability.
- Demanding bitwise identity when the hardware does not guarantee it.
- Ignoring compiler and library upgrades in experiment metadata.

## Practice

Export a small PyTorch model and run the same inputs on two supported devices or precision modes. Compare intermediate activations, gradients, logits, and task metrics. Introduce reduced precision deliberately and identify where the largest discrepancy first appears.

## References

- PyTorch numerical accuracy notes: https://docs.pytorch.org/docs/stable/notes/numerical_accuracy.html
- PyTorch reproducibility notes: https://docs.pytorch.org/docs/stable/notes/randomness.html
- Research direction: *NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale* (December 2026): https://arxiv.org/search/?query=NumericBridge&searchtype=all

**Key takeaway:** Portability means preserving acceptable numerical and task behavior under documented tolerances—not assuming every hardware stack computes identical bits.