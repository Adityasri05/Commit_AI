# LLM Fallback Routing and Cascades

## Why route requests?
Models differ in latency, cost, context limits and task strengths. A router selects a model for each request; a cascade tries a cheaper model first and escalates when validation fails.

## Patterns
- Rule-based routing by task, context length, data residency or output format.
- Classifier-based routing using predicted task difficulty or model suitability.
- Cascades with deterministic validation between model stages.
- Provider fallback for transient errors, bounded by an overall deadline.

## Minimal cascade
```python
def answer(request):
    fast = call_model("small", request, timeout=2.0)
    if fast.ok and validate_for_task(fast.output):
        return fast.output
    strong = call_model("large", request, timeout=8.0)
    if strong.ok and validate_for_task(strong.output):
        return strong.output
    raise RuntimeError("No model produced a validated response")
```

Validation must be task-specific: parse a schema, check required fields, verify citations, or run deterministic constraints. A non-empty response is not a quality check.

## Evaluation
Compare against always-small and always-large baselines. Measure task success, escalation rate, cost per successful request, p50/p95 latency, provider errors and quality by task category. Keep a randomized evaluation sample to detect routing drift.

## Reliability and safety
Apply the same authorization and data-handling policy to every route. Set an overall deadline; retries must fit inside it. Use bounded concurrency and circuit breakers. Log model version and routing reason without storing secrets or unnecessary personal data.

## Pitfalls
- A weak validator can accept low-quality cheap-model output.
- Retries can amplify load during an outage.
- Routing classifiers drift as the request mix changes.
- Provider-specific prompts can produce inconsistent formats.
- Frequent escalation may make a cascade slower than one strong model.

## Further reading
- FrugalGPT: https://arxiv.org/abs/2305.05176
- OpenAI model selection: https://platform.openai.com/docs/guides/model-selection

**Practice:** Build a two-model cascade for structured extraction and report cost per valid record, not just cost per call.