# Schema Registries and Compatible Data Evolution

A schema registry stores and versions data schemas used by producers and consumers. It helps teams evolve event or feature formats without silently breaking downstream pipelines.

## Why schemas matter
If a producer changes `customer_id` from an integer to an object, a consumer expecting an integer may fail or misinterpret data. A schema contract makes field names, types, optionality, and compatibility explicit. Common formats include Avro, Protocol Buffers, and JSON Schema.

## Compatibility modes
Terminology varies by registry:
- **Backward:** new consumers can read data written with the previous schema.
- **Forward:** old consumers can read data written with the new schema.
- **Full:** both directions are supported.
- **Transitive:** check compatibility against all earlier versions, not only the latest.

Adding an optional field with a safe default is often compatible; changing a field's type or meaning usually is not.

## Safe evolution workflow
1. Propose the schema change.
2. Run compatibility checks in CI.
3. Deploy consumers that tolerate the new representation.
4. Deploy producers that emit it.
5. Monitor parsing failures and unknown-field rates.
6. Remove deprecated fields only after consumers migrate.

For ML features, record units, null semantics, event time, entity key, and transformation version—not only primitive types.

## Example schema sketch
```json
{
  "type": "record",
  "name": "Purchase",
  "fields": [
    {"name": "purchase_id", "type": "string"},
    {"name": "amount_minor", "type": "long"},
    {"name": "currency", "type": ["null", "string"], "default": null}
  ]
}
```

Money in minor units avoids floating-point representation surprises; currency must still be explicit.

## Pitfalls
A syntactically compatible schema can change business meaning. Defaults can hide missing producer data. Compatibility is not data quality. Schema changes must be coordinated with backfills and historical data.

## References
- Confluent schema evolution: https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html
- Apache Avro specification: https://avro.apache.org/docs/

**Practice:** design version 2 of an event with one optional and one deprecated field; test it against old and new consumers.
