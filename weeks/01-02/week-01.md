# Week 1: Workflow vs. agent

Method: **Ultralearning** (Scott Young). Load: 6h, following the plan's routine
(2h study, 2h implementation, 1h upstream, 1h writing), split into 6 one-hour sessions.

## Goal for the week

By the end of the week you should be able to, **without looking anything up**:

1. Explain the difference between a workflow and an agent in two sentences.
2. Name the 5 workflow patterns, with an example of each in issue triage.
3. Say when **not** to use an agent.
4. Show real data: how well a single LLM call classifies real issues.

This prepares week 2, when you write the ADR.

## How each principle shows up this week

| Principle | Application |
|---|---|
| Metalearning | Session 1: map of concepts, facts and procedures before reading anything |
| Focus | One-hour sessions without notifications; one question per session |
| Directness | Everything is applied to triaging real issues, not textbook examples |
| Drill | Session 4: classify issues by hand to isolate the hard part |
| Retrieval | Every reading ends with the text closed, writing from memory |
| Feedback | Real issue labels as the answer key; accuracy measured, not estimated |
| Retention | Review cards created this week and reviewed in the following weeks |
| Intuition | Explain each pattern with your own example, without copying the text's |
| Experimentation | A single LLM call against real history |

---

## Session 1 (1h): Metalearning and choosing the repository
*Routine block: upstream*

**Session question:** what do I need to know to decide what is an agent in triage?

1. **Learning map (20 min).** Without reading anything yet, write in `weeks/01-02/notes/week-01.md`:
   - **Concepts** (need to be understood): workflow, agent, augmented LLM, the workflow patterns, autonomy, tools.
   - **Facts** (need to be memorized): pattern names, when each one applies.
   - **Procedures** (need to be practiced): classifying a step as code, LLM call or agent; measuring the accuracy of a classification.
   - What you **already know** from the expense demo and what is new.
2. **Choosing the repository (30 min).** Compare two candidates, for example `quarkusio/quarkus` and the Quarkus Flow repository:

   ```bash
   gh issue list -R quarkusio/quarkus --state closed --limit 50 --json number,title,labels
   gh label list -R quarkusio/quarkus --limit 200
   ```

   Criteria:
   - Is there enough volume of closed issues?
   - Are the type and area labels consistent?
   - Is there a duplicate label?
   - Is there a bot that already applies labels? It becomes the baseline.
3. **Decision (10 min).** Record the chosen repository and why in three lines.

**Output:** learning map and chosen target repository.

---

## Session 2 (1h): Active reading of *Building effective agents*
*Routine block: study*

**Session question:** what are the patterns and when does each one apply?

1. **Reading (35 min).** Read the whole article. Do not take notes while reading.
   At the end of each section, stop and say the main idea out loud.
2. **Retrieval (20 min).** Close the text. Write from memory:
   - The difference between a workflow and an agent.
   - The 5 workflow patterns: what each one is and an example **in issue triage**.
   - When the text recommends **not** using an agent.
   - The principles for building agents.
3. **Check (5 min).** Open the text and mark in a different color what you forgot or got wrong.
   That is what goes into the review cards.

**Output:** one page written from memory, with the gaps marked.

---

## Session 3 (1h): Going deeper and building intuition
*Routine block: study*

**Session question:** why do agents fail and how much do they cost?

1. **Reading (30 min).** In *AI Engineering* (Chip Huyen), read the part on agents:
   planning, tools, failure modes and agent evaluation.
2. **Retrieval (15 min).** Text closed. Answer:
   - What are an agent's failure modes? Which one is scariest for issue triage?
   - Why do errors compound in tasks with many steps?
   - What changes when evaluating an agent instead of a single call?
3. **Intuition: Feynman technique (15 min).** Explain to someone outside the field why
   "give an agent access to GitHub and let it triage everything" is a bad idea. Use only simple
   words. Wherever you get stuck, go back to the text.

**Output:** answers from memory and the simple explanation.

---

## Session 4 (1h): Manual classification drill
*Routine block: implementation (part 1)*

**Session question:** where is the real difficulty in classification?

1. **Export data (10 min).** Download 20 closed, already-triaged issues:

   ```bash
   gh issue list -R <repo> --state closed --limit 20 \
     --json number,title,body,labels > weeks/01-02/data/issues-20.json
   ```

   Mix types: bugs, features, questions and, if possible, duplicates. Deliberately include
   **3 or 4 issues that look AI-generated**: long, generic texts with little concrete
   information, or with claims you can verify (does the version exist? does the API exist?).
   Mark them in the JSON (`"suspected_slop": true`) so you can analyze them separately.
2. **Drill (35 min).** Before looking at the labels, classify each issue **by hand**: type, area
   and whether it is complete. Time yourself (about 1.5 min per issue).
3. **Comparison (15 min).** Compare with the real labels. Note:
   - Your accuracy.
   - Which issues were hard and why (ambiguous text, implicit area, symptom vs. cause).
   - Which cases a simple rule would solve and which require understanding the text.
   - For the AI-looking issues: how long did it take you to find the useful information? Which
     objective signals exposed the low effort (non-existent version, invented API, no
     reproducer, share of generic text)?

**Output:** answer key in JSON and the list of hard cases. These cases become the first evals
in weeks 5–6.

---

## Session 5 (1h): LLM experiment
*Routine block: implementation (part 2)*

**Session question:** does a single LLM call solve classification?

1. **Minimal script (30 min).** A JBang script or a small Quarkus app with LangChain4j that:
   - Reads `issues-20.json`.
   - Makes **one call** per issue with structured output (`type`, `area`, `complete`).
   - Restricts the area to the list of labels that exist in the repository.
   - Records the response, tokens and latency.
2. **Run and measure (20 min).** Compare with the real labels and with your manual classification:

   | | Type accuracy | Area accuracy | Avg tokens | Avg latency |
   |---|---|---|---|---|
   | You (manual) | | | — | ~1.5 min |
   | Single LLM call | | | | |
   | Rule-based bot (if any) | | | — | |

3. **Reflection (10 min).** Answer:
   - Where did the LLM get it wrong? In the same hard cases as you?
   - For the AI-looking issues, was the LLM convinced by well-written text, or did it flag as
     incomplete what was actually incomplete?
   - Would any error be fixed with more steps (more context, search, tools)?
     That is **evidence** for or against an agent at this step.

**Output:** filled table and a three-line conclusion. Do not optimize the prompt; the goal is to have a starting point.

---

## Session 6 (1h): Writing and retention
*Routine block: writing*

**Session question:** what did I learn and how do I make sure I remember it?

1. **Draft classification of the steps (25 min).** Still **without** writing the ADR, list the
   triage steps and, for each one, your guess (code, LLM call or agent) and the evidence from
   this week that supports it. This list is the raw material for the week 2 ADR.
2. **Review cards (15 min).** Create 10 to 15 cards (Anki or paper) from the gaps marked in
   sessions 2 and 3. Examples:
   - "What is the difference between routing and orchestrator-workers?"
   - "When does evaluator-optimizer make sense?"
   - "Name 3 signs that a step should **not** be an agent."
   - "New case: issue asking for Kotlin support. Code, LLM or agent?"
3. **Share (20 min).** Write a short post with the experiment result:
   "I classified 20 real Quarkus issues with an LLM: X% accuracy, and the errors were in...".
   Publishing is optional; writing is mandatory.

**Output:** list of steps with guesses, review cards and draft post.

---

## Feedback and review

- **During the week:** real labels are the objective feedback. Always use them before
  forming an opinion.
- **End of the week:** show the session 5 table and the list of steps to someone (a colleague,
  the Quarkus community) **before** writing the ADR.
- **In the following weeks (retention):** 5 minutes at the start of each week reviewing the
  cards and classifying a new case from memory.

## End-of-week checklist

- [ ] Learning map written
- [ ] Target repository chosen and justified
- [ ] Retrieval page for *Building effective agents*, with gaps marked
- [ ] Answers from memory about agent failure modes
- [ ] 20 issues exported and classified by hand, including 3–4 AI-looking ones
- [ ] Single LLM call experiment with the table filled in
- [ ] List of steps with guesses and evidence
- [ ] 10 to 15 review cards
- [ ] Draft post

## Self-assessment (answer from memory at the end of the week)

1. In two sentences: what distinguishes a workflow from an agent?
2. What are the 5 workflow patterns? Give an example of each in triage.
3. Which triage step is most likely to need an agent, and why?
4. What was the accuracy of the single LLM call? Did it beat the rule-based bot?
5. What is the biggest security risk of reading issues with an LLM?

If you miss two or more, review sessions 2 and 3 before starting week 2.
