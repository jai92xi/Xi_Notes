#### <mark>**RRF — Reciprocal Rank Fusion in RAG**</mark>

- RRF is a <mark>**rank-aggregation algorithm**</mark>.
- <mark>**Combines results from multiple retrievers**</mark>, such as **BM25** and **Dense Vector Search**.
- Uses **ranks, not raw scores**.
  - why? BM25 and vector search produce scores on different scales. Example: **BM25:** `10–200` vs **Cosine Similarity:** `0.70–0.95`.

**Formula**

$$
RRF(d) = \sum_{r \in R} \frac{1}{k + rank_r(d)}
$$

**Real-world implementation**

```python
from langchain_classic.retrievers import EnsembleRetriever

retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, dense_retriever],  # BM25 + Vector
    weights=[0.4, 0.6],                            # Retriever importance
    c=60                                           # RRF constant (k)
)
```

**Interview Follow-up: Hybrid Search and RRF**

**Q: A product name ranks #1 in BM25 but is missing from dense search. Why might it not appear in the final top 5?**

Example:
- Product          (BM25 rank 1 only): 1/61 = 0.0164
- Another document (rank 50 in both) : 2/110 = 0.0182

**Solution:**
Increase BM25 weight for exact-match queries or retrieve more candidates before reranking.
weights=[0.7, 0.3],                            # Retriever importance

https://jai92xi.github.io/AIBrainBox/?id=XI-00024
