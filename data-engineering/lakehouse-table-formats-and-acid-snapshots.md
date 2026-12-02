# Lakehouse Table Formats and ACID Snapshots

A data lake stores files in object storage, while a data warehouse provides managed analytical tables and query behavior. A **lakehouse table format** adds table-level metadata and transaction semantics over data files, making large datasets easier to update, query, and evolve.

Apache Iceberg, Delta Lake, and Apache Hudi are widely used open table-format projects. They are not interchangeable databases, and their features, APIs, and engine support differ by version.

## What the table format adds

A folder of Parquet files alone does not define a reliable transactional table. A table format typically maintains metadata describing which data files belong to a table and which version of the table a reader should see.

Important capabilities include:

- **Atomic commits:** readers should see a committed table version rather than a partially written update.
- **Snapshot isolation:** a query reads a consistent snapshot even while another writer commits changes.
- **Schema evolution:** columns can be added, renamed, or promoted under defined compatibility rules.
- **Time travel:** query an earlier snapshot for reproducibility or recovery, subject to retention.
- **Partition evolution:** change how data is partitioned without requiring every old file to be rewritten immediately.
- **Compaction:** rewrite many small files into fewer, more efficient files.

The exact guarantees depend on the engine, catalog, storage layer, and write protocol.

## High-level comparison

| Format | Common strengths and design focus |
|---|---|
| Apache Iceberg | Open table metadata, snapshot-based planning, partition evolution, and broad engine interoperability |
| Delta Lake | Transaction log, ACID commits, schema enforcement/evolution, and close integration with the Delta ecosystem |
| Apache Hudi | Incremental data processing, record-level upserts, and table services for managing file layouts |

Choose based on workload and ecosystem support rather than a feature checklist alone. Verify which operations are supported by the specific engine versions you plan to run.

## Typical write lifecycle

1. A writer reads the current table metadata or snapshot.
2. It writes new data files without exposing an incomplete table version.
3. It creates metadata describing the intended change.
4. The commit protocol attempts to publish the new table version.
5. Readers resolve a consistent committed snapshot.
6. Background maintenance may compact files or expire old snapshots according to policy.

Concurrent writers need conflict detection and retry behavior. A successful file upload does not by itself mean the table transaction committed.

## Why snapshots matter for ML

A training run should be reproducible against a known data snapshot. Record the table identifier, snapshot or commit reference, schema version, query, and feature transformation version alongside the model artifact.

For example, a training pipeline can read the same historical snapshot after new events arrive. This helps investigate whether a model change came from code, features, or a changed dataset.

## Operational concerns

- Small files increase metadata and scheduling overhead; plan compaction.
- Snapshot retention must balance recovery needs with storage cost and privacy deletion obligations.
- Schema changes require compatibility checks in downstream jobs.
- Concurrent writes need an explicit conflict and retry policy.
- Partition design should match filters and data volume; avoid extreme cardinality.
- Catalog availability and permissions are part of the table's reliability and security boundary.

## Common pitfalls

- Treating a table format as a replacement for data modeling and quality checks.
- Assuming every engine supports every table operation.
- Expiring snapshots without considering reproducibility or retention requirements.
- Forgetting that deleting a row from a current snapshot may not immediately remove older physical data files.
- Running compaction concurrently without understanding the format's commit protocol.

## Practice

Create a small Parquet dataset and load it into one table format supported by your local engine. Append data, update a record, inspect the current snapshot, and query an earlier snapshot. Record which operations your chosen engine supports and how schema changes are handled.

## References

- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)
- [Delta Lake documentation](https://docs.delta.io/latest/)
- [Apache Hudi documentation](https://hudi.apache.org/docs/overview/)

**Key takeaway:** A lakehouse table format adds transactional metadata and versioned snapshots around data files. For ML, the key benefit is reliable, traceable reads and writes—not simply storing Parquet in object storage.
