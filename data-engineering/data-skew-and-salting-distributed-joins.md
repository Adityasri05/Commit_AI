# Data Skew and Salting in Distributed Joins

Distributed engines partition records by key. If a few keys are extremely common, their partitions become stragglers and delay feature-generation jobs.

## Diagnose first

- Inspect key-frequency histograms and top hot keys.
- Compare partition row counts and task durations.
- Check join cardinality and duplicate keys on the dimension side.
- Distinguish genuine hot keys from accidental many-to-many joins.

## Salting

Add a bucket identifier to hot-key records to distribute work. The other join side must be expanded or transformed consistently so matching records still meet. Apply this selectively; salting every key adds overhead.

~~~python
from pyspark.sql import functions as F

buckets = 8
events_salted = events.withColumn(
    "salt", (F.rand(seed=7) * buckets).cast("int")
)
# Replicate only matching hot-key dimension rows
# across compatible salt values before joining.
~~~

This is a pattern sketch, not a complete drop-in join. Construct dimension expansion based on identified hot keys and verify semantics.

Alternatives include broadcasting a small dimension, adaptive skew-join handling, safe pre-aggregation or repartitioning.

Incorrect salt matching drops or duplicates rows. Replication can multiply data volume. Compare output counts, uniqueness and aggregate totals against a trusted baseline.

Reference: [Apache Spark SQL performance tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
