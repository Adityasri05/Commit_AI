# Word Error Rate and Character Error Rate

Speech recognition converts audio into text. **Word Error Rate (WER)** and **Character Error Rate (CER)** compare a hypothesis transcript with a reference using edit distance.

## Word Error Rate

    WER = (S + D + I) / N

S is substitutions, D deletions, I insertions, and N the number of words in the reference. A minimum-cost alignment determines these counts. WER can exceed 1.0 when insertions are numerous.

CER uses the same formula at character level. It can be useful where word segmentation is difficult or spelling matters.

## Python example

```python
from jiwer import wer, cer

reference = "the quick brown fox"
hypothesis = "the quick fox jumps"

print("WER:", wer(reference, hypothesis))
print("CER:", cer(reference, hypothesis))
```

Install with `pip install jiwer`. Inspect the library's normalization transformations and document them for reproducible evaluation.

## Normalization choices

Decide how to handle punctuation, casing, whitespace, contractions, numbers, abbreviations, and language-specific tokenization. For multilingual speech, normalization may need language-aware rules. Do not normalize away distinctions important to users.

## Aggregation

Corpus-level WER aggregates edit counts across utterances and divides by total reference words. Averaging per-utterance WER gives each utterance equal weight and can produce a different result. State which aggregation is reported.

Report results by accent, language, recording condition, speaker group, and domain where appropriate. A single average can hide systematic failures.

## Limitations

WER treats every word error equally, even when one error changes meaning much more than another. It also depends on reference transcript quality. Human review remains important in high-impact settings.

## Practice

Create reference/hypothesis pairs with known insertions, deletions, and substitutions. Compute WER and CER, then change punctuation and casing normalization and observe the effect.

## References

- [JiWER](https://github.com/jitsi/jiwer)
- Morris, Maier, and Green, *From WER and RIL to MER and WIL: improved evaluation measures for connected speech recognition*.

**Key takeaway:** WER and CER are edit-distance metrics, not complete measures of meaning or user impact. Normalize consistently and inspect errors by subgroup and condition.