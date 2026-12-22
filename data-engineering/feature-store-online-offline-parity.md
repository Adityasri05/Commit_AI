# Online and Offline Feature Store Consistency

Feature stores manage reusable model inputs across training and inference. Their central challenge is ensuring that offline training features represent what would have been available at the time a prediction was made.

## Two serving paths

- **Offline store:** Large historical datasets for training, batch scoring, and analysis.
- **Online store:** Low-latency key-value access to the latest feature values for real-time inference.

Both paths should implement the same feature definitions, even when their storage systems and execution engines differ.

## Point-in-time correctness

For an entity and prediction timestamp t, training should use only feature values whose event/availability timestamps are no later than t. A future event can leak target information into training and make offline metrics unrealistically high.

Distinguish:
- Event time: when the real-world event occurred.
- Ingestion/availability time: when the system could use it.
- Prediction time: when the model decision was made.

Late-arriving data makes availability time especially important.

## Sources of skew

- Different transformations in batch and online code.
- Different null, default, and categorical encoding rules.
- Time-zone or timestamp truncation differences.
- Stale online values or delayed materialization.
- Training on corrected historical data that was unavailable at prediction time.

## Design safeguards

1. Define each feature once or generate both implementations from a shared specification.
2. Store entity keys and event/availability timestamps.
3. Use point-in-time joins for training examples.
4. Monitor online freshness and materialization lag.
5. Compare online and offline values for sampled entities.
6. Version feature definitions and record the version used by each model.
7. Define fallback behavior when an online feature is missing.

## Useful tests

- Unit tests for transformations and null behavior.
- Point-in-time tests with late and out-of-order events.
- Golden-record parity tests across online/offline implementations.
- Freshness and completeness monitoring.
- Shadow comparisons before a feature migration.

## Practice

Create a purchase-count feature from an event table. Generate historical values as of prediction timestamps and compare them with simulated online values. Add a late-arriving event and verify it does not appear before its availability time.

## References

- [Feast documentation](https://docs.feast.dev/)
- [Google Cloud feature store concepts](https://cloud.google.com/vertex-ai/docs/featurestore/latest/overview)

**Key takeaway:** A feature is not correct merely because its formula matches. Its value, timestamp, and availability semantics must agree between training and serving.
