# Exactly-Once Stream Processing and Idempotent Sinks

## Delivery guarantees are not the whole story

Streaming systems commonly describe at-most-once, at-least-once, and exactly-once processing. These terms describe how records and state updates behave under failures; they do not automatically guarantee that an external side effect happens once.

- **At-most-once:** a record may be lost, but is not processed more than once.
- **At-least-once:** records are retried until acknowledged, so duplicates are possible.
- **Exactly-once within a supported boundary:** state and input offsets are committed atomically by the processing system.

If a consumer writes to a database and crashes before acknowledging its offset, it may process the same record again. The sink must therefore be designed for retries.

## Idempotent sink design

An operation is idempotent when applying it repeatedly has the same effect as applying it once. Common approaches:

1. Give every event a stable event ID.
2. Enforce a unique constraint on that ID at the sink.
3. Use an atomic transaction to insert the event and update derived state.
4. On duplicate-key conflict, treat the event as already applied.
5. Keep deduplication state for at least the maximum replay and retention horizon.

For example, a database table can use `event_id` as a primary key. A plain “check then insert” without a transaction is unsafe because two workers can race.

## Transactional outbox

When an application must update its database and publish an event, a dual write can fail between the two operations. The transactional outbox writes the business change and an outbox row in one database transaction. A separate publisher retries delivery; consumers deduplicate using the stable event ID.

This provides reliable eventual publication, not magical exactly-once network delivery.

## Operational checklist

- Define the boundary of the guarantee: broker, processor state, sink, or full business workflow.
- Use deterministic event IDs and idempotent writes.
- Make offset commits occur only after the intended sink operation succeeds.
- Test crashes before and after sink writes, acknowledgements, and checkpoint commits.
- Monitor duplicate rates, retry counts, lag, and deduplication-window expirations.
- Make replay safe before using historical backfills.

## Common mistakes

A broker's exactly-once feature does not automatically cover arbitrary HTTP calls, email, payment APIs, or databases. A successful checkpoint also does not prove a downstream side effect was completed unless the sink participates in the transaction protocol.

## Practice

Implement a consumer that writes events into SQLite with a unique event ID. Simulate processing the same event repeatedly and verify that the business aggregate changes only once. Then add a crash between the insert and acknowledgement and explain why the unique constraint matters.

## References

- [Apache Kafka design: message delivery semantics](https://kafka.apache.org/documentation/#semantics)
- [Transactional Outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html)
