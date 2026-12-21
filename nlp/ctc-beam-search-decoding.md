# CTC Beam Search Decoding for Speech Recognition

Connectionist Temporal Classification (CTC) trains sequence models when input frames and target labels are not aligned. At inference, the model emits token probabilities for each frame. Decoding converts these frame-level distributions into a token sequence.

## Greedy decoding

Greedy decoding chooses the most likely token at every frame, then collapses adjacent repeats and removes the blank symbol. It is fast, but not guaranteed to produce the most probable output sequence because many frame paths can collapse to the same label sequence.

## Beam search

Beam search retains several promising partial hypotheses at each frame. Each hypothesis tracks probabilities for paths ending in blank and non-blank tokens. Repeated-label handling matters: a repeated symbol without an intervening blank collapses, while the same symbol separated by blank can appear twice.

A language model can be combined with acoustic scores to favor plausible word sequences. Tune scoring weights and insertion bonuses on validation data.

## Decoding outline

1. Initialize the beam with the empty prefix.
2. For each frame, expand candidate prefixes using likely tokens.
3. Update blank-ending and non-blank-ending probabilities using CTC recurrence rules.
4. Merge paths that collapse to the same output prefix.
5. Prune to the top B prefixes.
6. Return the best hypothesis, optionally with language-model scoring.

A naive beam search over raw strings mishandles CTC collapse semantics; the recurrence must distinguish repeated-token extensions from paths that include a blank.

## Practical libraries

Use a tested decoder such as torchaudio's CTC decoder or a maintained speech toolkit. Define blank index, vocabulary, token-to-text conversion, beam width, language-model score, and normalization.

## Evaluation and trade-offs

Larger beams may improve recognition but increase latency and memory. Evaluate WER/CER on held-out data and measure real-time factor, latency, and memory. Compare greedy and beam outputs with the same model and normalization.

## Common pitfalls

- Removing blanks before merging repeated paths.
- Treating greedy path probability as sequence probability.
- Using a language model with mismatched vocabulary or tokenizer.
- Tuning beam width on the test set.
- Comparing WER with different text normalization.
- Assuming a wider beam always improves quality.

## Practice

Use a small CTC model or synthetic frame probabilities. Implement greedy collapse, then use a library beam decoder and compare hypotheses, WER, and latency.

## References

- Graves et al., *Connectionist Temporal Classification* (2006): https://www.cs.toronto.edu/~graves/icml_2006.pdf
- [TorchAudio CTC decoder tutorial](https://pytorch.org/audio/stable/tutorials/asr_inference_with_ctc_decoder_tutorial.html)

**Key takeaway:** CTC beam search combines multiple frame-level paths into sequence hypotheses. Correct blank and repeated-token handling is essential.