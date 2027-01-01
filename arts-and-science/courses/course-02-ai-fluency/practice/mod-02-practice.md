# Practice — Module 2: Explore Generative AI

> Attempt every question on your own first. Check your answers afterwards in [`../solutions/mod-02-solutions.md`](../solutions/mod-02-solutions.md).

## Part A — Multiple Choice Questions (5 MCQs)

1. What makes **Generative AI** different from traditional **Predictive AI**?
   - A) Generative AI creates new content (text, images, audio, code), whereas predictive AI classifies or forecasts from existing data.
   - B) Predictive AI always writes poems; Generative AI only filters spam.
   - C) Generative AI never uses training data.
   - D) There is no difference at all.

2. At a simple level, how does a **Large Language Model (LLM)** generate a sentence?
   - A) It looks up the exact paragraph inside a frozen Wikipedia PDF.
   - B) It breaks text into tokens and predicts the most statistically likely next token step by step.
   - C) It asks a human operator to type each answer behind the scenes.
   - D) It always verifies every claim against a live library catalog automatically.

3. What is an **AI hallucination**?
   - A) When a laptop screen flickers due to a loose cable
   - B) When Generative AI produces a confident, realistic-sounding, yet factually false output or fake citation
   - C) When an image takes too long to download
   - D) A virus hidden inside a `.jpg` file

4. Which technique is **most effective** for reducing hallucinations when summarizing a 10-page college policy PDF?
   - A) Asking AI to "sound extra confident and creative"
   - B) **Grounding**: providing the exact PDF text and instructing the AI to answer *only* from it (and say "I don't know" if absent)
   - C) Using shorter, vaguer prompts with no context
   - D) Trusting the first answer without checking

5. Uploading a photo of a handwritten whiteboard diagram and asking AI to convert it into structured bullet notes is an example of:
   - A) Multimodal AI
   - B) Narrow spreadsheet sorting
   - C) Phishing
   - D) Version history

## Part B — Scenario Challenge

You ask an AI assistant for *"3 real court case citations supporting environmental conservation in India."* It gives you 3 impressive-looking case names with dates and page numbers.

1. Why is copying these straight into your seminar paper risky?
2. Write **2 verification steps** you must complete AND **1 improved prompt** you could send next time to reduce the risk of fake citations.

## Part C — Hands-On Lab Checklist

- [ ] Give an AI tool a short paragraph of your own lecture notes and ask it to summarize in 3 bullets *using only the text provided*.
- [ ] Ask a follow-up question whose answer is **not** in that paragraph — check whether it admits it's missing or tries to guess!
- [ ] Compare 2 outputs for the same task: one **vague prompt** vs one **grounded prompt**.
- [ ] Record 1 example where verifying a fact manually caught an exaggeration, outdated detail, or missing source.
