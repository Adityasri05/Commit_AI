# Late-Arriving Data and Event-Time Corrections

Event time is when something happened; processing time is when a pipeline received it. Devices reconnect, sensors buffer events and upstream systems replay records. Treating arrival time as event time can distort rolling features and labels.

## Watermarks and allowed lateness
A watermark estimates how complete event-time data is up to a timestamp. Events arriving behind it may be dropped, sent to a side output or used to revise prior results. A watermark is an operational estimate, not proof that no earlier event exists.

## ML implications
For a feature such as purchases in the 24 hours before prediction time, include only events whose event time precedes that prediction time and whose availability would have been known then. Late corrections need a traceable revision policy.

## Design checklist
- Store event time, ingestion time and stable source event ID.
- Deduplicate using event identifiers.
- Define allowed lateness and correction semantics.
- Make aggregations replayable and idempotent.
- Version snapshots used for training.
- Monitor late-event rate and correction volume.

## Pitfalls
Processing-time joins can introduce future leakage. Dropping late data silently can bias disconnected regions. Replaying without deduplication inflates counts. Backfills must use the same feature logic as online serving.

## References
- Apache Flink event time: https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/
- Apache Beam guide: https://beam.apache.org/documentation/programming-guide/
