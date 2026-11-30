# Grammar-Constrained Generation

Grammar-constrained decoding restricts an LLM's next-token choices so output follows a formal structure such as JSON Schema or a context-free grammar. It is useful when software must parse model output reliably.

## Why prompting is not a guarantee

“Return valid JSON” is an instruction, not a constraint. The model may add prose, omit fields, emit invalid escapes, or choose an unsupported enum. Constrained decoding tracks parser state and masks tokens that would make the generated prefix invalid.

## Constraint types

- JSON Schema: object keys, types, required fields, enums, and nested structures.
- Regular expressions: simple string formats and identifiers.
- Context-free grammars: nested syntax and domain-specific languages.
- Tool schemas: typed arguments for declared actions.

Runtime support varies. Check references, recursion, numeric constraints, optional fields, and streaming behavior.

## Example schema

~~~json
{
  "type": "object",
  "properties": {
    "priority": {"type": "string", "enum": ["low", "medium", "high"]},
    "summary": {"type": "string"},
    "needs_human_review": {"type": "boolean"}
  },
  "required": ["priority", "summary", "needs_human_review"],
  "additionalProperties": false
}
~~~

## Robust application pattern

Define a small schema, use a structured-output feature, parse independently, apply semantic checks, and handle refusal, truncation, timeout, and provider errors separately. Never execute generated code or SQL just because it passed a grammar.

Syntax is not truth: valid JSON can still contain fabricated facts, unsafe recommendations, or inconsistent values. Structural validity, semantic validity, factual grounding, and policy compliance are separate checks.

Pitfalls include overly restrictive grammars, tokenizer-specific constraints, incomplete streaming prefixes, schema compatibility changes, and unbounded retries.

References: https://json-schema.org/ and the structured-output documentation of your model provider.
