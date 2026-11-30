# Gradient Accumulation and Microbatching

Gradient accumulation simulates a larger training batch by splitting it into smaller microbatches, accumulating gradients, and applying one optimizer update after several forward/backward passes. It is useful when accelerator memory cannot hold the desired batch.

## Effective batch size

If each microbatch contains b examples and k microbatches are accumulated, the effective batch is b*k per worker. With w data-parallel workers, the global batch is usually b*k*w.

## PyTorch pattern

~~~python
optimizer.zero_grad(set_to_none=True)
accumulation_steps = 4

for step, (inputs, targets) in enumerate(loader):
    logits = model(inputs)
    loss = criterion(logits, targets)
    (loss / accumulation_steps).backward()

    update = (step + 1) % accumulation_steps == 0
    last = (step + 1) == len(loader)
    if update or last:
        optimizer.step()
        optimizer.zero_grad(set_to_none=True)
~~~

For a final incomplete group, divide by the actual number of microbatches in that group; otherwise its gradient is underweighted. Move inputs and targets to the correct device in a real training loop.

## What changes

Accumulation reduces activation memory per forward pass, but performs multiple passes and does not reduce the number of examples per epoch. Optimizer state updates once per effective batch. BatchNorm statistics are still computed per microbatch, so results may differ from a physical large batch; LayerNorm is independent of batch statistics.

## Mixed precision and pitfalls

With AMP, scale each microbatch loss, accumulate scaled gradients, then unscale once before clipping and stepping. Update the gradient scaler after the optimizer step, not after each microbatch. Step the learning-rate scheduler per optimizer update unless the schedule is explicitly defined otherwise.

Common mistakes include forgetting loss scaling, clipping each microbatch separately, stepping the optimizer too often, and assuming accumulation reproduces BatchNorm behavior. Retune learning rate when changing effective batch size.

Reference: https://pytorch.org/docs/stable/notes/amp_examples.html
