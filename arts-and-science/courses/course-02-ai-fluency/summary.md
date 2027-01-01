# Course 2 Summary & Cheat Sheet — AI Fluency

Official Course Path: [AI Fluency — Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/ai-fluency/)

## AI Hierarchy (Module 1 & 2)

```mermaid
flowchart TD
    AI["Artificial Intelligence (AI)\nSystems mimicking intelligent tasks"]
    ML["Machine Learning (ML)\nLearns patterns from data"]
    DL["Deep Learning (DL)\nMulti-layer neural networks"]
    GEN["Generative AI (GenAI)\nCreates new text, images, audio, video\n(e.g., LLMs like GPT, Copilot)"]
    AI --> ML --> DL --> GEN
```

## Traditional Search vs AI-Assisted Search (Module 3)

| Feature | Traditional Search Engine | AI-Powered Search / Chat |
|---|---|---|
| Output | Ranked list of links to read yourself | Synthesized summary + cited links |
| Best for | Finding one official site, PDF, or login page | Comparing options, brainstorming, clarifying concepts |
| Biggest risk | Clicking spammy or outdated SEO results | **Hallucinations** (confident wrong facts) if citations aren't checked |
| Smart habit | Use `site:` & `filetype:pdf` | Click & verify the **cited source links** |

## Microsoft's 6 Responsible AI Principles (Module 4)

```mermaid
flowchart LR
    RAI["Responsible AI"]
    RAI --> F["Fairness\nTreat all people equitably"]
    RAI --> R["Reliability & Safety\nWork consistently & safely"]
    RAI --> P["Privacy & Security\nProtect sensitive data"]
    RAI --> I["Inclusiveness\nEmpower everyone"]
    RAI --> T["Transparency\nBe clear how AI is used"]
    RAI --> A["Accountability\nHumans remain responsible"]
```

## Module-at-a-Glance Comparison

| Module | Core Idea | Practical Habit |
|---|---|---|
| 1. Explore AI Basics | AI learns patterns from data; narrow AI excels at *specific* tasks | Separate hype from real capabilities |
| 2. Explore Generative AI | LLMs predict the next likely token — they don't "know" or "understand" like humans | Fact-check numbers, dates, laws, and quotes |
| 3. Internet & Beyond with AI | AI augments search via grounded web citations + multimodal inputs | Verify links directly; never paste secrets |
| 4. Responsible AI Overview | Fairness, Reliability & Safety, Privacy & Security, Inclusiveness, Transparency, Accountability | Always keep a human reviewing high-stakes decisions |
| 5. Productivity with AI Apps | Let AI do the **first draft / summary / brainstorm**; you own editing & judgment | Give clear Context + Task + Format + Constraints |
| 6. AI for All | AI breaks barriers via translation, speech-to-text, captions, and non-coding tools | Design & use AI inclusively across languages & abilities |

## Fast Exam Definitions

- **Token:** A small chunk of text (a word, part of a word, or punctuation) that a language model processes.
- **Hallucination:** When a generative AI produces a plausible-sounding but factually false statement or fake citation.
- **Grounding:** Connecting an AI response to real, up-to-date documents or web sources to reduce hallucinations.
- **Bias:** Unfair or skewed patterns learned from imbalanced or unrepresentative training data.
- **Human-in-the-loop:** Ensuring humans review, verify, and stay accountable for AI-assisted decisions.
