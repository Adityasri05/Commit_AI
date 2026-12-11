# Detecting Online–Offline Feature Skew

Training-serving skew occurs when a feature is computed differently in batch training and production inference. Causes include timestamp boundaries, defaults, joins, encodings, stale values and divergent code paths.

## Parity test

1. Select entity IDs and event timestamps from a fixed fixture.
2. Compute offline features as of each timestamp.
3. Fetch corresponding online feature values.
4. Align names, types, units and null semantics.
5. Compare exact deterministic values or documented numeric tolerances.
6. Block releases when differences exceed impact-based limits.

## Monitor separately

- Value parity: are online and offline values equivalent?
- Freshness: is the online value recent enough?
- Missingness and category frequencies
- Feature schema and transformation version

Population distributions can match while entity-level values are wrong. A stale value may be plausible but temporally incorrect.

Version feature definitions, log schema with predictions, preserve point-in-time correctness, alert on null rate/freshness/parity and protect diagnostics from exposing personal data.

References: [Feast concepts](https://docs.feast.dev/), [Google Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml)
