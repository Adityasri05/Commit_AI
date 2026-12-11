# Sequence Packing for Transformer Training

Variable-length examples create padding waste. Packing concatenates shorter sequences into fixed-length blocks to improve token utilization.

## Correctness matters

Packing is not simply concatenation. If examples should remain independent, use segment-aware or block-diagonal attention so tokens in one example cannot attend to another. Causal masks must still prevent looking ahead. Loss labels at boundaries may need masking to avoid training across unrelated examples.

## Checklist

1. Tokenize consistently and preserve end-of-sequence markers.
2. Keep blocks within the model context limit.
3. Build attention boundaries for the intended objective.
4. Mask padding and cross-example targets.
5. Compare packed and unpacked loss/gradients on a tiny batch.
6. Measure tokens/sec, padding ratio and peak memory.

Position IDs may need resetting per segment depending on architecture. Packing changes batch composition; monitor sequence lengths and data mixture.

References: [Hugging Face data collators](https://huggingface.co/docs/transformers/main_classes/data_collator), [FlashAttention](https://github.com/Dao-AILab/flash-attention)
