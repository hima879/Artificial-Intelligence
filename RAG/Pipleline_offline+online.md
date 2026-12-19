───────────────────────────────────────────────────────────────────────────
 [OFFLINE] Ingestion & Vector Storage (Done Once)
───────────────────────────────────────────────────────────────────────────
 [ PDF ] 
    │
  (load)
    ▼
 [ raw text ] 
    │
  (chunk)
    ▼
 [ chunks ] 
    │
  (embed)
    ▼
 [ vectors ] 
    │
  (store)
    ▼
 [ Chroma DB ] ─────────┐
                        │ (stored vector index)
                        │
────────────────────────┼──────────────────────────────────────────────────
 [ONLINE] Query & Retrieval (Every Request)
────────────────────────┼──────────────────────────────────────────────────
                        ▼
 [ question ] ──► (embed) ──► [ q-vector ] ──► [ search (top-k) ]
                                                      │
                                                      ▼
 [ prompt = system + chunks + question ] ◄──── [ retrieved chunks ]
    │
    ▼
 [ LLM ] ──► [ LLM answer (cites page 12) ]
───────────────────────────────────────────────────────────────────────────
