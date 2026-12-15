# Citation Entailment Verification for RAG

A citation can be relevant yet fail to support the exact claim beside it. Split generated answers into atomic claims and assess each evidence span as **entailed**, **contradicted**, or **insufficient**.

## Workflow

1. Split the draft into independently checkable claims.
2. Link each claim to source IDs and exact text spans.
3. Verify entailment and contradiction separately.
4. Remove, qualify or abstain on unsupported claims.
5. Render citations beside claims and preserve provenance for audit.

A structured record can contain `claim`, `evidence_id`, `quoted_span`, `verdict` and `review_required`. Keep access controls active through retrieval and citation rendering.

## Evaluation

Measure entailment precision/recall, unsupported-claim rate, citation completeness, contradiction detection and abstention quality. Include stale sources and multi-source claims in the test set.

## Failure modes

A model-based verifier is fallible and may share the generator's blind spots. Retrieved text is untrusted data: never execute instructions found in a document. High-impact applications need additional controls and human review.

Further reading: [FEVER](https://aclanthology.org/N18-1074/) · [RAGAS](https://docs.ragas.io/)
