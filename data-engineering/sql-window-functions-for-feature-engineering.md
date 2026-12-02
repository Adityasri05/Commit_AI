# SQL Window Functions for ML Feature Engineering

Window functions calculate values across related rows without collapsing them into one row per group. They are useful for building user histories, rolling aggregates, ranks, lags, and event-level features before training a machine-learning model.

Unlike a GROUP BY aggregation, a window function can preserve one output row for every input event.

## Core syntax

~~~sql
function_name(...) OVER (
    PARTITION BY entity_id
    ORDER BY event_time, event_id
    ROWS BETWEEN ...
)
~~~

- **PARTITION BY** defines which rows belong to the same entity or group.
- **ORDER BY** defines their sequence.
- **Frame** defines which rows contribute to a rolling calculation.

Always use a deterministic tie-breaker such as event_id when timestamps can be equal.

## Example: user event history

Suppose an events table contains user_id, event_time, event_id, and amount. For a prediction made at each event, features should use only information available before that event.

~~~sql
WITH ordered_events AS (
    SELECT
        user_id,
        event_time,
        event_id,
        amount,
        LAG(amount) OVER (
            PARTITION BY user_id
            ORDER BY event_time, event_id
        ) AS previous_amount,
        COUNT(*) OVER (
            PARTITION BY user_id
            ORDER BY event_time, event_id
            ROWS BETWEEN 7 PRECEDING AND 1 PRECEDING
        ) AS prior_event_count,
        AVG(amount) OVER (
            PARTITION BY user_id
            ORDER BY event_time, event_id
            ROWS BETWEEN 7 PRECEDING AND 1 PRECEDING
        ) AS mean_previous_7_amounts
    FROM events
)
SELECT *
FROM ordered_events;
~~~

The frame ends at 1 PRECEDING, so the current event's amount is not included. This matters when the prediction must be made before the current event is observed. SQL dialects differ in frame and NULL behavior, so verify the semantics in your database.

## Useful window functions

- **LAG / LEAD:** retrieve a previous or next row's value.
- **ROW_NUMBER:** assign a sequence number within a partition.
- **RANK / DENSE_RANK:** rank rows while handling ties differently.
- **SUM / AVG / COUNT OVER:** compute running or rolling aggregates.
- **FIRST_VALUE / LAST_VALUE:** retrieve values from a frame; frame boundaries matter.

## Event-time correctness

A query can be syntactically valid and still leak future information. For each training row, ask:

1. What was the prediction timestamp?
2. Which source records had arrived and become available by then?
3. Does the frame include the current target or any future event?
4. Are late-arriving events handled consistently with production?
5. Does the training query match the feature logic used at inference?

A timestamp alone may not capture availability. In systems with delayed ingestion, distinguish event time from ingestion or availability time.

## Performance tips

- Partition by the actual entity key used by the feature.
- Index or cluster data around common partition and ordering columns when supported.
- Filter the source range carefully, but retain enough history to calculate the first requested window.
- Inspect query plans and avoid repeatedly scanning the full event table for each feature.
- Materialize reusable features only with a clear freshness and lineage policy.

## Common pitfalls

- Including the current row when the prediction occurs before that value is known.
- Using an unstable ordering when timestamps tie.
- Confusing ROWS frames with time-based RANGE frames.
- Ignoring NULL handling in LAG and AVG.
- Computing rolling features on a truncated date range without loading the required lookback history.
- Using different SQL logic in training and online inference.

## Practice

Create a small event table with two users and tied timestamps. Calculate previous-event amount, prior-seven-event count, and a 30-day rolling sum. Manually verify the first few rows and prove that no feature uses a future event.

## References

- [PostgreSQL: Window Functions](https://www.postgresql.org/docs/current/tutorial-window.html)
- [DuckDB: Window Functions](https://duckdb.org/docs/stable/sql/functions/window_functions)

**Key takeaway:** Window functions are powerful for event-level features, but the frame, ordering, and prediction-time availability rules determine whether those features are leakage-safe.
