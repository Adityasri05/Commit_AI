# Exponential Moving Average of Model Weights

Exponential moving average (EMA) maintains a smoothed copy of model parameters during training. Instead of evaluating only the latest optimizer update, EMA averages parameter history and can reduce short-term noise in validation behavior.

## Update rule
For current parameters theta_t and EMA parameters theta_bar_t:

    theta_bar_t = beta * theta_bar_(t-1) + (1 - beta) * theta_t

Beta is close to 1, for example 0.99 or 0.999. Larger beta creates slower smoothing and longer effective memory. EMA averages parameters, not predictions.

## Why it can help
Mini-batch gradients are noisy. A moving average can reduce short-term parameter fluctuations and sometimes improve generalization. EMA is used in vision and diffusion training, but it is not guaranteed to help every architecture or schedule.

## PyTorch pattern
```python
import copy
import torch

model = build_model()
ema_model = copy.deepcopy(model).eval()
beta = 0.999

@torch.no_grad()
def update_ema(model, ema_model, beta):
    model_params = dict(model.named_parameters())
    for name, ema_param in ema_model.named_parameters():
        ema_param.lerp_(model_params[name].detach(), 1.0 - beta)

    # Copy buffers such as BatchNorm running statistics deliberately.
    model_buffers = dict(model.named_buffers())
    for name, ema_buffer in ema_model.named_buffers():
        ema_buffer.copy_(model_buffers[name])

for batch in train_loader:
    optimizer.zero_grad(set_to_none=True)
    loss = training_step(model, batch)
    loss.backward()
    optimizer.step()
    update_ema(model, ema_model, beta)
```

This is a minimal pattern. Production code must handle devices, distributed training, parameter names, buffers, and mixed precision. Some implementations delay EMA updates or ramp beta during warm-up.

## Practical decisions
- Decide whether EMA updates occur every optimizer step.
- Consider warm-up so early unstable weights do not dominate.
- Evaluate EMA and raw models on the same validation protocol.
- Save both model and EMA state if training may resume.
- For BatchNorm models, define how running buffers are maintained.

## Pitfalls
- Evaluating the training model instead of the EMA copy.
- Updating before rather than after the optimizer step unintentionally.
- Averaging integer counters or buffers as floating-point parameters.
- Forgetting to checkpoint EMA state.
- Assuming EMA fixes overfitting or poor data quality.

## Practice
Train a small image classifier with and without EMA. Plot validation loss and accuracy over epochs, compare best checkpoints, and test two beta values.

## References
- [PyTorch AveragedModel](https://pytorch.org/docs/stable/optim.html#torch.optim.swa_utils.AveragedModel)
- [timm model training utilities](https://github.com/huggingface/pytorch-image-models)

**Key takeaway:** EMA is a low-cost smoothing technique worth testing, but select it using validation evidence and correct buffer handling.