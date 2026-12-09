# Day 1: LLMs 101 (Tokens, Context Window, Temperature)

## 1. Tokens
* **Tokens != Words:** Tokens are sub-word chunks that LLMs actually understand and process.
* **IDs:** Each token has its own unique numerical ID.
* **Cost/Efficiency:** Non-English words (and code) are token-costly. Because token vocabularies are English-heavy, pasting code or non-English context will drain your token limits much faster than plain English.

## 2. Context Window
* **Definition:** The maximum token budget for everything during one interaction (input + output + any system prompts).
* **Implication:** Once it's full, older information gets dropped. 

## 3. Temperature
* **Definition:** Controls how randomly the model samples the next token.
* **Low (0 - 0.3):** Most reliable, repetitive, predictable, deterministic.
* **High (0.7 - 1.0):** Creative, varied, but less reliable.

---
*Goal check: Can I explain all three terms in 3 sentences without notes?* 
-> (Add your 3-sentence spoken explanation here if you want to keep it).
