# Secure Aggregation in Federated Learning

Secure aggregation lets a coordinator obtain an aggregate of client updates without learning each client's individual update in plaintext. It addresses a different risk from keeping raw data on devices: gradients and model updates can themselves reveal information.

## Threat model

A protocol should state whether it protects against:

- An honest-but-curious coordinator
- A limited number of colluding clients
- Client dropouts during a round
- Malicious clients sending malformed or poisoned updates

A protocol that hides individual updates does not automatically defend against poisoning, inference from the final aggregate, or a malicious model sent to clients.

## High-level intuition

Clients encode their vectors with pairwise masks that cancel when the coordinator sums the participating updates. Secret-sharing and key-agreement protocols help clients remove masks when peers drop out. The coordinator receives an aggregate only after protocol checks succeed.

Real protocols require cryptographic details, authenticated communication, dropout handling, and careful parameter choices. A hand-written masking demo is not production secure aggregation.

## System workflow

1. Authenticate the round and participating clients.
2. Establish protocol keys and masks.
3. Collect masked updates.
4. Handle dropouts according to the protocol.
5. Verify the minimum cohort and consistency checks.
6. Reveal only the aggregate to the training coordinator.
7. Record protocol version, cohort size, and failures.

## Design trade-offs

- Larger cohorts can improve aggregation privacy but increase coordination complexity.
- Dropout resilience adds protocol rounds and communication.
- Secure aggregation can limit per-client anomaly inspection.
- Differential privacy may still be needed to bound information leakage from released aggregates.

## Practical checklist

Document the adversary model, minimum cohort, collusion threshold, dropout assumptions, cryptographic implementation, key lifecycle, and incident response plan. Use reviewed libraries and independent security review.

## References

- Bonawitz et al., *Practical Secure Aggregation for Privacy-Preserving Machine Learning*: https://arxiv.org/abs/1611.04482
- TensorFlow Federated: https://www.tensorflow.org/federated

**Takeaway:** Secure aggregation hides individual updates from the coordinator under a defined protocol and threat model; it is not a complete privacy or poisoning defense by itself.