# Answerability Detection and Abstention in RAG

## The problem
Retrieval can return plausible but insufficient passages. If a generator is always forced to answer, it may invent details. A reliable RAG system distinguishes questions unsupported by its authorized evidence.

## Separate three decisions
1. **Corpus answerability:** does the indexed source contain sufficient evidence?
2. **Retrieval sufficiency:** did this request retrieve that evidence?
3. **Answer support:** does the proposed answer follow from the retrieved passages?

A query may be answerable in the corpus while retrieval misses it. These decisions need separate diagnostics.

## Signals for abstention
- low retrieval or reranker relevance;
- missing required entities, dates or constraints;
- conflicting evidence passages;
- failed citation or entailment checks;
- explicit absence of the requested fact.

Similarity scores are not calibrated probabilities by default. Choose thresholds on a labelled validation set.

## Cost-sensitive policy
Let C_wrong be the cost of an unsupported answer and C_abstain the cost of declining. Abstain when estimated risk of answering exceeds the abstention cost. Estimate costs with product stakeholders and evaluate by query category.

A useful abstention states what evidence is missing. It must not fabricate a citation to look complete.

## Evaluation
Measure coverage (fraction answered), selective risk (error among answered queries), risk-coverage curve, false-answer rate on unanswerable questions, and correct-abstention rate. Report answerable and unanswerable cases separately.

## Pitfalls
- Strict thresholds can make the system unusable.
- Permissive thresholds create confident hallucinations.
- One retriever score cannot establish factual support.
- Verbal confidence is not calibrated correctness.
- Abstention must respect tenant and document permissions.

## Further reading
- Selective prediction overview: https://arxiv.org/abs/2006.06873
- RAGAS: https://docs.ragas.io/

**Practice:** Add 20 unanswerable questions to a RAG evaluation set and plot error against coverage as the abstention threshold changes.