# Speculative Decoding Trade-offs for LLM Inference

Speculative decoding accelerates autoregressive generation by using a smaller draft model to propose tokens, then having a larger target model verify them. With a correct acceptance/correction procedure, the output distribution can remain the target model's distribution.

## Basic flow
1. Draft model proposes (k) tokens.
2. Target model evaluates the proposal in a verification pass.
3. Accept the longest valid prefix under the algorithm.
4. If a token is rejected, sample a correction from the appropriate residual distribution.
5. Continue from the accepted prefix.

Greedy speculative decoding accepts draft tokens matching target greedy choices. Sampling algorithms need mathematically correct rejection/correction; simply accepting high-probability tokens changes the distribution.

## When it helps
The target model can verify multiple positions efficiently, reducing serial decoding steps. Benefits depend on draft quality, target/draft compatibility, batch size, memory bandwidth and sequence length.

## Measurements
Benchmark tokens/second, time-to-first-token, inter-token latency, acceptance rate, GPU utilization and memory. Keep prompt sets, output lengths, sampling parameters and hardware constant. Include short and long prompts.

## Limitations
Low acceptance adds overhead. A large draft model can erase the benefit. High concurrency may already saturate the target. Different tokenizers complicate verification. Do not claim distributional equivalence unless the implemented algorithm guarantees it.

## Practice
Measure acceptance by task type: code completion, constrained output and conversational text can have different predictability.

## References
- Leviathan et al., [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)
- [Hugging Face assisted generation](https://huggingface.co/docs/transformers/generation_strategies).