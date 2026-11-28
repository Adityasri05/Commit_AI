# Machine Translation Evaluation Metrics

Machine translation systems convert text from a source language into a target language. Evaluation is difficult because many translations can express the same meaning with different wording, word order, or morphology.

No single automatic metric fully measures translation quality. Choose metrics that match the language pair, use case, and type of error that matters.

## Reference-based evaluation

Reference-based metrics compare a system output with one or more human translations.

### BLEU

BLEU measures modified n-gram precision and applies a brevity penalty so very short outputs are not rewarded simply for matching a few words.

A simplified corpus BLEU expression is:

    BLEU = BP * exp(sum_n w_n * log(p_n))

where p_n is modified n-gram precision and BP is the brevity penalty. Corpus BLEU aggregates counts across the corpus; sentence-level BLEU behaves differently and can be unstable on short sentences.

BLEU is sensitive to tokenization, normalization, and language morphology. State the tokenizer and configuration.

### chrF

chrF compares character n-gram precision and recall. Character-level matching can help with morphologically rich languages and spelling variation. It still relies on surface overlap and can miss semantic errors.

### TER

Translation Edit Rate estimates the number of edits needed to transform a hypothesis into a reference, normalized by reference length. It is interpretable as an edit-distance-style measure, but paraphrases can be penalized even when meaning is preserved.

### Learned metrics

Metrics such as COMET use learned representations and may correlate better with human judgments on some benchmarks. They can still inherit training-data bias, domain mismatch, and language coverage gaps. Record the exact model and version.

## Human evaluation

Human reviewers can assess adequacy, fluency, terminology and named-entity correctness, omissions, additions, hallucinated content, and safety-critical meaning changes.

Use clear rubrics, qualified bilingual reviewers, blinded comparisons where possible, and adjudication for disagreements. Report reviewer setup and inter-annotator agreement.

## Reproducible SacreBLEU example

~~~bash
pip install sacrebleu
sacrebleu references.txt -i hypotheses.txt -m bleu chrf ter
~~~

The reference file and hypothesis file must use the same sentence ordering. Keep source IDs and language-pair metadata so a scoring run can be reproduced.

## A good evaluation workflow

1. Define domain, language pair, direction, and intended users.
2. Build a representative test set with documented references.
3. Keep test examples separate from model training and prompt tuning.
4. Normalize text consistently and record the exact scoring configuration.
5. Report corpus-level metrics and slice results by domain, length, and language phenomena.
6. Review outputs manually, especially high-impact content.
7. Track regressions across model versions using the same test set.

## Common pitfalls

- Comparing BLEU values produced with different tokenizers or settings.
- Treating a single reference as the only valid translation.
- Reporting sentence-level BLEU as if it were corpus BLEU.
- Ignoring low-resource languages and domain terminology.
- Optimizing to the metric instead of meaning and user outcomes.
- Reusing test references during model development.

## Practice

Translate a small set of sentences with two systems. Score both with BLEU, chrF, and TER, then have bilingual reviewers compare adequacy and fluency. Inspect cases where metric rankings disagree with human judgment.

## References

- [SacreBLEU](https://github.com/mjpost/sacrebleu)
- [COMET](https://github.com/Unbabel/COMET)
- [WMT shared tasks](https://www2.statmt.org/wmt/)

**Key takeaway:** Translation evaluation should combine reproducible automatic metrics with human review. Metric configuration and test-set integrity are part of the result.