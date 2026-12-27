# Budgeted Evidence Search over Heterogeneous Data Lakes

A deep-research system may need evidence from thousands of tables, documents, and datasets. Repeatedly retrieving the most locally relevant passages can over-focus on one promising region and miss evidence elsewhere. Under a fixed token, latency, or tool-call budget, retrieval becomes a search-allocation problem.

## From flat retrieval to structured search

A practical architecture has four stages:

1. **Inventory:** collect table schemas, document metadata, descriptions, owners, and freshness.
2. **Region formation:** cluster evidence into semantic groups such as subject areas, entities, time periods, or source systems.
3. **Candidate search:** retrieve representative evidence from multiple regions.
4. **Adaptive refinement:** spend additional budget where evidence is relevant, uncertain, contradictory, or incomplete.

The region structure is an index for exploration, not a substitute for inspecting source records.

## Exploration and exploitation

Exploitation retrieves more from a region that already looks useful. Exploration probes regions that have not yet received enough attention. A simple policy can reserve a fraction of the budget for underexplored regions and allocate the rest based on relevance and evidence gaps.

For each region, track retrieval cost, evidence quality, novelty, and unresolved questions. Avoid treating a language model's confidence as a calibrated probability unless it has been validated.

## Evidence ledger

Maintain a structured ledger for each claim:

- claim identifier and wording;
- supporting and contradicting source references;
- source timestamp and freshness;
- retrieval query and region;
- evidence quality and unresolved ambiguity;
- whether the claim is directly observed or inferred.

This prevents repeated retrieval from silently turning one weak source into apparent consensus.

## Evaluation

Compare flat top-k retrieval with region-aware search under the same budget. Measure claim coverage, source diversity, contradiction discovery, answer correctness, cost, and latency. Use a gold set with evidence from multiple regions; otherwise a benchmark may reward the same narrow retrieval behavior it is meant to diagnose.

## Pitfalls

- Clustering sources so broadly that distinct evidence becomes indistinguishable.
- Treating region coverage as proof of factual coverage.
- Repeatedly retrieving near-duplicate passages.
- Ignoring source freshness and access permissions.
- Using answer fluency as the only evaluation metric.
- Failing to preserve evidence provenance across summarization.

## Practice

Create a small data lake from CSV tables and Markdown documents about a single domain. Build a metadata inventory, group sources by topic, and compare a flat vector search baseline with a budgeted region-first strategy. Use questions whose answers require at least two different source groups.

## References

- Agarwal et al., *Baikal: Structured Search for Deep Research over Data Lakes* (arXiv:2607.27726, revised 13 Dec 2026): https://arxiv.org/abs/2607.27726
- OpenLineage: https://openlineage.io/

**Key takeaway:** Deep research quality depends not only on ranking relevant passages, but also on deciding where to look next and tracking which evidence supports each claim.