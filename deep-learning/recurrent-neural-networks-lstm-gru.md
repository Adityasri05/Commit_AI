# Recurrent Neural Networks: LSTM and GRU

## Sequence modelling
A recurrent neural network processes an ordered sequence while carrying a hidden state. A simple RNN repeatedly applies \(h_t=\tanh(W_xx_t+W_hh_{t-1}+b)\). Long chains of derivatives can vanish or explode, making long-range dependencies difficult.

## Gated cells
**LSTM** uses input, forget and output gates plus a cell state. The forget gate controls retained memory; the input gate controls new information; the output gate controls what becomes visible as hidden state.

**GRU** combines some gates and has no separate cell state. It often has fewer parameters and can be faster, while LSTM may be useful when a separate memory path helps.

## PyTorch example
```python
import torch
from torch import nn

lstm = nn.LSTM(input_size=16, hidden_size=64,
               num_layers=2, batch_first=True,
               bidirectional=False)
x = torch.randn(32, 50, 16)  # batch, time, features
sequence, (h_n, c_n) = lstm(x)
print(sequence.shape)  # (32, 50, 64)
```
For variable-length sequences, use packed sequences or an explicit padding mask so padding does not influence the representation.

## When to use
RNNs remain useful for streaming or compact sequence tasks and as a foundation for understanding sequence models. Transformers parallelize training across positions more effectively and often dominate large-scale NLP, but have different memory and latency trade-offs.

## Pitfalls
- Do not confuse the final layer state with every timestep output.
- Bidirectional models cannot be used for strictly causal prediction without leakage.
- Normalize and pad sequences consistently.
- Compare LSTM/GRU with a simple baseline and a Transformer when compute allows.

## References
- PyTorch sequence modules: https://pytorch.org/docs/stable/nn.html#recurrent-layers
- Understanding LSTM Networks: https://colah.github.io/posts/2015-08-Understanding-LSTMs/
