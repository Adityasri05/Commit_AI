# Parent-Child Retrieval and Hierarchical Indexing for RAG

A RAG system often needs two competing properties:

- Small passages make it easier to retrieve the exact statement relevant to a query.
- Larger passages preserve definitions, qualifications, and surrounding context needed to answer correctly.

**Parent-child retrieval** addresses this by indexing small child chunks while retaining a link to a larger parent section or document span.

## How the pattern works

1. Parse a source document and preserve its stable document ID, section hierarchy, page or character offsets, version, and access-control metadata.
2. Create larger parent sections that represent coherent context, such as a heading and its paragraphs.
3. Split each parent into smaller child passages for embedding and retrieval.
4. Store each child with a parent ID and source metadata.
5. At query time, retrieve the most relevant child passages.
6. Deduplicate parent IDs and fetch the corresponding parent context.
7. Provide the parent or a bounded surrounding window to the generator, along with source locations for citations.

The child is the retrieval unit; the parent is the context unit. They need not have the same size.

## Simple data model

~~~python
children = [
    {
        "child_id": "doc7-section2-c1",
        "parent_id": "doc7-section2",
        "text": "A small passage containing a precise definition...",
        "source": "handbook.pdf",
        "page": 12,
    },
    {
        "child_id": "doc7-section2-c2",
        "parent_id": "doc7-section2",
        "text": "A following passage containing an important limitation...",
        "source": "handbook.pdf",
        "page": 12,
    },
]

# Assume retrieved_children is ordered by retrieval relevance.
parent_ids = list(dict.fromkeys(
    item["parent_id"] for item in retrieved_children
))
selected_parents = [parent_store[parent_id] for parent_id in parent_ids]
~~~

The example assumes a parent store and an ordered retrieval result. A production implementation should fetch parents in batches and enforce permissions before returning any text.

## Design choices

- **Parent size:** too small and the context problem remains; too large and prompts become noisy or exceed the context budget.
- **Child size:** small enough for precise matching, but large enough to retain meaningful semantics.
- **Expansion policy:** return the full parent, adjacent children, or a token-limited window based on the document type.
- **Deduplication:** several retrieved children may belong to one parent; avoid sending repeated copies.
- **Ranking:** preserve child relevance scores and decide how to order expanded parent contexts.
- **Versioning:** child and parent records must point to the same source version.

## Security and provenance

Apply tenant and document permissions during retrieval and again when expanding to parents. A permitted child must never cause an unauthorized parent section to be fetched. Preserve source offsets, page numbers, and document versions so generated citations can be checked against the original material.

When a document changes, rebuild or invalidate the affected child and parent records together. A stale child pointing to a replaced parent can return misleading context.

## Evaluation

Compare child-only retrieval with parent expansion using the same query set. Measure Recall@k, answer faithfulness, citation correctness, duplicate context, prompt tokens, and latency. Evaluate both retrieval relevance and final answer quality; a larger context is not automatically better.

## Common pitfalls

- Retrieving a child and returning the entire book as context.
- Expanding parents before checking authorization.
- Forgetting to deduplicate multiple children from one parent.
- Losing page or section offsets needed for citations.
- Mixing parent and child records from different document versions.
- Assuming larger context always improves answer quality.

## Practice

Index a small collection of policy documents twice: once with ordinary chunks and once with child chunks linked to parent sections. Test questions that require a definition plus its nearby exception. Compare retrieval recall, answer support, token use, and citation accuracy.

## References

- [LlamaIndex: Auto-merging retriever](https://docs.llamaindex.ai/en/stable/examples/retrievers/auto_merging_retriever/)
- [LangChain: Parent document retriever](https://python.langchain.com/docs/how_to/parent_document_retriever/)

**Key takeaway:** Parent-child retrieval separates precise matching from context delivery. The technique works only when parent expansion preserves permissions, provenance, version consistency, and a bounded context budget.
