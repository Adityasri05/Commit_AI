# Monte Carlo Dropout for Predictive Uncertainty

MC dropout keeps dropout stochastic at inference and performs multiple forward passes. Variation among predictions is used as an approximate uncertainty signal.

For T passes, average class probabilities: p_hat(y|x) = (1/T) sum_t p_t(y|x). For regression, sample variance across predictions is a simple uncertainty proxy.

~~~python
import torch
import torch.nn as nn

def mc_predict(model, x, passes=30):
    model.eval()
    # Enable dropout without updating batch-normalization statistics.
    for layer in model.modules():
        if isinstance(layer, nn.Dropout):
            layer.train()
    with torch.no_grad():
        samples = torch.stack([model(x) for _ in range(passes)])
    model.eval()
    return samples.mean(0), samples.var(0, unbiased=False)
~~~

A production helper should restore each module's previous mode even after exceptions.

## Evaluation

1. Compare uncertainty with errors on held-out data.
2. Inspect calibration and risk-versus-coverage curves.
3. Test shifted inputs separately; uncertainty is not guaranteed to flag every unfamiliar example.
4. Increase passes until estimates are stable enough for the latency budget.

## Limitations

MC dropout is an approximation, not a universal Bayesian guarantee. More passes cost more compute; dropout placement and rate affect results. Low variance does not prove correctness or in-distribution status.

References: [Gal & Ghahramani (2016)](https://arxiv.org/abs/1506.02142), [PyTorch Dropout](https://pytorch.org/docs/stable/generated/torch.nn.Dropout.html)
