# Factuality Evaluation for Indic-Language Models

Multilingual capability scores do not guarantee factual accuracy in every language. A model may translate a question correctly yet retrieve a wrong entity, confuse transliterations, or answer with plausible but unsupported details.

## Build a useful evaluation set

Create parallel or carefully aligned questions across languages such as Hindi, Bengali, Tamil, Telugu, and English. Store:
- a stable question ID and language/script;
- the expected answer and acceptable aliases;
- evidence URLs or source passages with publication dates;
- entity and relation labels where possible;
- annotator confidence and adjudication status.

Do not translate every English benchmark mechanically. Include native phrasing, code-mixing, spelling variants, honorifics, and culturally local entities.

## Metrics

Report exact match only when answer normalization is defensible. Also measure:
- **Evidence-supported correctness:** whether each factual claim follows from the cited source;
- **Entity/relation accuracy:** whether the right person, place, date, or relation was selected;
- **Abstention quality:** whether the model declines when evidence is absent;
- **Language-wise coverage:** sample count and performance for each language and script.

Use macro averages alongside sample-weighted averages so high-resource languages do not hide weak low-resource performance. Add confidence intervals and paired comparisons on the same questions.

## Practical evaluation protocol

1. Freeze model version, prompt, decoding settings, and retrieval corpus.
2. Split by underlying fact/entity, not merely by translated question, to prevent cross-language leakage.
3. Have fluent annotators independently label answers and evidence; adjudicate disagreements.
4. Blind graders to model identity and randomize answer order.
5. Audit a sample of automatic-judge decisions against human labels.
6. Publish per-language error slices and examples, not only one aggregate score.

## Example error taxonomy

| Error | Example |
|---|---|
| Entity confusion | Two people with similar transliterated names are conflated |
| Temporal mismatch | A former office-holder is presented as current |
| Unsupported detail | Correct answer contains an invented date |
| Script normalization | Search misses a valid spelling variant |
| Code-mix failure | Hindi question with English technical terms is misread |

## Pitfalls

- Treating translation quality as factuality.
- Reporting only an overall multilingual average.
- Using the same fact in training examples and test translations.
- Letting an LLM judge be the sole source of ground truth.
- Ignoring source freshness for time-sensitive questions.

## Small project

Build a 100-question Hindi/English paired set about public, verifiable facts. Compare a base model with a retrieval-augmented version. Annotate claims against dated sources and report accuracy, citation support, abstention, and confidence intervals separately.

## References

- [FLORES-200 multilingual evaluation dataset](https://github.com/facebookresearch/flores)
- [XNLI cross-lingual natural language inference](https://github.com/facebookresearch/XNLI)
- [HELM: Holistic Evaluation of Language Models](https://crfm.stanford.edu/helm/)

**Key takeaway:** multilingual evaluation must measure factual support per language, not assume that success in English transfers automatically.
