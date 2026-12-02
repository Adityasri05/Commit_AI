# Mixed-Precision Training with PyTorch

Neural networks often use 32-bit floating-point values (FP32). **Mixed-precision training** uses lower-precision formats for selected operations while keeping numerically sensitive work in higher precision. It can reduce memory traffic and accelerator memory use, and may improve training throughput on supported hardware.

The speedup is hardware- and model-dependent. Always benchmark against a stable FP32 baseline.

## FP16 versus BF16

- **FP16 (half precision):** uses fewer exponent bits than FP32, so its representable range is narrower. Small gradients can underflow and large values can overflow.
- **BF16 (bfloat16):** has an exponent range similar to FP32 but fewer fraction bits. It is often more numerically forgiving for deep learning, though its precision is coarser.
- **FP32:** provides more precision and range, but uses more memory and bandwidth.

Autocast selects operation-specific dtypes. It does not mean every tensor or every operation should be forced into low precision.

## PyTorch training-step example

The following example targets a CUDA device and PyTorch 2.x. It chooses BF16 when supported; otherwise it uses FP16 with gradient scaling.

~~~python
import torch

device = "cuda"
use_bf16 = torch.cuda.is_bf16_supported()
amp_dtype = torch.bfloat16 if use_bf16 else torch.float16

model = model.to(device)
scaler = torch.amp.GradScaler(
    "cuda",
    enabled=(amp_dtype == torch.float16),
)

for inputs, targets in train_loader:
    inputs = inputs.to(device)
    targets = targets.to(device)

    optimizer.zero_grad(set_to_none=True)

    with torch.autocast(device_type="cuda", dtype=amp_dtype):
        predictions = model(inputs)
        loss = loss_fn(predictions, targets)

    scaler.scale(loss).backward()

    # Unscale before clipping so the threshold applies to true gradients.
    scaler.unscale_(optimizer)
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

    scaler.step(optimizer)
    scaler.update()
~~~

For BF16, gradient scaling is generally unnecessary and is disabled above. For FP16, GradScaler scales the loss to reduce gradient underflow and skips optimizer steps when non-finite gradients are detected.

## Numerical stability

Some operations are more sensitive than others. Softmax, normalization, reductions, and loss calculations may need higher precision depending on the model and framework behavior. Use autocast rather than manually converting the entire model and every input tensor to FP16.

When clipping gradients with a scaler, unscale first. Otherwise the clipping threshold is applied to scaled gradients and the effective threshold is wrong.

## How to evaluate the change

Compare FP32 and mixed precision using the same data, seed where practical, batch size, and training budget. Record:

- Peak GPU memory.
- Examples or tokens processed per second.
- Training stability and skipped optimizer steps.
- Validation metrics and loss.
- Final checkpoint size and inference behavior.

A faster training loop is not useful if it silently changes model quality beyond the accepted tolerance.

## Common pitfalls

- Assuming every GPU supports BF16 efficiently.
- Forgetting GradScaler for FP16 when needed.
- Clipping scaled gradients before calling unscale_.
- Manually casting numerically sensitive operations without testing.
- Comparing runs with different batch sizes or schedules.
- Treating a small loss difference as harmless without checking task metrics.

## Practice

Train a small CNN or Transformer in FP32, FP16 autocast, and BF16 autocast where supported. Compare peak memory, throughput, convergence, and validation accuracy. Keep the best configuration and record the GPU and PyTorch version.

## References

- [PyTorch Automatic Mixed Precision](https://pytorch.org/docs/stable/amp.html)
- [PyTorch AMP recipe](https://pytorch.org/tutorials/recipes/recipes/amp_recipe.html)

**Key takeaway:** Mixed precision is a hardware-aware numerical optimization. Use autocast and the appropriate scaling strategy, then verify both speed and model quality.
