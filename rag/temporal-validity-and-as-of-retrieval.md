# Temporal Validity and As-Of Retrieval in RAG

A retrieval system can return a semantically relevant passage that is no longer true. Policies change, prices expire, and product versions evolve. For time-sensitive questions, evidence must also be valid for the requested time.

## Model time explicitly

Preserve metadata such as:
- `valid_from`: when a statement becomes true.
- `valid_to`: when it stops being true, if known.
- `recorded_at`: when the system ingested the statement.
- `source_version`: an immutable revision identifier.

Valid time and record time differ. A correction ingested today may describe a fact that was true last month.

## Retrieval procedure

1. Identify whether the question asks for current, historical, or “as of” information.
2. Filter candidates by the requested valid-time interval.
3. Retrieve semantically relevant passages from the eligible set.
4. Prefer authoritative, versioned sources.
5. Pass effective dates and source versions to the generator.
6. Distinguish unknown validity from confirmed validity.

For a fact requested at time t, a common interval predicate is:

`valid_from <= t AND (valid_to IS NULL OR t < valid_to)`

Define interval boundary conventions consistently across ingestion and query code.

## Example

Question: “What was the refund window on 1 March?” The current policy says 30 days, but an archived policy valid on 1 March says 14 days. The system should retrieve and cite the archived version, not silently substitute the newest page.

## Pitfalls

- Treating ingestion time as effective time.
- Overwriting old documents instead of retaining versions.
- Assuming a missing end date proves a fact is still true.
- Mixing current and historical evidence without labeling dates.
- Ignoring timezone and date-boundary rules.

## Evaluation and exercise

Create test questions with explicit dates and gold evidence versions. Measure temporal retrieval accuracy and citation-version correctness. Index three versions of a fictional university attendance policy and test current, past-date, and ambiguous-date questions.

## Further reading

- Bitemporal database concepts and temporal interval queries.
- RAG evaluation: retrieval correctness includes metadata and version correctness.