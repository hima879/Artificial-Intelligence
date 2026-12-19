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

RAG has **two flows** that meet at a vector DB:

- **Offline (ingest)**: documents → chunks → embeddings → vector DB. Done **once** (or when docs change).
- **Online (query)**: question → embedding → similarity search → top-k chunks → prompt → LLM answer. Done **every query**.

**Library analogy:** offline = cataloguing books onto shelves; online = a librarian finds the right pages for your question and hands them to a writer to answer from.

---

## 2. Real-Life Example (the hospital PDF)

**Scenario:** a hospital's 40-page patient-policy PDF. A nurse asks:
> *"What's the leave policy for night-shift staff?"*

- **Offline:** split PDF into ~200 chunks → embed each with MiniLM (384-dim) → store in Chroma with metadata `{page, section}`.
- **Online:** embed the question → search Chroma → top-3 chunks return (e.g. page 12 §3.2, page 15 §4.1, page 22 §6.3) → put chunks in prompt → LLM answers **from those chunks** and cites page 12.

Without RAG: the LLM doesn't know the policy or makes one up (hallucination).
With RAG: it answers from retrieved text and cites the source.

---

## 3. Short Notes — Pipeline Steps

### OFFLINE (ingest, once)
1. **Load** docs (PDF, HTML, DB rows)
2. **Chunk** — split into ~200–500 token pieces
3. **Embed** — each chunk → vector (e.g. 384-dim)
4. **Store** — vector + metadata in vector DB (Chroma / FAISS)

### ONLINE (query, every time)
1. **Embed question** → same embedding model
2. **Retrieve** top-k nearest chunks (similarity search)
3. **Augment** — put chunks into the prompt
4. **Generate** — LLM answers from chunks, cites sources

### Key details
- **Same embedding model** for chunks and question — otherwise vectors don't match
- **Top-k** usually 3–5; too few = missing context, too many = noise + cost
- **Metadata** (page, section, date) → for filtering and citations
- **Chunk size** — too big = irrelevant text dilutes; too small = context lost
- **RAG ≠ fine-tuning** — RAG fetches fresh facts; fine-tuning changes style

### Why retrieval beats long-context
- Long context = expensive + model degrades over very long prompts
- RAG = only relevant chunks enter the prompt → cheaper + sharper

---

## 4. Pipeline Diagram (both flows)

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
