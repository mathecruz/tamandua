<p align="center">
  <img src="docs/assets/tama.svg" alt="Tamá, the Tamandua mascot" width="240">
</p>

# Tamandua

Reference architecture for agentic triage of GitHub issues and pull requests, built with
Java, Quarkus and Quarkus Flow.

> Personal learning project. Not an official Quarkus or Quarkiverse extension.

## Meet Tamá

*Tamá eats your bugs, so maintainers don't have to.*

<p align="center">
  <img src="docs/assets/tama.png" alt="Tamá, the Tamandua mascot: a blue anteater in a hoodie catching a bug with its tongue" width="240">
</p>

Tamá is a tamanduá (anteater), the project's mascot. Anteaters live on ants and termites:
they dig deep into the nest with a long tongue, eat a little and move on without destroying
it. That is the idea behind the project:

- **Eats bugs:** triage is about finding the real bugs in the noise.
- **Goes deep:** the reproduction step digs into the problem instead of guessing.
- **Selective and patient:** it proposes, it does not act alone. The maintainer decides.

## The problem

Large open source projects receive more issues and PRs than maintainers can triage. Reports
arrive incomplete, duplicated, in the wrong area and without a reproducer. The growing volume
of AI-generated issues and PRs makes it worse: they are cheap to produce, expensive to review,
often long and generic, and sometimes cite versions, APIs or stack traces that do not exist.

## The approach

The system does a first triage pass on each new issue and hands the maintainer a **ready-made
proposal**: type, area, possible duplicates, a reproduction attempt, suggested owner and a
draft reply. **Nothing is published to GitHub without human approval.**

It does not try to guess whether text was written by AI. It checks **verifiable quality**:
does the cited version exist? Does the API exist? Is there a reproducer? Does the stack trace
match the code?

Not every step needs to be an agent. The first ADR decides which steps are deterministic
code, LLM calls or agents.

## Repository layout

```
docs/
  plan.md              Specialization plan (12 weeks + months 4–12)
  adr/                 Architecture Decision Records
  assets/              Images (Tamá, the mascot)
weeks/
  01-02/
    week-01.md         Detailed plan for week 1 (Ultralearning)
    notes/             Study notes
    data/              Issue datasets used in experiments
    reference/         AI-generated reference material (read after writing your own)
```

## Status

Weeks 1–2: workflow vs. agent. Deliverable: ADR-0001.
