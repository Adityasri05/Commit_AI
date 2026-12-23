# Federated Optimization Under Client Drift

Federated learning keeps raw training examples on client devices or organizations. Each client performs local optimization and sends model updates to a coordinator. When client data is non-IID, local training can move clients in conflicting directions; this is often called client drift.

## FedAvg baseline

For each communication round:

1. The server selects a subset of clients.
2. Each client downloads the current global parameters.
3. Clients run several local SGD steps.
4. The server aggregates updates, commonly weighted by local sample count.

More local steps reduce communication but can increase divergence when client distributions differ.

## Approaches to reduce drift

- **FedProx:** adds a proximal penalty that discourages a local model from moving too far from the global model.
- **SCAFFOLD:** uses control variates to correct client and server update directions.
- **FedNova:** normalizes local updates to account for differing amounts of local work.

These methods make different assumptions and add different communication or state costs. They are not universally interchangeable.

## Practical comparison

Create clients with intentionally different label proportions. Compare FedAvg, FedProx, and SCAFFOLD while varying:

- Number of local epochs
- Fraction of participating clients
- Client sample-count imbalance
- Learning rate and heterogeneity severity

Track global test performance, worst-client performance, rounds to target quality, bytes transferred, and client computation.

## Pitfalls

- Randomly splitting IID data does not test client drift.
- Reporting only the global average can hide clients that perform very poorly.
- Client availability and partial participation affect reproducibility.
- A method that improves convergence may require more server state or communication.

## References

- McMahan et al., *Communication-Efficient Learning of Deep Networks from Decentralized Data*: https://arxiv.org/abs/1602.05629
- Li et al., *Federated Optimization in Heterogeneous Networks (FedProx)*: https://arxiv.org/abs/1812.06127
- Karimireddy et al., *SCAFFOLD*: https://arxiv.org/abs/1910.06378

**Takeaway:** Non-IID client data changes the optimization problem. Evaluate convergence, fairness across clients, and communication—not accuracy alone.