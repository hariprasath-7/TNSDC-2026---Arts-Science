# Module 2: Explore Generative AI

- **Course:** [AI Fluency](../../README.md) (6 hrs total)
- **Estimated Time:** ~50 minutes
- **Official Resource Link:** [AI Fluency — Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/ai-fluency/) *(course-level path from cell `A9`)*
- **Practice:** [mod-02-practice.md](../../practice/mod-02-practice.md) | **Solutions:** [mod-02-solutions.md](../../solutions/mod-02-solutions.md)

## Learning Objectives

- Explain how Generative AI differs from traditional predictive AI.
- Describe **tokens**, **Large Language Models (LLMs)**, and **multimodal AI** without jargon.
- Spot and reduce **hallucinations** through verification and clear prompting.

## Plain-English Concepts

### 1. Predictive AI vs Generative AI
- **Predictive (Traditional) AI:** Analyzes existing data to **classify or predict** — *"Is this email spam?"* or *"Will this student drop out?"*
- **Generative AI (GenAI):** Creates **brand-new content** — emails, summaries, essays, posters, audio scripts, slides, or code — based on patterns learned from massive training data.

### 2. How Do LLMs Actually Work? (Simple Mental Model)
A **Large Language Model (LLM)** — powering tools like Microsoft Copilot or ChatGPT — reads text broken into small chunks called **tokens** (roughly words or word pieces) and predicts **the most statistically likely next token**, over and over, very quickly.

> **Important insight:** An LLM is a *pattern predictor*, **not** a human mind and **not** a guaranteed encyclopedia. It does not "know" whether a sentence is true — only whether it *sounds right*!

### 3. Multimodal Generative AI
Modern GenAI tools aren't limited to text — **multimodal** models can work across:
- **Text → Text:** Summarizing lecture PDFs, drafting resumes.
- **Text → Image:** Creating original concept illustrations for club posters.
- **Image → Text:** Uploading a photo of a handwritten whiteboard diagram and asking for tidy bullet notes.
- **Audio / Video:** Transcribing interviews and generating voiceovers or meeting recaps.

### 4. What Is a Hallucination (And How Do You Beat It)?
A **hallucination** is when AI confidently invents a wrong statistic, non-existent book citation, or outdated law.

**3 simple habits to prevent getting burned:**
1. **Verify high-stakes facts** (dates, legal clauses, medical advice, formulas, quotes, citations).
2. **Ground it in your own source:** Paste or upload your actual document and ask AI to answer *only* from that text.
3. **Ask for uncertainty:** Add *"If you are not sure or it isn't in the text, say 'I don't know' instead of guessing."*

## Campus & Workplace Example

Divya asks an AI chatbot to recommend *"5 academic books on Tamil Nadu rural economics with ISBNs."* The output looks impressively polished — complete with authors and ISBNs — yet when she checks her college library catalog, **two of the books don't exist**! Because she verified the citations before putting them in her bibliography, she avoids submitting hallucinated references.

## Terms to Know

| Term | Meaning |
|---|---|
| Generative AI | AI that creates new content (text, images, audio, video, code) |
| LLM | Large Language Model — trained on vast text to generate human-like responses |
| Token | Small piece of text (word, sub-word, or punctuation) processed by an LLM |
| Hallucination | Confident, realistic-sounding, but factually false AI output |
| Grounding | Tying AI answers to verified documents or live web sources |

## Key Takeaways

- GenAI **creates new drafts** by predicting likely next tokens — amazing for first drafts, risky as an unverified authority.
- **Confidence ≠ Accuracy**: verify quotes, numbers, laws, and citations every single time.
- Paste your own source text whenever accuracy matters (**grounding**).
