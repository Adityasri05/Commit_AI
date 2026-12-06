# Kafka Consumer Groups for ML Streaming Pipelines

Kafka topics contain ordered partition logs. A consumer group distributes partitions among members so feature pipelines and inference services can scale horizontally.

## Mental model
- A topic contains one or more partitions.
- Each record has an offset within its partition.
- Consumers in one group divide partition assignments.
- A committed offset records the group's recovery position.
- Rebalancing changes assignments when consumers join or fail.

One partition is actively read by at most one consumer in a group. Six partitions therefore cap parallel consumers at six for that topic.

## ML example
A clickstream topic can feed a feature aggregation group and a separate online scoring group. Different group IDs let both applications read the same events independently. Key by entity ID when per-entity ordering matters; avoid hot keys.

## Delivery semantics
- **At-most-once:** commit before processing; failures can lose work.
- **At-least-once:** process then commit; failures can replay records.
- **Exactly-once:** requires correctly scoped Kafka transactions and compatible sinks. An external database write is not automatically included.

Design processing to be idempotent with event IDs, deduplication windows, upserts and deterministic aggregation.

## Monitor
Consumer lag, processing latency, rebalance frequency, failed records, partition skew and dead-letter volume. Lag alone does not prove feature correctness.

## Pitfalls
Committing before durable output can lose features. Long model calls can exceed poll/session limits and trigger rebalances. Adding partitions can affect key-order assumptions. Reprocessing old events needs explicit event-time handling.

## References
- [Kafka consumer configuration](https://kafka.apache.org/documentation/#consumerconfigs)
- [Kafka design](https://kafka.apache.org/documentation/#design).