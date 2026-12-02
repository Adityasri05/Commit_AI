# Feature Hashing for High-Cardinality Data

Feature hashing (the hashing trick) maps feature names or tokens into a fixed-size vector using a hash function. It is useful when a dataset contains many possible categories, text tokens, URLs, product IDs, or other sparse features and maintaining a growing vocabulary is expensive.

Unlike one-hot encoding with a learned vocabulary, hashing does not need to store a feature-to-column dictionary. The output dimension is fixed before training, so the same transformation can be applied to future records.

## How it works

For a feature name f, compute a hash and map it to an index:

    index(f) = hash(f) mod D

where D is the chosen number of output columns. The feature value is added to that column. Some implementations use a second hash to assign a positive or negative sign, reducing systematic bias from collisions.

Two distinct features can map to the same index. This is a **hash collision**: the model cannot distinguish their contributions in that vector.

## Scikit-learn example

~~~python
from sklearn.feature_extraction import FeatureHasher
from sklearn.linear_model import SGDClassifier

# Each record is a mapping from feature name to numeric value.
records = [
    {"country=IN": 1, "device=mobile": 1, "visits": 4},
    {"country=US": 1, "device=desktop": 1, "visits": 2},
    {"country=IN": 1, "device=desktop": 1, "visits": 7},
]

hasher = FeatureHasher(
    n_features=2**18,
    input_type="dict",
    alternate_sign=True,
)
X = hasher.transform(records)  # sparse matrix

y = [1, 0, 1]
model = SGDClassifier(random_state=7)
model.fit(X, y)

new_record = [{"country=IN": 1, "device=mobile": 1, "visits": 5}]
print(model.predict(hasher.transform(new_record)))
~~~

For text, scikit-learn also provides **HashingVectorizer**, which tokenizes text and maps tokens into a sparse fixed-width matrix.

## Choosing the number of features

A larger D generally lowers collision probability but increases model input width and can increase memory or compute cost. The right size depends on the number of active features, sparsity, data volume, and model.

Measure the effect empirically:

- Compare several powers of two for D.
- Track validation quality and training time.
- Inspect collision-sensitive features where interpretability matters.
- Keep preprocessing settings identical between training and inference.

## Advantages and limitations

**Advantages**
- Fixed memory footprint for the mapping.
- No vocabulary fitting step.
- Naturally supports streaming and unseen feature names.
- Efficient sparse representations.

**Limitations**
- Collisions lose information and can combine unrelated signals.
- Original feature names cannot generally be recovered from a hashed column.
- Feature-level explanations become harder.
- Reproducibility requires a stable hashing implementation and configuration.

## Common pitfalls

- Using too few hash buckets for a high-cardinality feature space.
- Forgetting that the same feature name must be normalized identically at training and inference.
- Mixing numeric values and categorical indicators without a clear feature convention.
- Assuming a hashed column has one human-readable meaning.
- Changing the hash dimension or sign behavior after a model is trained.

## Practice

Build a text classifier with HashingVectorizer and compare it with a vocabulary-based TF-IDF pipeline. Measure validation F1, memory usage, training time, and behavior on previously unseen tokens.

## References

- [scikit-learn FeatureHasher](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.FeatureHasher.html)
- [scikit-learn HashingVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.HashingVectorizer.html)

**Key takeaway:** Feature hashing trades some interpretability and collision risk for a fixed-size, vocabulary-free sparse representation. Choose its dimension using measured validation results.
