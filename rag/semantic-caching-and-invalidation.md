# Semantic Caching and Safe Invalidation for LLM Applications

Caching avoids repeating expensive retrieval or model work. A semantic cache reuses a previous result when a new query is sufficiently similar—not merely byte-for-byte identical.

## Exact vs semantic cache
- **Exact cache:** key on normalized request, model, prompt version, tenant, and relevant parameters.
- **Semantic cache:** embed the query, find nearby cached queries, and reuse only when similarity and policy checks pass.

High embedding similarity does not prove equal intent. Similar-sounding questions can require different permissions or answers.

## Safe scope
Include or isolate by tenant/user authorization, model and prompt version, retrieval corpus/index version, locale, response format, safety policy version, and relevant tool permissions. Never serve one tenant's cached answer to another simply because queries are similar.

## Validation before reuse
1. Authenticate and authorize before lookup.
2. Check similarity against a threshold tuned on labeled pairs.
3. Verify freshness and corpus version.
4. Check whether the answer is safe for the current scope.
5. Record hit/miss and quality outcomes.

## Invalidation
- **TTL:** bounded expiry.
- **Versioned keys:** change keys when model, prompt, policy, or index changes.
- **Event-driven invalidation:** invalidate affected entries when source documents change or are deleted.
- **Namespace purge:** clear a tenant or collection after access-policy changes.

TTL alone is insufficient for urgent revocation or deletion of sensitive content.

## Evaluation and pitfalls
Track hit rate, latency/cost saved, stale-answer rate, false-hit rate, and permission incidents. Test paraphrases and hard-negative near-neighbors. Do not cache personalized or time-sensitive answers globally, and do not treat cache hits as proof of correctness.

## References
- Redis vector search: https://redis.io/docs/latest/develop/interact/search-and-query/
- OWASP Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/

**Practice:** test a semantic cache with paraphrases, ambiguous near-neighbors, cross-tenant requests, and changed source versions.
