# Speculative Decoding for Faster LLM Generation

Speculative decoding accelerates autoregressive generation by using a faster draft model to propose several tokens, then using the target model to verify them. With the standard acceptance procedure, output distribution can remain identical to ordinary target-model sampling while reducing expensive sequential target-model steps.

## Basic process

1. The draft model proposes a short block of candidate tokens.
2. The target model evaluates the candidate block in parallel.
3. Candidates are accepted according to a probability-based rule.
4. At the first rejection, a corrected token is sampled from the appropriate residual distribution.
5. Generation continues from the accepted prefix.

For greedy decoding, verification can accept the longest candidate prefix that matches the target model's greedy choices.

## Why it can help

The draft model is cheaper and can propose multiple tokens quickly. The target model verifies a block in fewer sequential passes. Speedup depends on draft quality, acceptance rate, block length, hardware, and batching.

## Trade-offs

- A weak draft model causes frequent rejection and extra work.
- A large draft block may waste computation.
- Draft and target tokenization must be compatible for the selected algorithm.
- Memory and scheduling overhead can erase gains for short prompts.
- The best draft model can vary by task and target model.

## Evaluation

Measure end-to-end tokens per second, time to first token, inter-token latency, acceptance rate, target-model calls, and output quality. Compare at the same sampling settings and workload mix. Do not report theoretical speedup as measured serving performance.

## Variants

- Draft-model speculation with a smaller language model.
- Self-speculation using intermediate or early-exit components.
- Prompt lookup using likely continuations from repeated prompt text.

## Practice

Benchmark a target model with and without a draft model on short and long prompts. Plot speedup against acceptance rate and concurrency.

## References

- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)
- [Hugging Face assisted decoding](https://huggingface.co/docs/transformers/generation_strategies)

**Key takeaway:** Speculation reduces sequential target-model work when draft proposals are accepted often enough; measure the complete serving path to know whether it helps.
