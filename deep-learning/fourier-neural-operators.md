# Fourier Neural Operators

Fourier Neural Operators (FNOs) learn mappings between functions, such as an initial physical field and its future state. They are used as fast surrogates for parameterized partial differential equations (PDEs).

## Core idea

An FNO layer combines a pointwise channel transformation with a global operator implemented in Fourier space:
1. Apply an FFT to spatial features.
2. Multiply selected low-frequency modes by learned complex weights.
3. Transform back with an inverse FFT.
4. Combine with a local linear path and nonlinearity.

Spectral multiplication gives a global receptive field efficiently. Truncating modes imposes a low-frequency bias but may lose sharp local structure.

## Practical workflow

Generate solutions of a 2-D diffusion equation across different initial conditions and diffusivities. Train on some parameter ranges and hold out others. Evaluate both on the training grid and a finer grid. Compare with a U-Net or convolutional baseline.

Track relative L2 error, conservation residuals, inference time, and performance on unseen physical regimes. Resolution transfer is something to test, not assume.

## Pitfalls

FFT representations need careful boundary handling; periodic assumptions may be inappropriate. Randomly splitting neighboring grid samples exaggerates generalization. Low pixel error does not guarantee physical validity, so include domain constraints in evaluation.

References:
- Li et al., Fourier Neural Operator for Parametric PDEs: https://arxiv.org/abs/2010.08895
- NeuralOperator library: https://github.com/neuraloperator/neuraloperator

Key takeaway: FNOs learn operators over fields; validate physical constraints and resolution transfer explicitly.
