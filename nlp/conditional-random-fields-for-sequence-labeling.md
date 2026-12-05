# Conditional Random Fields for Sequence Labeling

A Conditional Random Field (CRF) models a structured output—such as a tag sequence—conditioned on an observed input sequence. Linear-chain CRFs are useful for named-entity recognition and other token-labeling tasks.

## Why not classify tokens independently?
Independent token classifiers can produce invalid transitions, such as an `I-PER` tag beginning a sequence under BIO tagging. A CRF scores the entire tag sequence and learns dependencies between neighboring labels.

## Linear-chain formulation
For tokens \(x_{1:T}\) and labels \(y_{1:T}\):

\[
P(y\mid x)=\frac{\exp(S(x,y))}{Z(x)},\quad
S(x,y)=\sum_{t=1}^{T}[\phi_t(y_t,x)+\psi(y_{t-1},y_t)].
\]

\(\phi\) scores token-label compatibility; \(\psi\) scores transitions. The partition function sums over all possible label sequences.

## Training and inference
- Train by maximizing conditional log-likelihood.
- Compute the partition function with the forward algorithm.
- Decode the best sequence with Viterbi.
- Mask padding so padded positions do not contribute to scores or loss.

These dynamic programs avoid enumerating every possible sequence. A simple linear-chain implementation is typically quadratic in the number of labels per token.

## Where CRFs fit
A CRF can sit on top of contextual token representations from a BiLSTM or transformer. It is useful when label-transition structure matters, although a transformer token classifier with constrained decoding may be sufficient for some tasks.

## Pitfalls
- BIO/BILOU conventions must be consistent.
- Padding masks and sequence boundaries are easy to mishandle.
- A CRF cannot fix poor representations or annotation quality.
- Entity-level precision, recall, and F1 are more informative than token accuracy alone.

## References
- Lafferty, McCallum & Pereira, *Conditional Random Fields* (2001): https://repository.upenn.edu/cis_papers/159
- sklearn-crfsuite: https://sklearn-crfsuite.readthedocs.io/

**Practice:** compare a token classifier with and without a CRF layer using entity-level F1 and invalid BIO transition counts.
