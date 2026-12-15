# Week 2 — AI Deep Dive Notes
Date: Tue 15 Dec 2026

---

## 1. RAG 2: Retrieval vs Fine-Tuning vs Long Context

### Core Idea
Four techniques, four different problems. Not competitors on one axis.

### The Four Techniques — What Each Solves

**Retrieval (RAG)**
- Solves: corpus is far larger than any context window, and changes
- How: select a small relevant subset at request time and put it in the prompt

**Long context**
- Solves: corpus is small, bounded, needed in full
- How: put the whole relevant text in the prompt every time

**Fine-tuning**
- Solves: model can already do the task but does it in the wrong shape, tone, format, or default judgments
- How: adjust weights on example inputs and outputs

**Tool / API access**
- Solves: answer is computed or transactional, not written down anywhere
- How: give the model functions that query your systems of record

### The Expensive Mistake
Using the third (fine-tuning) to solve the first (RAG).
> Fine-tuning teaches form, not facts.

Knowledge problem → RAG. Behavior problem → fine-tuning. Capability problem → tools.

### Decision Order (ask in this sequence)
1. Does the model already know enough? → Prompting, stop
2. Need external context, known at query time / full text < 200K? → Long context
3. Context only known at query time (private / fresh / needs citations)? → RAG
4. Need to execute actions / query database? → Tools

> Each level costs ~2×–15× tokens, latency and debug complexity rise together. Simplest that works.

### Fine-Tuning Decision Check
Ask these 3 questions in order:

1. Is the problem about behavior (style/tone/format), not knowledge?
   - Yes → fine-tuning might help
   - No → use RAG for knowledge

2. Can prompting (few-shot / role) already do it?
   - Yes → stop, don't fine-tune
   - No → fine-tuning is a candidate

3. Do you have enough labeled examples?
   - Yes → you can fine-tune
   - No → collect data first, or use few-shot

### Long Context vs RAG — Two Traps

**Cost cliff**
- Sending a big context every time = expensive at high volume
- Retrieving a few chunks = much cheaper
- Difference: orders of magnitude

**Silent recall failure**
- One fact hidden in a big context → model finds it 99%+ of the time
- Many facts in a big context → model misses some, and doesn't tell you
- It fails quietly — no error, just wrong answers

### Goal
Answer "why RAG instead of fine-tuning?" in 30 seconds.

---

## 2. Vector Embeddings

### Simple Line
An embedding turns text into a list of numbers so that similar meaning = nearby vectors.

### In RAG
- Embed your documents → store vectors in a vector DB
- Embed the user's question → find the nearest vectors → fetch those chunks → put them in the prompt

### Key Idea
Meaning becomes geometry. "car" and "automobile" land close together even though they share no words.

---

## 3. Comparison Table (3-row)

| | Cost | Freshness | Citations |
|---|---|---|---|
| RAG | Medium (retrieval per query) | Fresh — reads live corpus | Yes — can cite sources |
| Fine-tuning | High (training) | Stale — frozen at training | No |
| Long context | High per query (tokens) | Fresh — full text in prompt | Yes (if text included) |

### Real Examples (to fill in if you want)
- Fine-tuned model: e.g. a customer-support tone-tuned model
- Long-context model: e.g. 200K-context model reading a full contract
- RAG product: e.g. a docs chatbot that cites sources

---

## Sources
- IBM Technology — "Is RAG Still Needed? Choosing the Best Approach for LLMs" (YouTube)
- Andrej Karpathy — "Intro to Large Language Models" (YouTube)
