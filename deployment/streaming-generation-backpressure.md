# Streaming LLM Generation: Backpressure and Cancellation

Streaming sends generated tokens to a client as they become available instead of waiting for the complete response. It can improve perceived latency, but creates a long-lived data flow that must handle slow clients, disconnects, and resource limits.

## The flow

A typical service has an HTTP client, an API handler, a model runtime producing token chunks, a bounded queue or async iterator, and a network writer. The client consumes chunks until completion, error, or cancellation.

## Backpressure

If tokens are produced faster than the client can receive them, an unbounded queue can grow until memory is exhausted. Backpressure limits buffered work: when the queue is full, the producer waits or applies an explicit overflow policy.

In Python, `asyncio.Queue(maxsize=N)` is a useful teaching pattern. A producer awaiting `queue.put(chunk)` waits when the queue is full. Production systems must also propagate cancellation and exceptions.

## Cancellation and cleanup

When a client disconnects:
- Stop generation if the model runtime supports cancellation.
- Cancel producer tasks and await termination.
- Release concurrency permits and GPU request slots.
- Close upstream streams and free temporary buffers.
- Record whether the request ended normally, by client cancellation, or by server error.

A disconnect should not leave expensive generation running silently.

## Operational metrics

Track time to first token, inter-token latency, output tokens per second, active streams, queue wait time, cancellation rate, and GPU utilization. Measure p50, p95, and p99.

## Pitfalls

- Buffering the entire response defeats streaming.
- Unbounded queues hide slow-consumer problems until memory spikes.
- Cancellation may not stop a remote inference request automatically.
- Retrying after partial output can duplicate text or cost.
- Proxies may buffer streams or time out idle connections.

## Exercise

Build an async producer-consumer demo with a bounded queue. Simulate a slow client and a disconnect; verify the queue stays bounded and producer tasks terminate.

## Further reading

- Python asyncio queues and task cancellation documentation.
- Server-Sent Events and HTTP streaming semantics.
- Model-serving documentation for cancellation support.