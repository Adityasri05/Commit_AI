# Video Action Recognition

Video action recognition assigns a label to a temporal clip. Unlike image classification, a model must use both appearance and motion.

## Model families

- 2-D CNNs classify sampled frames and aggregate features. They are efficient but may miss motion order.
- 3-D CNNs convolve across time and space, learning local motion patterns at higher compute cost.
- Two-stream models combine RGB appearance with optical-flow motion features.
- Video transformers use space-time attention, offering long-range interactions at substantial token and memory cost.

## Data and evaluation

Decode clips consistently, sample frames at a documented rate, preserve temporal order, and split by video source, subject, or recording session to prevent near-duplicate leakage.

Report top-1/top-5 accuracy, per-class recall, confusion matrices, and latency per clip. For imbalanced classes, macro-F1 can expose failures hidden by overall accuracy. Evaluate different camera conditions and clip lengths.

## Exercise and pitfalls

Compare a single-frame classifier, mean-pooled multi-frame baseline, and lightweight video model using fixed frame counts and resolutions. Plot accuracy against inference time.

Randomly splitting adjacent clips inflates scores. Temporal sampling can miss brief actions, background cues can become shortcuts, and optical-flow preprocessing cost must be included in latency.

References:
- Quo Vadis, Action Recognition?: https://arxiv.org/abs/1705.07750
- PyTorchVideo: https://pytorchvideo.org/

Key takeaway: evaluate video models as temporal systems, including sampling policy, source-level splits, and end-to-end cost.
