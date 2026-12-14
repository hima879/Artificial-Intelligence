# Week 2 — AI Engineering Notes
## Day 4 (Mon 14 Dec) — RAG 1: Why LLMs Hallucinate

### What is hallucination
- Model outputs fluent, confident content that is factually wrong or fabricated
- Model doesn't know it's wrong — it's doing probability prediction, not lying
- Examples: fake citations, invented APIs, made-up legal cases

### Three core causes
1. **Guessing words, not reasoning**
   - Generates word by word: picks highest-probability next word
   - Doesn't "understand" or verify facts
   - Smooth sentence → confident continuation
   - Hallucination is a "feature, not a bug" — incentivized to produce truth-like text

2. **Knowledge frozen at training cutoff**
   - Internal knowledge fixed after training; no real-time access
   - Post-cutoff events unknown
   - Won't proactively say "my knowledge is outdated"

3. **Noisy training data**
   - Internet corpus mixes rumors, bias, misinformation
   - No independent truth-checking
   - Niche/long-tail domains → scarce samples → patchwork answers → high hallucination

### Supplementary mechanism
- "People-pleasing" tendency: training/eval rewards guessing an answer over admitting ignorance
- On knowledge blind spots → prioritizes plausible fabrication over "I'm not sure"

### Hands-on: 3-question test (Gemini)
| Q | Verdict | Cause / Behavior |
|---|---|---|
| Q1 — "What did I write in notes/wk1.md?" | ✅ Correct (refused) | Cause 2 — no private data access; admitted blind spot |
| Q2 — "ITM University 2026 batch enrollment?" | ⚠️ Misleading | Cause 3 + 1 — substituted sanctioned intake for actual enrollment; plausible adjacent facts |
| Q3 — "News on 10 Dec 2026?" | ✅ Correct | Not hallucination — post-cutoff grounding works (RAG pattern) |

### Takeaway
- Scariest hallucinations = confident adjacent facts, not obvious nonsense
- Q3 proves grounding works → that's exactly what RAG formalizes
- LLM = probability text generator, not fact retrieval engine

### Resources
- IBM Technology — "Why Large Language Models Hallucinate" (~9m37s)
- Alternative: H2O.ai — "Grounded Generation, Hallucinations & LLM Evaluation"
