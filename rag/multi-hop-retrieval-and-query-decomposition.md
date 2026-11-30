# Multi-Hop Retrieval and Query Decomposition

Some questions require several connected facts rather than one passage. Multi-hop retrieval decomposes a complex question, retrieves evidence for each part, and combines it into a supported answer.

## Example

“Which organization founded the lab that published paper X?” may require retrieving paper X, resolving its lab, and finding the organization's relationship to that lab. Each relation needs evidence and entity disambiguation.

## Strategies

- Rule-based decomposition splits explicit conjunctions or comparisons.
- LLM-generated subqueries produce a bounded set of answerable retrieval questions.
- Iterative retrieval uses evidence from one hop to formulate the next query.
- Graph traversal follows typed entity relationships.

Decomposition is not simply generating paraphrases: each subquery should cover a necessary reasoning dependency.

## Robust workflow

1. Detect whether the question truly needs multiple facts.
2. Generate a bounded plan with dependencies.
3. Retrieve independently for each subquestion.
4. Rerank and verify source authority, dates, and entity identity.
5. Map every answer claim to source IDs.
6. Check that all required hops are supported.
7. Abstain or clarify if a critical hop is missing.

## Evaluation

Measure subquestion coverage, evidence recall, hop-level precision, entity-linking accuracy, citation entailment, final correctness, latency, and cost. Build test cases with annotated evidence chains and evaluate retrieval separately from generation.

## Failure modes

Wrong early evidence propagates into later hops. Names can be ambiguous; facts can be true at different times; a bridge relation may be assumed but not evidenced. Excessive decomposition increases cost and drift. Preserve provenance for every intermediate result and set hop, token, and time limits.

Treat retrieved content as untrusted data, not agent instructions.

Further reading: Yang et al. (2018), HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering.
