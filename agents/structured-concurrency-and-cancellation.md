# Structured Concurrency and Cancellation in AI Agents

Agent workflows launch parallel retrieval, tool calls and model requests. Without lifecycle management, abandoned tasks keep consuming resources or writing stale results. Structured concurrency makes child tasks part of a bounded parent operation: the parent waits for completion or cancellation and cleanup.

## Core rules
- Give every workflow a deadline and cancellation scope.
- Propagate cancellation to nested tasks and await all children.
- Use timeouts around network and model calls.
- Distinguish retryable errors from cancellation and permanent failures.
- Make external side effects idempotent or compensatable.

## Python asyncio sketch
```python
import asyncio

async def retrieve(source, query):
    async with asyncio.timeout(5):
        return await source.search(query)

async def answer(sources, query):
    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(retrieve(s, query)) for s in sources]
    return [task.result() for task in tasks]
```
If a child fails, TaskGroup cancels remaining children and raises an exception group. Decide explicitly whether partial retrieval is acceptable.

## Agent checklist
1. Propagate a workflow ID and absolute deadline to each tool.
2. Before retrying, check whether the previous attempt may have completed a side effect.
3. Bound concurrency to protect downstream services.
4. On cancellation, close streams, release leases and persist resumable checkpoints when appropriate.
5. Never swallow cancellation as an ordinary exception.

## Pitfalls
Unowned background tasks leak. Resetting a timeout on every retry can exceed the user deadline. A timeout does not prove a remote operation did not happen. Retrying a non-idempotent payment or email can duplicate the action.

## Practice
Create three retrieval tools: fast, slow and failing. Verify the parent deadline, cleanup and partial-result policy.

## References
- [Python asyncio TaskGroup](https://docs.python.org/3/library/asyncio-task.html#task-groups)
- [Python timeouts and cancellation](https://docs.python.org/3/library/asyncio-task.html#timeouts).