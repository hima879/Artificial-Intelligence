# RAG 3: The Pipeline on Paper — Offline + Online Flows

**Date covered:** Thu 17 Dec 2026 (catch-up done Sat 19 Dec)  
**Topic folder:** `RAG/`  
**Image:** `RAG_Pipeline_offline+online.png`

![RAG Pipeline — Offline + Online](https://github.com/hima879/Artificial-Intelligence/blob/main/RAG/RAG_Pipeline_offline%2Bonline.png?raw=true)

---

## Learning Outcomes
By the end of this note you should be able to:
- Draw the **offline (ingest)** and **online (query)** RAG flows from memory
- Label every step with its **input → output**
- Explain the hospital-policy example aloud in **60 seconds**
- State why the **same embedding model** must be used for chunks and question
- Explain the **top-k** and **chunk size** trade-offs

---

## 1. Intro

Retrieval-Augmented Generation (RAG) has **two flows** that meet at a vector database:

* **Offline (ingest):** documents → chunks → embeddings → vector DB. Done **once** (or when docs change).
* **Online (query):** question → embedding → similarity search → top-k chunks → prompt → LLM answer. Done **every query**.

> **Library analogy:**  
> * **Offline:** Cataloging books onto library shelves by topic.  
> * **Online:** A researcher finds the exact pages answering your question and hands them to a writer to craft the answer.

---

## 2. Real-Life Example (the hospital PDF)

**Scenario:** A hospital's 40-page patient-policy PDF. A nurse asks:
> *"What's the leave policy for night-shift staff?"*

* **Offline:** Split the PDF into ~200 chunks → embed each with MiniLM (384-dim) → store in Chroma with metadata `{page: 12, section: "3.2"}`.
* **Online:** Embed the question → search Chroma → top-3 chunks return (e.g., page 12 §3.2, page 15 §4.1, page 22 §6.3) → put chunks into prompt → LLM answers **from those chunks** and cites page 12.

| Without RAG | With RAG |
| :--- | :--- |
| LLM doesn't know the hospital policy or makes one up (**hallucination**). | LLM answers directly from retrieved text and **cites exact sources**. |

---

## 3. Short Notes — Pipeline Steps

### OFFLINE (ingest, once)
1. **Load** — Ingest docs (PDF, HTML, TXT, DB rows).
2. **Chunk** — Split text into manageable pieces (~200–500 tokens).
3. **Embed** — Convert each text chunk → vector (e.g., 384 or 1536-dim numerical array).
4. **Store** — Save vector + original text + metadata (page, section, URL) in vector DB (Chroma, FAISS).

### ONLINE (query, every time)
1. **Embed question** — Convert query into a vector using the **exact same** embedding model.
2. **Retrieve** — Perform similarity search (e.g., cosine distance) to fetch top-$k$ nearest chunks.
3. **Augment** — Insert retrieved chunks + system instruction + original question into the prompt.
4. **Generate** — LLM synthesizes the answer strictly grounded in the provided chunks, citing sources.

### Key details
* **Same embedding model:** Crucial for chunks and questions—similarity metrics only function if both belong to the exact same vector space.
* **Top-k ($k$):** Typically 3–5. Too low = missing context; too high = cost, latency, and noise.
* **Metadata:** (page, section, date) enables pre/post-filtering and verified citations.
* **Chunk size:** Too large dilutes specific facts; too small fragments connected context.
* **RAG vs. Fine-tuning:** RAG injects dynamic external knowledge; fine-tuning updates internal style, tone, or specialized jargon.
* **Why retrieval beats long-context:** Feeding endless documents into a context window is expensive, slow, and prone to "lost in the middle" degradation. RAG pinpoints only relevant text.

---

## 4. Pipeline Diagram (both flows)

### Quick Sketch Reference
```text
OFFLINE:
PDF ──load──▶ raw text ──chunk──▶ chunks ──embed──▶ vectors ──store──▶ Chroma
                                                                        │
ONLINE:                                                                 │
question ──embed──▶ q-vector ──search(top-k)──▶ chunks ◀───────────────┘
                                    │
                                    ▼
                          prompt = system + chunks + question
                                    │
                                    ▼
                               LLM answer (cites page 12)
