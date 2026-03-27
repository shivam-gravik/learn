# Week 1: Vectors, Matrices, and Thinking in Tensors

> **Phase:** 1 — Mathematical Foundations
> **Time budget:** ~7 hours
> **Dates:** March 30 – April 5, 2026

## Why This Matters

Every ML model is a sequence of linear algebra operations. If you can think in tensors, the rest of ML is pattern recognition over that foundation. This is analogous to understanding TCP/IP before building distributed systems.

---

## Outcomes

- [ ] Fluent with vector/matrix operations in NumPy
- [ ] Understand dot products, matrix multiply, broadcasting
- [ ] Can manipulate data as tensors instead of rows/objects

---

## Day 1–2 (Mon–Tue): Concept Foundation — 2 hrs

### Topics in Order

1. **Vectors** (30 min) — A vector is a list of numbers representing a point in space OR a direction. In ML, every data point is a vector, every word is a vector, every image is a very long vector.
2. **Dot product** (30 min) — Measures similarity between two vectors. Formula: `a · b = Σ(aᵢ × bᵢ)`. High dot product = similar direction.
3. **Matrix multiplication** (30 min) — A batch of dot products. When a neural net "processes" input, it multiplies your input vector by a weight matrix. Shape rule: `(m×n) @ (n×p) → (m×p)`.
4. **NumPy basics** (30 min) — Arrays, shapes, dtypes, indexing, slicing, broadcasting.

### Exercise 1: Core Operations from Scratch

Implement in pure Python (no NumPy), then verify:
```python
def dot_product(a, b): ...
def matrix_multiply(A, B): ...
def cosine_similarity(a, b): ...
```

**Checkpoint:** Can you predict the shape of `np.dot(A, B)` for any given shapes of A and B?

---

## Day 3–4 (Wed–Thu): Build — 3 hrs

### Exercise 2: Document Similarity Engine

Build a minimal search engine:
1. Take 10–15 short text documents (write your own or use news headlines)
2. Create a vocabulary (unique words across all docs)
3. Represent each document as a TF-IDF vector (implement TF-IDF yourself)
4. Given a query, compute cosine similarity against all documents
5. Return the top-3 most similar documents

### Exercise 3: Image as a Tensor

1. Load MNIST images using `torchvision.datasets.MNIST`
2. Inspect shape (28×28), flatten to (784,)
3. Compute dot product between two digit images
4. Compute cosine similarity between all pairs of first 100 images
5. Visualize the similarity matrix as a heatmap — same digits should cluster

**Checkpoint:** Does your similarity matrix show block-diagonal structure?

---

## Day 5–6 (Fri–Sat): Deepen — 1.5 hrs

### Exercise 4 (Stretch): KNN Classifier

1. Implement K-Nearest Neighbors using only NumPy
2. For a test image, compute distances to all training images
3. Find K nearest, predict majority class
4. Test on MNIST (first 1000 train, first 200 test)
5. Try K=1, 3, 5, 7 — which works best?

---

## Day 7 (Sun): Reflect & Ship — 0.5 hrs

### Write `notes.md` covering:
1. What is a tensor and why does ML think in tensors?
2. Why is cosine similarity preferred over dot product for comparing documents?
3. What does matrix multiplication actually "do" to data?
4. One analogy connecting tensors to distributed systems or databases
5. What surprised you this week?

---

## Deliverables

- [ ] `linear_algebra.py` — dot product, matmul, cosine similarity
- [ ] `doc_similarity.py` — document similarity engine
- [ ] `image_similarity.py` — MNIST similarity matrix
- [ ] `knn.py` — KNN classifier (stretch)
- [ ] `notes.md` — engineering notes

## Exit Criteria

- [ ] Can explain dot product geometrically and algebraically
- [ ] Can predict the output shape of any matrix multiply
- [ ] Can write NumPy code without shape errors on first try (mostly)
- [ ] Completed the document similarity exercise
