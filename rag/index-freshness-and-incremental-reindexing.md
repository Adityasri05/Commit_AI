# RAG Index Freshness and Incremental Reindexing

A RAG system is only as current as the documents it retrieves. If a source changes or is deleted but the vector index is not updated, the application may return stale, contradictory, or unauthorized information.

Index freshness is a data-engineering and correctness requirement, not merely a retrieval-quality setting.

## Model the document lifecycle

Give each source document a stable identifier and track source system and canonical location, source version or content hash, last modified time and ingestion time, parser and chunker versions, embedding model and version, chunk IDs and index generation, access-control metadata, and deletion or tombstone status.

A chunk ID should be deterministic for a document version and chunk identity. Avoid relying only on array positions if small edits can shift every later chunk.

## Incremental update workflow

When a source changes:
1. Receive a change event or discover it during a scheduled scan.
2. Fetch the authoritative source version.
3. Compute a content hash and skip work if unchanged.
4. Parse and chunk using a versioned pipeline.
5. Generate embeddings for changed chunks.
6. Upsert new chunks with metadata.
7. Remove or deactivate obsolete chunk IDs.
8. Mark the document version indexed only after required operations succeed.

Make each stage idempotent so retries do not create duplicate chunks.

## Deletions and tombstones

A deleted source should not disappear from the source system while remaining searchable in the vector store. Record a deletion event, revoke access immediately where required, and remove or filter corresponding index entries.

For compliance-sensitive data, define how deletion propagates to vector stores, lexical indexes, caches, copied parent documents, analytics and evaluation datasets, backups and replicas.

The exact retention behavior depends on legal and operational requirements. A tombstone can coordinate deletion, but is not proof that every copy has been erased.

## Embedding and schema migrations

Changing the embedding model or dimensionality may require a full re-embedding. Do not mix vectors from incompatible embedding spaces unless the system explicitly supports that design.

A safer migration pattern is:
1. Build a new versioned index.
2. Re-embed a representative corpus.
3. Run retrieval regression tests.
4. Compare latency, cost, and answer quality.
5. Switch traffic to the new index.
6. Retain the old index briefly for rollback, subject to retention rules.

## Freshness metrics

Track source-to-index lag, percentage of changed documents successfully indexed, failed and retrying documents, stale chunk count, deletion propagation delay, embedding and storage cost, and retrieval results by document version.

Define an SLO such as “95% of supported source changes searchable within a stated interval.” The target should reflect the product's freshness requirement.

## Example event-processing pseudocode

~~~python
def process_document_event(event):
    document_id = event.document_id
    source = fetch_authoritative_document(document_id)

    if source.is_deleted:
        revoke_document_access(document_id)
        delete_all_indexed_chunks(document_id)
        record_tombstone(document_id, source.version)
        return

    content_hash = hash_content(source.content)
    if already_indexed(document_id, source.version, content_hash):
        return

    parsed = parse_document(source.content)
    chunks = chunk_with_stable_ids(parsed, document_id, source.version)
    vectors = embed(chunks)

    upsert_chunks(vectors, metadata=source.metadata)
    delete_chunks_not_in_current_version(document_id, source.version)
    mark_indexed(document_id, source.version, content_hash)
~~~

This illustrates the sequence; production needs transactional boundaries, retry handling, event deduplication, and a strategy for partial failures.

## Common pitfalls

- Updating new chunks but leaving obsolete chunks searchable.
- Treating ingestion success as proof that retrieval sees the latest version.
- Ignoring deletes, permissions, and caches.
- Mixing vectors from incompatible embedding models.
- Using unstable chunk IDs that create duplicates after minor edits.
- Marking a document complete before all index operations succeed.

## Practice

Build a tiny file-based RAG corpus. Modify, rename, and delete documents, then verify retrieval returns only the current version. Simulate a failed embedding job and confirm retries are safe.

## References

- [Qdrant: Points and payloads](https://qdrant.tech/documentation/concepts/points/)
- [Weaviate: Data import and updates](https://weaviate.io/developers/weaviate/manage-data/import)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)

**Key takeaway:** Reliable RAG needs versioned ingestion, idempotent updates, explicit deletion handling, and measurable source-to-index freshness.