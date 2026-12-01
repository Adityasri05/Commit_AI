# Near-Duplicate Detection for ML Datasets

Duplicate examples can distort evaluation, inflate benchmark scores, waste storage, and cause train-test leakage. Exact duplicates are easy to identify, but near-duplicates require similarity methods that tolerate small changes.

Examples include copied paragraphs with minor edits, resized images, alternate image encodings, and repeated records with slightly different metadata.

## Why it matters

- **Evaluation leakage:** nearly identical examples appear in both training and test sets.
- **Benchmark contamination:** evaluation questions or answers overlap with training corpora.
- **Biased sampling:** repeated examples receive disproportionate influence.
- **Wasted compute:** training repeatedly processes essentially identical content.
- **Conflicting labels:** copies of the same underlying example may carry different annotations.

Deduplication is a data-quality decision, not simply a file-removal operation. Preserve provenance and review ambiguous matches.

## Three levels of matching

### 1. Exact fingerprints

A cryptographic hash such as SHA-256 detects byte-identical files or records. It is fast and reliable for exact equality, but it does not detect different encodings or small edits.

~~~python
import hashlib

def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()

fingerprint = sha256_bytes(open("sample.txt", "rb").read())
~~~

For structured records, define a canonical serialization before hashing. Decide which fields are meaningful and keep the original record for auditing.

### 2. Text near-duplicates

A common approach is to split normalized text into word or character shingles and compare their overlap.

Jaccard similarity is:

\[
J(A,B)=\frac{|A\cap B|}{|A\cup B|}
\]

MinHash creates compact signatures that approximate Jaccard similarity. Locality-sensitive hashing (LSH) can use those signatures to retrieve candidate pairs without comparing every document with every other document.

~~~python
from datasketch import MinHash, MinHashLSH
import re

def shingles(text, width=5):
    tokens = re.findall(r"\\w+", text.casefold())
    return {
        " ".join(tokens[i:i + width])
        for i in range(max(0, len(tokens) - width + 1))
    }

def make_minhash(text, num_perm=128):
    signature = MinHash(num_perm=num_perm)
    for item in shingles(text):
        signature.update(item.encode("utf-8"))
    return signature

lsh = MinHashLSH(threshold=0.85, num_perm=128)
signatures = {}

documents = {
    "doc-1": "Machine learning helps systems learn patterns from examples.",
    "doc-2": "Machine learning helps a system learn patterns from examples.",
}

for doc_id, text in documents.items():
    signature = make_minhash(text)
    candidates = lsh.query(signature)
    print(doc_id, "possible matches:", candidates)
    lsh.insert(doc_id, signature)
    signatures[doc_id] = signature
~~~

The threshold and shingle width are illustrative. Very short documents may produce no shingles; production code should handle them explicitly. LSH returns candidates, not proof of duplication. Re-check candidates with exact Jaccard or another chosen similarity measure.

### 3. Image near-duplicates

Perceptual hashes map visually similar images to compact fingerprints. Compare hashes with Hamming distance: the number of bit positions that differ.

Perceptual hashing can find resized or mildly altered copies, but it may confuse distinct images with similar composition. For semantic similarity, image embeddings can retrieve candidates, but embedding similarity is not the same as duplication.

## A scalable workflow

1. Preserve source IDs, file hashes, timestamps, and dataset versions.
2. Normalize only fields where normalization is semantics-preserving.
3. Remove exact duplicates with stable hashes.
4. Generate near-duplicate candidates with MinHash/LSH, perceptual hashes, or approximate vector search.
5. Re-score candidates with a more accurate similarity measure.
6. Cluster likely duplicates and review ambiguous or conflicting-label groups.
7. Assign duplicate groups to one data split before training and evaluation.
8. Store a report of removed, retained, merged, and reviewed examples.

For video or time-series data, consider temporal windows, capture sessions, and source entities. Randomly splitting adjacent frames can create leakage even when file hashes differ.

## Choosing thresholds

There is no universal near-duplicate threshold. A strict threshold can miss paraphrases or transformed images; a loose threshold can merge distinct but related examples.

Create a labeled sample of candidate pairs, including difficult non-duplicates. Measure precision and recall at several thresholds and choose an operating point based on the cost of false merges versus missed duplicates.

## Common pitfalls

- Assuming equal hashes are the only duplicates worth finding.
- Removing semantically similar but legitimately distinct examples.
- Ignoring label conflicts within duplicate groups.
- Comparing all pairs with an O(N²) loop on a large corpus.
- Normalizing away meaningful numbers, negations, identifiers, or units.
- Splitting data before grouping related examples.
- Failing to retain provenance and an audit trail.

## Practice

Create a small text corpus containing exact copies, lightly edited copies, paraphrases, and genuinely distinct documents. Compare SHA-256 with MinHash candidate retrieval. Label candidate pairs manually, plot precision and recall by threshold, and split by duplicate group rather than by individual file.

## References

- [datasketch: MinHash and LSH documentation](https://ekzhu.com/datasketch/)
- [Hugging Face Datasets: Dataset deduplication](https://huggingface.co/docs/datasets/)
- [Scikit-learn: Pairwise distances](https://scikit-learn.org/stable/modules/metrics.html)

**Key takeaway:** Exact hashes find identical bytes; near-duplicate methods find likely related content. Generate candidates efficiently, verify them carefully, preserve provenance, and split by duplicate group to reduce evaluation leakage.
