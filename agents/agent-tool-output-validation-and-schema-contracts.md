# Schema Contracts for Agent Tool Outputs

A successful tool call does not guarantee a trustworthy result. Services can return malformed, partial, stale or unexpected data. Validate tool responses before passing them to an agent or triggering another action.

## Define a contract

Specify required fields and types, optional values, numeric bounds, allowed status values, error representation, schema version and whether free-text fields are untrusted.

## Pydantic example

~~~python
from pydantic import BaseModel, Field, ConfigDict

class SearchHit(BaseModel):
    model_config = ConfigDict(extra="forbid")
    title: str = Field(min_length=1, max_length=300)
    url: str
    score: float = Field(ge=0.0, le=1.0)

class SearchResult(BaseModel):
    hits: list[SearchHit] = Field(max_length=20)
~~~

Validate at the tool boundary. Treat validation failure as a typed tool error; do not silently coerce ambiguous values into an action.

## Safe orchestration

1. Validate arguments before invocation.
2. Apply timeouts and output-size limits.
3. Validate response against a versioned schema.
4. Treat free text as untrusted data, not instructions.
5. Require separate authorization for side effects.
6. Log failures without exposing secrets.

Schema validation does not prove factual correctness. A valid URL may still be unsafe. Never let model-generated values bypass authorization.

References: [Pydantic models](https://docs.pydantic.dev/latest/concepts/models/), [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
