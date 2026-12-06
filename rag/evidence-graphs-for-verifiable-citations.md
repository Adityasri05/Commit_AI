# Evidence Graphs for Verifiable RAG Citations

A RAG answer can cite relevant-looking passages while making claims those passages do not support. An evidence graph makes the relationship between claims and source spans explicit.

## Data model
- **Source nodes:** document, page, table, paragraph or image region.
- **Claim nodes:** atomic statements proposed for the answer.
- **Edges:** supports, contradicts or qualifies.
- **Provenance:** document version, access policy, extraction method and location.

One citation may support a date but not a causal explanation in the same sentence. Decompose compound statements into checkable claims.

## Verification workflow
1. Retrieve candidate evidence.
2. Draft atomic claims from retrieved spans.
3. Attach each claim to exact offsets or page regions.
4. Run entailment checks as an aid, not a substitute for review.
5. Remove or qualify unsupported claims.
6. Render citations resolving to the original version and location.

## Example record
```json
{
  "claim_id": "c17",
  "text": "The service retains logs for 30 days.",
  "evidence": [{
    "document_id": "policy-v3",
    "page": 4,
    "span": [812, 861],
    "relation": "supports"
  }]
}
```
Offsets must refer to a stable extracted-text version. Store a content hash so citations can be checked after re-ingestion.

## Evaluation
Measure claim coverage, citation precision, citation completeness and source freshness. Include contradictory sources and version changes in tests.

## Security and pitfalls
Check authorization before exposing spans. A citation URL must not bypass permissions. Model summaries are not primary evidence. Preserve conflicts between sources rather than silently selecting one.

## References
- [RAGAS](https://docs.ragas.io/)
- [ALCE: Automatic LLMs' Citation Evaluation](https://arxiv.org/abs/2305.14627).