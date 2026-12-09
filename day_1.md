# Day 1 — LLMs 101: Tokens, Context Window, Temperature

## 1. Tokens

LLMs do not read characters or words. They read **tokens**: sub-word chunks from a fixed vocabulary.

**Example:** `"Tokenization is fascinating!"` → `["Token", "ization", " is", " fascinating", "!"]`

Each token maps to an integer ID. The model operates on numbers, not text.

**Rough rule:** 1 token ≈ ¾ of an English word (or ~4 characters). This rule breaks on code, URLs, and non-Latin scripts — those cost more tokens.

**Why it matters:** pricing is per-token, context windows are measured in tokens, and longer prompts leave less room for the response.

---

## 2. Context Window

The maximum number of tokens the model can process at one time. Everything must fit:

> system prompt + conversation history + your input + the model's output

Think of it as a **working memory budget**, not permanent memory. Once exceeded, older information must be dropped or summarized.

Modern models range from 4K to over 1M tokens, but it is **always finite**.

---

## 3. Temperature

Controls randomness of the next-token pick.

- **Low temperature (→0):** sharper distribution, model picks the most likely token repeatedly. Stable, predictable, repetitive.
- **High temperature (→1+):** flatter distribution, lower-probability tokens become more likely. Creative, varied, less reliable.

**Practical ranges:**
- 0–0.3 → agents / reliable outputs
- 0.7–1.0 → creative tasks

In a chat UI (like ChatGPT), you usually cannot set temperature — the provider does it for you. You control it when using APIs or local models.

---

## My 3-Sentence Goal

> Tokens are sub-word chunks that LLMs actually process, each mapped to an integer ID. The context window is the maximum token budget for everything in one interaction — input plus output. Temperature controls how randomly the model samples the next token: low means predictable, high means creative.

---

## The Catch

ChatGPT's web UI doesn't let you set temperature. So either:

1. Use a UI that exposes it (**Playground**, or a **local model**), or
2. Note in your log: *"ChatGPT locks temperature; I observed variability only by re-running the same prompt and comparing outputs"* — and that's a perfectly valid finding to write down.

> The PDF's goal is that you can **explain** temperature, not that you necessarily toggled it.