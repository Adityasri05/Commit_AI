# Asyncio Concurrency for Model API Clients

Embedding, reranking and LLM API calls often wait on network I/O. Asyncio lets one event loop make progress on other tasks during those waits.

## Bounded concurrency

~~~python
import asyncio

async def fetch_one(client, item, semaphore):
    async with semaphore:
        return await client.embed(item, timeout=15)

async def embed_many(client, items):
    semaphore = asyncio.Semaphore(8)
    tasks = [fetch_one(client, item, semaphore) for item in items]
    return await asyncio.gather(*tasks, return_exceptions=True)
~~~

The client is illustrative; use a native async HTTP client and configure connection-pool limits.

## Production checklist

- Set per-call timeouts and an overall deadline.
- Bound concurrency and queue length.
- Retry only transient failures with backoff and jitter.
- Respect provider rate limits and Retry-After.
- Propagate cancellation and avoid orphan tasks.
- Record latency, errors, retries and in-flight requests.
- Never log credentials or sensitive prompts.

A blocking SDK inside an async endpoint blocks the event loop. Use a native async SDK or bounded executor. Async does not accelerate CPU-bound inference.

References: [Python asyncio](https://docs.python.org/3/library/asyncio.html), [HTTPX async](https://www.python-httpx.org/async/)
