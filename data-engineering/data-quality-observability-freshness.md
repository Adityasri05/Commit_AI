# Data Quality Observability and Freshness SLOs

## Beyond pipeline success
A pipeline can finish while producing stale, incomplete or implausible data. Data observability monitors dataset health over time, not just job exit codes.

## Core dimensions
- **Freshness:** how recently data was updated relative to schedule.
- **Volume:** row and partition counts against historical patterns.
- **Schema:** columns, types, nullability and compatibility.
- **Distribution:** ranges, quantiles and category frequencies.
- **Validity:** business constraints such as non-negative quantities.
- **Lineage:** upstream sources and downstream consumers affected.

## Define an SLO
For a daily dataset, an example freshness SLO is: 99% of scheduled partitions become queryable within 90 minutes of expected arrival over a rolling 30-day window. Define event time, timezone, allowed late arrivals and denominator precisely.

An alert should identify dataset, affected partition, expected and observed freshness, owner and downstream models at risk.

## Practical checks
```sql
-- Duplicate business keys
SELECT customer_id, COUNT(*)
FROM customer_features
GROUP BY customer_id
HAVING COUNT(*) > 1;

-- Unexpected nulls
SELECT COUNT(*) AS invalid_rows
FROM transactions
WHERE transaction_id IS NULL;
```

For distribution monitoring, compare robust summaries such as medians and quantiles. Use seasonality-aware baselines.

## Incident response
1. Detect and classify the failed quality dimension.
2. Identify impacted partitions and downstream consumers.
3. Stop or quarantine unsafe training/inference inputs.
4. Repair or backfill from a known source snapshot.
5. Re-run validation before unblocking consumers.
6. Record root cause and add a regression check.

## Pitfalls
- Alerts on every small fluctuation create fatigue.
- Ingestion time alone can miss stale source data.
- Schema compatibility does not guarantee semantic compatibility.
- Monitoring sensitive columns can create privacy risk; minimize retained samples.

## Further reading
- OpenLineage: https://openlineage.io/
- Great Expectations: https://docs.greatexpectations.io/
- Google SRE, Service Level Objectives: https://sre.google/sre-book/service-level-objectives/

**Practice:** Define freshness and volume SLOs for a daily feature table and simulate a missing partition.