**Vector Stores and Vector Databases: Notes**

---

**1. Vector store vs vector database**
- **Vector store:** a library or component that stores embeddings and does similarity search, often inside your own process (FAISS, Chroma local).
- **Vector database:** a full system with persistence, metadata filtering, scaling, access control and APIs (Pinecone, Qdrant, Weaviate, Milvus, pgvector).
- LangChain gives all of them one interface: `add_documents`, `delete`, `similarity_search`, with `k` (number of results) and `filter` (metadata) options. You can switch stores without changing your app logic.

---

**2. Core operations**
- Add: embed chunks and store them with metadata and IDs.
- Search: embed the query, then return the top-k closest vectors.
- Filter: restrict by metadata (for example `source="a.pdf"`).
- Delete or update: remove or replace chunks by ID.
- Persist: save to disk so you don't re-embed every run.

```python
from langchain_chroma import Chroma

vector_store = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db",
)
results = vector_store.similarity_search("your question", k=4)
retriever = vector_store.as_retriever(search_kwargs={"k": 4})
```

```python
from langchain_community.vectorstores import FAISS

db = FAISS.from_documents(chunks, embeddings)
db.save_local("faiss_index")
```

Check the import path against your pinned version.

---

**3. Popular options**

| Store | Type | Cost | Best for |
|---|---|---|---|
| FAISS | In-process library | Free (your compute) | Offline or batch work, very fast, no filtering built in |
| Chroma | Embedded DB | Free locally, paid cloud | Learning, prototypes, small apps (about 1K to 1M vectors) |
| pgvector | Postgres extension | Cost of your Postgres | Apps already on Postgres, small to mid scale |
| Qdrant | Self-host or cloud | Free self-hosted, usage-based cloud | Strong filtering, running your own database |
| Milvus | Self-host or cloud | Free self-hosted | Large scale, self-managed |
| Weaviate | Self-host or cloud | Free cluster, Flex from $45/month | Hybrid search, managed use |
| Pinecone | Managed only | Builder $20/month, Standard $50/month minimum | Production with no ops work |

---

**4. Pros and cons**

**FAISS**
Pros: very fast, free, handles huge data in memory.
Cons: a library, not a product. Filtering and persistence are mostly DIY, and it has no hybrid search.

**Chroma**
Pros: easiest setup, no new infrastructure, good for learning.
Cons: limited filtering and hybrid search, and not meant for large managed production.

**pgvector**
Pros: keeps vectors next to your relational data and reuses existing Postgres.
Cons: needs tuning, and it is slower than specialised databases at very large scale.

**Qdrant / Milvus**
Pros: production grade, strong filtering, open source.
Cons: you run and maintain it yourself, or pay for cloud.

**Weaviate**
Pros: hybrid search, free cluster to try.
Cons: pricing tiers have changed several times, and the Premium price is not public.

**Pinecone**
Pros: fully managed, scales without ops work.
Cons: vendor lock-in, and usage-based costs can rise quickly with heavy query load.

---

**5. Costs (rough, list prices from late 2026)**
- Local (FAISS, Chroma, pgvector): $0 for software, you pay only for your machine.
- Pinecone: Builder $20/month flat, Standard $50/month minimum usage.
- Weaviate Cloud: Flex from $45/month pay-as-you-go, and the free plan allows 100,000 objects.
- Qdrant Cloud: usage-based, with no published entry price.
- One comparison estimated a 10,000-user app at about $21 to $253/month depending on the vendor: Chroma $51, Qdrant $103, Pinecone $113, Weaviate $253.
- Cost drivers: vector count, vector dimensions, storage, read/write volume, backups and data transfer.
- These figures come from third-party comparisons, so treat them as estimates.

---

**6. When to use what**
- Learning or prototype: Chroma or FAISS.
- Offline or batch search, speed matters most: FAISS.
- Already on Postgres, moderate scale: pgvector.
- Need strong metadata filtering, self-hosted: Qdrant.
- Very large scale, self-managed: Milvus.
- Production, no ops team: Pinecone or a managed cloud (Weaviate or Qdrant Cloud).
- Need hybrid (keyword + vector) search: Weaviate, or a store with hybrid support.

---

**7. Key points**
- Use the same embedding model for indexing and querying.
- Store useful metadata (source, page, date) so you can filter later.
- Choose the similarity metric (cosine, dot product, L2) when you create the index. It is hard to change later.
- Persist your index so you don't re-embed every run.
- Embedded stores (FAISS, Chroma) fit prototypes. Managed or server databases fit production.
- ANN search is approximate, so tune `k` and test retrieval quality.
- Changing the embedding model means re-embedding everything.