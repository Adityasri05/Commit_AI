# Robust Validation for LLM Structured Outputs

A model response can be malformed JSON, omit fields, invent enum values or contain impossible values. Treat generated output as untrusted input.

## Validation pipeline
1. Request a constrained format when supported.
2. Parse the response.
3. Validate schema and types.
4. Apply domain invariants.
5. Retry recoverable errors a bounded number of times.
6. Return a controlled failure if validation still fails.

## Pydantic example
```python
from pydantic import BaseModel, Field, ValidationError

class CandidateScore(BaseModel):
    candidate_id: str
    score: float = Field(ge=0, le=1)
    rationale: str

def validate_payload(payload: str) -> CandidateScore:
    return CandidateScore.model_validate_json(payload)

try:
    result = validate_payload(
        '{"candidate_id":"c-17","score":0.82,"rationale":"Skills match"}'
    )
except ValidationError as exc:
    print("Invalid model response:", exc)
```

Schema validation cannot establish truth. Check that IDs exist, totals reconcile, dates are allowed and the caller is authorized. Require human approval for consequential actions.

## Retry policy and pitfalls
Use a small attempt limit and include only necessary validation details in a repair prompt. Never use eval on generated text. A valid schema is not proof of factual correctness. Test empty, truncated, extra-field and adversarial responses.

## References
- Pydantic JSON validation: https://docs.pydantic.dev/latest/concepts/json/
- Structured outputs: https://platform.openai.com/docs/guides/structured-outputs
