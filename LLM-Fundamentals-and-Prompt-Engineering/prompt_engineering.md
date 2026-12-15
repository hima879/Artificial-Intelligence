# Prompt Engineering Notes

Working notes from my AI/ML Launchpad sprint — Day 2 (Prompting 101).
Covers the prompting topics I actually use: zero-shot, few-shot, system prompts,
chain of thought, structured output, constraints, iterative refinement,
interview-style prompting, and the advanced strategies.

**Reference:** Prompt Engineering Full Course lecture on YouTube by [Tech With Tim](https://www.youtube.com/@TechWithTim)

---

## Table of Contents

1. [Prompt Engineering — Intro](#1-prompt-engineering--intro)
2. [Zero-Shot Prompting](#2-zero-shot-prompting)
3. [Few-Shot Prompting](#3-few-shot-prompting)
4. [System Prompt](#4-system-prompt)
5. [Chain of Thought (CoT)](#5-chain-of-thought-cot)
6. [Structured Output (JSON)](#6-structured-output-json)
7. [Constraints & Negative Prompting](#7-constraints--negative-prompting)
8. [Iterative Refinement](#8-iterative-refinement)
9. [Interview-Style Prompting](#9-interview-style-prompting)
10. [Advanced Strategies](#10-advanced-strategies)
11. [Common Mistakes & Fixes](#11-common-mistakes--fixes)
12. [Quick Recap](#quick-recap)

---

## 1. Prompt Engineering — Intro

Prompt engineering is the practice of writing instructions that make a language
model produce **reliable, usable output**. It is not magic words — it is clarity,
examples, and constraints so the response fits what your code expects.

For an AI engineer, prompting is an engineering surface: if the prompt returns
inconsistent labels or malformed JSON, the downstream pipeline breaks.

---

## 2. Zero-Shot Prompting

Instruction only, **no worked examples**. The model relies on what it already learned.

**When to use:** Simple, well-known tasks — sentiment, summarization, translation.

**Example:**

```text
Classify the sentiment of this sentence as POSITIVE, NEGATIVE, or NEUTRAL.
Sentence: "The delivery was late but the support team fixed it fast."
```

**Limitation:** Drifts on ambiguous labels or strict format requirements.

---

## 3. Few-Shot Prompting

Give the model **2–5 worked examples** so it infers format, tone, and decision boundary.

**When to use:** Zero-shot drifts, format is specific, or labels are ambiguous.

**Example:**

```text
Classify sentiment as POSITIVE, NEGATIVE, or NEUTRAL.

Sentence: "Absolutely loved it." -> POSITIVE
Sentence: "Worst purchase ever." -> NEGATIVE
Sentence: "It arrived on Tuesday." -> NEUTRAL

Sentence: "The delivery was late but the support team fixed it fast." ->
```

**Tips:**

- 2–5 examples is usually enough; more adds cost without much gain.
- Cover edge cases, not just easy ones.
- Keep every example in the exact output format you want.
- Put the most representative examples last, closest to the real query.

---

## 4. System Prompt

A persistent instruction block set **before** the user message. It defines role,
rules, and static context for the whole conversation.

**What goes in it:** Role ("You are a sentiment classifier"), rules ("Only output
valid JSON"), tone, fixed background.

**What stays out:** The changing task input — that goes in the user message.

**Example:**

```text
SYSTEM:
You are a sentiment classifier.
Rules:
1. Output only valid JSON with keys "label" and "confidence".
2. Labels: POSITIVE, NEGATIVE, NEUTRAL.
3. No preamble, no explanation.

USER:
Sentence: "The delivery was late but the support team fixed it fast."
```

**Why separate it:** Rules are written once, not repeated every turn; many APIs
cache it, saving cost and latency. System instructions generally override
conflicting user instructions.

---

## 5. Chain of Thought (CoT)

Ask the model to **show its reasoning step by step** before the final answer.

**When to use:** Math, logic, multi-hop reasoning, complex comparisons.

**When to skip:** Simple lookups or fast classification — CoT adds latency and cost.

**Zero-shot CoT example:**

```text
A hospital has 240 beds. 35% are occupied by surgical patients.
Of the remaining beds, half are occupied by medical patients.
How many beds are free?

Let's think step by step.
```

**Few-shot CoT:** Show examples that include the reasoning steps, not just the answer.

**Watch out:** CoT can produce plausible but wrong reasoning — always check the steps.

---

## 6. Structured Output (JSON)

Force the model to reply in a fixed format that matches a schema, so your code can
parse it directly.

**Why it matters:** Free text is hard to parse; JSON makes failures visible
(missing key, wrong type, extra preamble).

**Example:**

```text
Classify the sentence below.
Output only JSON matching this schema:
{"label": "POSITIVE" | "NEGATIVE" | "NEUTRAL", "confidence": float 0-1}

Sentence: "The delivery was late but the support team fixed it fast."
```

**Expected output:**

```json
{"label": "NEUTRAL", "confidence": 0.62}
```

**How to enforce it:**

- Put the schema in the prompt.
- Use API parameters like `response_format` where available.
- Prefill the assistant reply with `{` to block preamble.
- Set `temperature=0`.
- Always validate the output in code before using it.

---

## 7. Constraints & Negative Prompting

**Constraints** are explicit limits that narrow the output. **Negative prompting**
means telling the model what *not* to do.

**Constraints — be specific:**

- Length: "max 3 bullets", "under 20 words".
- Format: "JSON only", "one sentence".
- Scope: "use only the given text".

**Negatives — for known failure modes:**

- "No preamble."
- "Don't guess if the answer isn't in the text."
- "Don't add extra keys."

**Tips:**

- Put constraints at the end of the prompt — it gets more attention.
- Positive framing often wins ("Output only JSON" beats "don't write text").
- Keep 3–5 constraints max; more dilutes all of them.

---

## 8. Iterative Refinement

Improve a prompt through repeated **test → log → fix → retest** cycles, not one
big rewrite.

**The loop:**

1. Write the prompt.
2. Test on a fixed set of 10–20 real inputs.
3. Log every failure (missing key, wrong label, preamble).
4. Fix one thing.
5. Retest and compare.
6. Version the prompt so you can roll back.

**Stop rule:** Stop when the failure rate is acceptable, not when it's perfect.

---

## 9. Interview-Style Prompting

Make the model act as an interviewer — asking you questions one at a time and
scoring answers.

**Example:**

```text
You are a technical interviewer for an AI Engineer internship.
Ask me one question at a time and wait for my answer before the next.
After each answer, score it 1-5 on: clarity, correctness, depth, trade-offs.
End the session with a summary and one thing to improve.
Start with: "Explain RAG in 60 seconds."
```

**Use it for:** Mock interviews, rehearsing explanations aloud (RAG, logistic
regression), finding weak spots before a real screen.

---

## 10. Advanced Strategies

### 10.1 System vs User Prompts (API Context)

- **System prompt:** role, rules, and static context set once — many APIs cache
  it, cutting cost and latency.
- **User prompt:** the dynamic per-request input — keep static rules out of it so
  they aren't repeated every call.

### 10.2 Prompt Chaining

- **How:** break a task into steps — step 1 output feeds step 2 input, each with
  one clear job.
- **Why:** simpler prompts per step, easier to debug, failures caught early.

**Example chain — summarize then classify:**

```text
Step 1 (extract): "Extract the key complaint from this review."
Step 2 (classify): "Given this complaint: <output of step 1>,
classify severity as LOW, MEDIUM, or HIGH."
```

### 10.3 Self-Evaluation

- **How:** add a second step — "score this answer 1–5 on correctness and format,
  list any failures."
- **Why:** catches format breaks and weak answers early; pair with a fixed test
  set so scores are comparable.

### 10.4 Temperature & Other Parameters

- **Temperature:** Low (0–0.3) = deterministic, best for extraction/JSON;
  high (0.7–1.0) = varied, best for brainstorming.
- **Other knobs:** `max_tokens` caps length (and cost); `top_p` / `top_k` limit
  which tokens are considered; stop sequences end output cleanly.

---

## 11. Common Mistakes & Fixes

Most prompt failures are clarity, structure, or testing failures — not model
failures.

| Mistake | Fix |
|---|---|
| Vague instructions ("be short") | Give a measurable limit ("under 20 words") |
| No output format | Specify a JSON schema or exact structure |
| Too many rules stacked | Keep 3–5 constraints; more dilutes all of them |
| No examples on a fuzzy task | Add 2–3 few-shot examples covering edge cases |
| Changing data in the system prompt | Static rules in system; changing input in user message |
| No test set | Keep 10–20 fixed inputs to compare versions fairly |
| Changing many things at once | Change one variable per iteration, log failures |
| Trusting output blindly | Validate JSON/structure in code before use |

---

## Quick Recap

Zero-shot first → few-shot if it drifts → system prompt for static rules →
CoT for step tasks → structured output for parseable results → test on a fixed
set → refine one variable at a time.
