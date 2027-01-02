# Local Agreement Does Not Guarantee Global Consensus in LLM Panels

A panel of language-model agents may appear to agree even when the group has not reached a reliable global decision. This can happen when agents only see selected peers, exchange partial summaries, or repeatedly revise answers after observing nearby opinions.

The key distinction is between **local agreement** (connected agents currently express compatible answers) and **global consensus** (the entire panel satisfies a clearly defined agreement condition). Local agreement is not enough when the communication graph is disconnected, sparsely connected, or biased by who gets to speak first.

## 1. Model the panel as a graph

Represent a panel as a directed graph:

- Each vertex is an agent.
- An edge (i \rightarrow j) means agent (j) receives information from agent (i).
- An agent's state may include its current answer, confidence, evidence, and revision history.

For example, consider six agents split into two tightly connected groups. Every agent may agree with its own group while the groups support opposite answers. Each group has local agreement, but the panel has no global consensus.

Do not confuse graph connectivity with correctness. Even a fully connected panel can converge on a shared error if agents copy the same unsupported claim.

## 2. Define agreement before measuring it

For classification-style answers, map each response to a normalized label and compute the fraction matching the modal label:

[
A = \frac{\max_k \sum_{i=1}^{n}\mathbf{1}[y_i=k]}{n}
]

This is a simple agreement score, not proof that the modal answer is true. For free-form answers, first define a task-appropriate equivalence rule. Semantic similarity alone can incorrectly treat contradictory statements as equivalent.

Useful panel-level measurements include:

- **Global agreement:** fraction of agents supporting the modal normalized answer.
- **Component agreement:** agreement calculated separately inside each connected component.
- **Evidence agreement:** whether agents cite compatible, independently checked evidence.
- **Revision rate:** fraction of agents that change their answer after communication.
- **Consensus stability:** whether agreement persists after a new evidence round or a changed communication order.

Always report the normalization and equivalence rules. A metric that silently merges distinct answers can manufacture consensus.

## 3. A small Python diagnostic

This example detects disagreement between connected groups in an undirected communication graph. It assumes each agent has one normalized categorical answer.

~~~python
from collections import Counter, deque


def connected_components(adjacency):
    unseen = set(adjacency)
    components = []

    while unseen:
        start = unseen.pop()
        queue = deque([start])
        component = {start}

        while queue:
            node = queue.popleft()
            for neighbor in adjacency[node]:
                if neighbor in unseen:
                    unseen.remove(neighbor)
                    component.add(neighbor)
                    queue.append(neighbor)

        components.append(component)

    return components


def agreement(labels):
    counts = Counter(labels)
    return max(counts.values()) / len(labels) if labels else 0.0


answers = {
    "A": "approve", "B": "approve", "C": "approve",
    "D": "reject", "E": "reject", "F": "reject",
}

graph = {
    "A": {"B", "C"}, "B": {"A", "C"}, "C": {"A", "B"},
    "D": {"E", "F"}, "E": {"D", "F"}, "F": {"D", "E"},
}

global_score = agreement(list(answers.values()))
component_scores = [
    agreement([answers[node] for node in component])
    for component in connected_components(graph)
]

print("Global agreement:", global_score)
print("Component agreement:", component_scores)
~~~

Expected output:

~~~text
Global agreement: 0.5
Component agreement: [1.0, 1.0]
~~~

Both groups have perfect internal agreement, while the global panel is split. This diagnostic uses undirected connected components for simplicity. Real communication may be directed and time-varying; in that case, inspect strongly connected components, reachability, and the actual message history rather than assuming mutual visibility.

## 4. How consensus can become misleading

### Echo chambers

If agents repeatedly communicate within the same subgroup, they may reinforce one another without seeing contrary evidence. Randomize or deliberately vary communication neighborhoods during evaluation.

### Correlated model errors

Ten agents using the same model, prompt, retrieval corpus, and tools are not ten independent opinions. Shared failure modes can produce confident unanimous mistakes. Track model families, evidence sources, and prompt lineage.

### Order effects

An early confident answer can anchor later agents. Run order permutations and compare outcomes. Consider collecting independent first-round answers before exposing agents to peer responses.

### Premature stopping

A system may stop as soon as a local threshold is met. Require a global check over all active agents and define what happens when some agents are unreachable or have not responded.

### Consensus without evidence

Agreement measures answer similarity, not factual support. Verify claims against primary evidence or task-specific deterministic checks.

## 5. A stronger panel evaluation protocol

1. Collect independent answers before agents see peer responses.
2. Record the communication graph and every message with its sender and recipient.
3. Measure global and component-level agreement after each round.
4. Repeat with different graph structures, speaking orders, and agent subsets.
5. Introduce controlled contradictory evidence to test whether the panel can correct itself.
6. Compare consensus with ground truth or an independent verifier.
7. Report accuracy, calibration, disagreement, communication cost, and time to decision together.

Useful baselines include independent voting, a fully connected discussion, a fixed sparse graph, and a graph that changes between rounds. Keep model versions and prompts fixed when isolating the effect of topology.

## 6. Practical design safeguards

- Preserve each agent's original answer and evidence before discussion.
- Require agents to state what new evidence caused a revision.
- Avoid counting copied claims as independent corroboration.
- Add a designated dissenting review or independent verifier for high-impact decisions.
- Make unresolved disagreement an explicit outcome rather than forcing a majority answer.
- Set a communication budget and stop when additional rounds no longer add evidence.

## 7. Practice exercise

Create six agents that answer a small set of factual questions. Start with two disconnected groups and give each group a different subset of retrieved evidence. Then connect the groups and allow one revision round.

Measure global agreement, component agreement, accuracy, and revision rate. Repeat after changing the speaking order and replacing one agent with a different model. Check whether higher agreement actually improves accuracy, or merely makes shared mistakes more common.

## References

- [Local Agreement Does Not Imply Global Consensus in LLM Panels](https://arxiv.org/abs/2609.35885)
- [Multi-Agent Coordination Patterns](../agents/multi-agent-coordination-patterns.md)
- [Formal Interaction Protocols for Multi-Agent Systems](../agents/formal_protocols_for_multi_agent_systems.md)
- [LLM Judge Reliability and Calibration](../llms/llm-as-a-judge-reliability-and-calibration.md)

**Key takeaway:** A panel is not globally reliable just because nearby agents agree. Measure the communication structure, preserve independent evidence, and validate consensus against the task outcome.
