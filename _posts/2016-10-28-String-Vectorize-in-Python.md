---
layout: post
title: "Text Similarity with TF-IDF in scikit-learn"
date: 2016-10-28
comments: true
tags: [Python, Data Science, Machine Learning]
---

Text vectorization turns documents into numeric features that machine-learning algorithms can process. Two common approaches are raw term counts and term frequency–inverse document frequency (TF-IDF). This note focuses on TF-IDF and a small document-similarity example.

## What TF-IDF represents

Term frequency reflects how often a term appears in a document. Inverse document frequency reduces the weight of terms that appear in many documents. Together, they give more weight to terms that help distinguish one document from the rest of the collection.

The illustrations below show the formula used in the original note.

![Term frequency formula][6]

![Inverse document frequency formula][7]

![TF-IDF formula][8]

## Build a TF-IDF matrix

`TfidfVectorizer` learns a vocabulary from a collection of documents and returns a sparse document-term matrix. Each row is a document; each column is a term in the learned vocabulary.

```python
from sklearn.feature_extraction.text import TfidfVectorizer

documents = [
    "I am studying data science",
    "I am studying machine learning",
]

vectorizer = TfidfVectorizer(min_df=1)
X = vectorizer.fit_transform(documents)
```

`min_df` sets the minimum document frequency for a term to be included. Use `X.toarray()` to inspect a dense version of the matrix for a small example; for larger collections, keeping the sparse representation is usually more memory-efficient.

## Compare documents

With the default L2 normalization, the dot product between two TF-IDF rows is their cosine similarity. The resulting matrix compares each document with every other document:

```python
similarities = X @ X.T
```

The matrix is square because it compares the collection with itself. Its diagonal contains each document's similarity to itself. For a separate query or collection, use scikit-learn's [`cosine_similarity`][4].

To inspect the vocabulary and learned inverse-document-frequency values:

```python
terms = vectorizer.get_feature_names_out()
idf_values = vectorizer.idf_
```

These APIs and the implementation details can vary by scikit-learn version; see the current [`TfidfVectorizer` documentation][2].

## References

- [scikit-learn][1]
- [TF-IDF feature extraction][2]
- [TfidfVectorizer API][3]
- [Cosine similarity API][4]
- [Original project example][5]

[1]: https://scikit-learn.org/
[2]: https://scikit-learn.org/stable/modules/feature_extraction.html#tf-idf-term-weighting
[3]: https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html
[4]: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html
[5]: https://github.com/Ray-Young/RSS-Reader
[6]: {{ '/assets/vectorize/formula_one.png' | relative_url }}
[7]: {{ '/assets/vectorize/formula_two.png' | relative_url }}
[8]: {{ '/assets/vectorize/formula_three.png' | relative_url }}
