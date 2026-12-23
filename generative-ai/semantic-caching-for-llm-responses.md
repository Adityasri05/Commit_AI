# Semantic Caching for LLM Applications

A semantic cache attempts to reuse a previous answer for a new query that is sufficiently similar in meaning. Unlike an exact cache, which requires identical keys, semantic caching uses embeddings or another similarity measure to find candidate matches.

## Request flow

1. Normalize and classify the incoming request.
2. Search a cache namespace for semantically similar queries.
3. Apply a similarity threshold and policy checks.
4. Validate that the cached answer is still fresh and applicable.
5. Return the cached result or call the model.
6. Store the new result with metadata and expiry.

## When it helps

It can reduce latency and model cost for repeated, stable questions such as product documentation or common support queries. It is risky for personalized, time-sensitive, transactional, or permission-dependent requests.

## Cache-key and isolation design

Include tenant, user authorization scope, model/prompt version, locale, and relevant data version in the cache namespace or validation metadata. Never let semantic similarity bypass access control. Similar questions can have different answers for different users.

## Evaluation

Measure cache hit rate, avoided model cost, latency saved, stale-answer rate, false-hit rate, and answer quality on cache hits. Test near-neighbor questions that differ in negation, dates, quantities, product versions, and user-specific context.

## Invalidation

Invalidate on source-data updates, policy changes, model or prompt version changes, and permission changes. TTL is a fallback; it does not guarantee correctness.

## Pitfalls

A high embedding similarity threshold is not a correctness proof. Query similarity does not imply answer equivalence. Cached responses can preserve hallucinations. Personalized context can leak across users if namespaces are wrong.

## Further reading

- GPTCache: https://github.com/zilliztech/GPTCache
- Redis vector search: https://redis.io/docs/latest/develop/interact/search-and-query/

**Takeaway:** Treat semantic caching as an optimization behind authorization, freshness, and answer-equivalence checks—not as a shortcut around them.