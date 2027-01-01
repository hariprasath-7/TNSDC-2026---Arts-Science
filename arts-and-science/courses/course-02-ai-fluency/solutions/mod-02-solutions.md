# Solutions — Module 2: Explore Generative AI

Back to practice: [`../practice/mod-02-practice.md`](../practice/mod-02-practice.md)

## Part A — MCQ Answer Key

| # | Answer | Explanation |
|---|---|---|
| 1 | **A** | Generative AI synthesizes *new* content; predictive AI classifies, scores, or forecasts. |
| 2 | **B** | LLMs work with tokens and predict statistically likely next tokens — they are pattern predictors, not infallible fact databases. |
| 3 | **B** | Hallucinations sound smooth and authoritative while inventing false facts, dates, or citations. |
| 4 | **B** | Grounding responses in the actual source text and inviting `"I don't know"` dramatically lowers fabricated answers. |
| 5 | **A** | Combining image input with text output demonstrates **multimodal** AI capability. |

## Part B — Model Scenario Solution

1. **Why it's risky:** LLMs frequently blend real legal words with **invented case names, wrong years, or fake page/volume numbers**. Submitting fabricated citations harms credibility and academic integrity.
2. **Two verification steps:**
   - Look up each exact case title on an official court database (e.g., Supreme Court / High Court portals or trusted legal repositories like Indian Kanoon).
   - Read the actual judgment summary to verify it truly supports your argument (not just vaguely mentions the topic).
3. **Improved prompt:**
   > *"I am researching environmental conservation in India. Do not invent case citations. Instead, list key legal principles and topics I should search for on official Supreme Court / High Court databases, and mark any specific case name as `[VERIFY IN OFFICIAL DATABASE]`."*

## Part C — Lab Rubric

- Grounded summary sticks strictly to supplied lecture notes? (**Pass**)
- Out-of-scope follow-up tested honestly for hallucination vs refusal? (**Pass**)
- At least 1 real fact-check lesson recorded? (**Pass**)
