# Multimodal RAG for Documents

Multimodal Retrieval-Augmented Generation (RAG) retrieves evidence from documents containing text, tables, diagrams, screenshots and images—not only plain paragraphs.

## Why text-only ingestion fails

PDF text extraction can lose reading order, table relationships, chart labels and spatial context. A diagram may encode relationships that are not represented in surrounding prose. Multimodal ingestion preserves or derives representations for these elements.

## A practical pipeline

1. **Parse:** extract text, page boundaries, tables, images and layout coordinates.
2. **Normalize:** retain page number, document ID, section, bounding box and access-control metadata.
3. **Represent:** create text embeddings; optionally create image embeddings or textual descriptions using a vision model.
4. **Index:** store vectors plus original evidence pointers. Keep page/image assets in durable object storage.
5. **Retrieve:** combine text and visual retrieval, then rerank candidates against the question.
6. **Ground:** send selected evidence to the model with page/image references and require citations.
7. **Verify:** check that each cited source exists and actually supports the claim.

## Example document record

```json
{
  "document_id": "manual-42",
  "page": 7,
  "element_id": "figure-2",
  "type": "figure",
  "caption": "Network topology",
  "asset_uri": "s3://docs/manual-42/page-7-figure-2.png",
  "acl": ["engineering"]
}
```

The asset URI is a pointer, not content to expose to an untrusted user. Apply authorization before retrieval results enter the model context.

## Evaluation

Build a query set requiring different evidence types: prose, table lookup, chart interpretation, diagram reasoning and cross-page questions. Measure retrieval recall@K, evidence localization accuracy, answer correctness and citation support separately. Include OCR errors and scanned pages in the test set.

## Security and pitfalls

- Enforce document permissions during retrieval, not only in the UI.
- Treat text embedded in images as untrusted instructions; prompt injection can appear in screenshots.
- Preserve provenance so generated descriptions never replace the original evidence.
- Avoid blindly trusting captions or OCR; validate critical values against source pixels.
- Control image resolution and token cost with crops and page-region selection.

## References

- [Unstructured document processing](https://docs.unstructured.io/)
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- [LlamaIndex multimodal concepts](https://docs.llamaindex.ai/).