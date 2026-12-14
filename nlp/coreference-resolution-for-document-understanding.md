# Coreference Resolution for Document Understanding

## The task

Coreference resolution identifies expressions that refer to the same real-world entity. In “Mira joined the lab. She leads its robotics group,” a system should link “She” to Mira and “its” to the lab.

This matters in document search, summarization, question answering, and information extraction because isolated sentences may omit the entity needed to interpret a statement.

## Mention detection and clustering

A typical pipeline has two related tasks:

1. **Mention detection:** find candidate spans such as names, noun phrases, and pronouns.
2. **Coreference linking:** determine which mentions refer to the same entity.

A clustering view groups mentions into entity chains. Some systems instead score antecedent candidates for each mention, including a “no antecedent” option. Modern neural systems often use contextual span representations and pairwise or higher-order scoring.

## Example

Text: “The server rejected the request because it lacked a valid token.”

A resolver must determine whether “it” refers to the server or the request. Grammar alone may not be sufficient; domain context and discourse structure matter.

A downstream system should preserve uncertainty rather than silently forcing every pronoun into a cluster.

## Evaluation

The task is commonly evaluated with several complementary metrics:

- **MUC:** evaluates links needed to connect reference clusters.
- **B³:** computes precision and recall over mention-level cluster overlap.
- **CEAF:** aligns predicted and gold clusters before measuring similarity.
- **LEA:** weights links by entity importance.

Report the metric convention and averaging method. Scores can differ substantially depending on mention detection assumptions and benchmark preprocessing.

## Engineering considerations

- Preserve character offsets and original text when storing resolved mentions.
- Avoid merging entities solely because they share a name.
- Handle nested mentions, quotations, plural references, and cross-sentence context.
- Evaluate on the target domain; newswire performance may not transfer to legal or technical documents.
- Treat resolution as a hypothesis, especially when it feeds consequential decisions.

## Practice

Create a small annotated paragraph set with person, organization, and pronoun references. Compare a rule-based baseline with a pretrained resolver. Inspect errors involving ambiguous pronouns and report MUC, B³, and CEAF rather than one metric alone.

## References

- [Lee et al. (2017), End-to-end Neural Coreference Resolution](https://arxiv.org/abs/1707.07045)
- [CorefUD shared task resources](https://ufal.mff.cuni.cz/corefud)
