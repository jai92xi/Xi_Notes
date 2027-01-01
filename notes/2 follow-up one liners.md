# **1. RAG**

\- **Retriever**

- **Search Techniques**
  - Dense Retriever – Semantic similarity (Embeddings / Cosine Similarity).
  - Sparse Retriever – Exact keyword search (BM25 / TF-IDF).
  - Hybrid Search – Dense + Sparse.
    - RRF – Rank aggregation algorithm.
- **Retrieval Accuracy Improving Techniques**
  - MMR – Query relevance + diversity from already selected chunks.
  - Reranking – Cross-encoder (BAAI/bge-reranker-v2-m3).
- **Vector DB**
  - Azure AI Search
  - Pinecone
  - Weaviate
  - FAISS
  - Milvus

\- **Embedding**

- Process of converting text into numerical embedding vectors.
- **Model:** OpenAI `text-embedding-3-large`.
- **Embedding Migration**
  - Blue-Green Index Migration.
  - Re-embedding – Generate new vectors.
  - Re-indexing – Build new vector index.
  - Switch traffic after validation.

# **2. Transformers & LLMs**

\- **Tokenization**

- BPE – Byte Pair Encoding.
  - GPT-family tokenizers – BPE-based approaches.
  - Llama 3 – BPE-based tokenizer.
- Subword Tokenization – Handles rare and unseen words.

\- **Inference Optimization**

- KV Cache – Avoids recomputation by storing previous Keys and Values.
- Prefix Caching – Reuses KV cache for shared prompt prefixes.
  - vLLM – `enable_prefix_caching=True`.
- FlashAttention – Speeds up attention computation with less GPU memory usage.
- PagedAttention – Splits KV cache into small blocks; improves GPU memory utilization.

\- **Attention Architectures**

- MHA – Separate K/V heads for each Q head.
- GQA – Multiple Q heads share fewer K/V heads.
  - Llama 3.1 8B – 32 Q heads, 8 KV heads.
- MQA – All Q heads share a single K/V head.
