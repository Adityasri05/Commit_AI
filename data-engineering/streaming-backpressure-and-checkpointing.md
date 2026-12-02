# Streaming Backpressure and Checkpoint Recovery

A streaming pipeline processes events continuously. If data arrives faster than downstream operators can process it, queues grow, memory is consumed, and end-to-end latency increases. **Backpressure** is the mechanism or behavior that prevents a slow consumer from being overwhelmed.

**Checkpointing** records enough progress and operator state to resume after a failure. Together, these concepts help streaming systems remain stable and recoverable.

## Understand the rate mismatch

Let the incoming rate be lambda events per second and the processing rate be mu.

- If lambda is below mu for a sustained period, the consumer can usually keep up.
- If lambda exceeds mu, backlog grows unless the system scales, slows producers, or drops work.
- Bursty traffic can create temporary lag even when average rates look healthy.

A queue only delays overload; it does not create processing capacity. Measure queue depth, consumer lag, processing time, and oldest-event age.

## Backpressure strategies

1. **Propagate demand:** a downstream operator signals that it is ready for more data, allowing upstream operators to slow down.
2. **Bound queues:** cap memory usage and apply a defined policy when buffers fill.
3. **Scale consumers:** add parallelism when partitions and workload permit it.
4. **Batch efficiently:** group small operations when doing so reduces overhead without violating latency goals.
5. **Load shed deliberately:** reject or sample low-priority work only when the product semantics allow it.
6. **Isolate slow dependencies:** use timeouts, bounded retries, and bulkheads around external services.

Do not silently drop business-critical events to hide a throughput problem.

## Checkpoints and offsets

A checkpoint may include source offsets, operator state, timers, and other progress information. On recovery, the runtime restores the state and resumes from the recorded position.

For a simple message consumer, the ordering of sink writes and offset commits matters:

~~~text
read message at offset n
    |
process and validate
    |
write result to durable sink
    |
commit source offset n + 1
~~~

If the process crashes after the sink write but before the offset commit, the message may be processed again. If the offset is committed before the sink write is durable, a crash can lose the result.

Therefore, a common design is **at-least-once delivery plus an idempotent sink**. The sink can use a stable event ID or a unique key so that replaying an event does not create duplicate effects.

## What exactly-once means

Exactly-once claims must be scoped to the whole data path. A stream processor may provide exactly-once state updates within its checkpoint protocol, but an external database or API may still receive duplicate side effects unless the connector and sink participate in a compatible transaction or idempotency protocol.

Document the guarantee at each boundary: source, processing state, sink, and external side effects.

## Operational checklist

- Use bounded buffers and alert on sustained lag.
- Make retries bounded and classify transient versus permanent failures.
- Persist checkpoints to durable storage.
- Test recovery from a worker crash and a sink outage.
- Keep event IDs stable across retries.
- Make state schema changes compatible with old checkpoints or define a migration plan.
- Monitor checkpoint duration, failures, age, and recovery time.
- Plan for poison messages with a dead-letter or quarantine path.

## Common pitfalls

- Assuming a larger queue solves a sustained throughput deficit.
- Committing offsets before the output is durable.
- Claiming end-to-end exactly-once without validating sink semantics.
- Retrying non-idempotent external actions.
- Ignoring checkpoint storage cost and retention.
- Measuring only throughput while users experience growing event age.

## Practice

Build a small Kafka consumer that writes events to a database table with a unique event_id. Simulate a crash after the database write but before offset commit. Restart the consumer and verify that the unique key prevents a duplicate business record.

## References

- [Apache Flink: Checkpointing](https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpointing/)
- [Apache Kafka: Design and delivery semantics](https://kafka.apache.org/documentation/#semantics)
- [Reactive Streams specification](https://www.reactive-streams.org/)

**Key takeaway:** Backpressure protects a streaming system from overload; checkpointing supports recovery. Delivery guarantees depend on how offsets, state, and sink side effects are coordinated.
