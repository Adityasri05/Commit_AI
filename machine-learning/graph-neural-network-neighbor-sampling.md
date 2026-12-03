# Neighbor Sampling for Graph Neural Networks

## Why sample neighborhoods?
A message-passing GNN updates a node representation using its neighbors. On a large graph, recursively expanding every neighbor can grow exponentially with depth. Neighbor sampling bounds the computation.

For a node \(v\), a layer may aggregate sampled neighbors:
\[
h_v^{(k)}=\sigma\left(W_k\,[h_v^{(k-1)}\Vert\operatorname{AGG}\{h_u^{(k-1)}:u\in N_s(v)\}]\right).
\]
Here \(N_s(v)\) is a sampled neighborhood, not necessarily the full neighborhood.

## Common strategies
- **Fixed fanout:** sample at most 10 neighbors at layer 1, 5 at layer 2, etc.
- **Layer-wise sampling:** sample nodes per layer to share computation.
- **Random walks:** sample neighborhoods through short graph walks.
- **Cluster/partition training:** train on graph partitions with boundary handling.

## PyTorch Geometric sketch
```python
from torch_geometric.loader import NeighborLoader

loader = NeighborLoader(
    data,
    input_nodes=data.train_mask,
    num_neighbors=[10, 5],  # fanout for each GNN layer
    batch_size=1024,
    shuffle=True,
)
for batch in loader:
    batch = batch.to(device)
    optimizer.zero_grad()
    logits = model(batch.x, batch.edge_index)
    loss = criterion(logits[:batch.batch_size],
                     batch.y[:batch.batch_size])
    loss.backward()
    optimizer.step()
```
The first `batch_size` nodes are the seed nodes whose loss is computed. Verify the exact loader behavior for the installed library version.

## Evaluation and pitfalls
Use a split that matches the task: temporal edges for evolving graphs, node splits for transductive classification, or separate graphs for inductive generalization. Avoid allowing validation/test edges into training message passing when the benchmark forbids it. Sampling changes the estimator and can bias high-degree nodes; tune fanouts and compare against full-neighborhood training on a small graph.

## References
- PyTorch Geometric NeighborLoader: https://pytorch-geometric.readthedocs.io/
- GraphSAGE paper: https://arxiv.org/abs/1706.02216
