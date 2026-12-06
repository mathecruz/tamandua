# Agentic Systems specialization plan

Matheus Cruz · updated 2026-12-05 (capstone project changed to issue and PR triage: Tamandua)

## Goal and priorities

Become a reference in reliable, durable and observable agentic systems with Java and
Quarkus, starting with Agentic.

- **First:** agentic patterns, tools, evaluation (evals), context and memory.
- **From the start, lightly:** one trace per run (from week 3), prompt injection and least privilege.
- **Later:** deeper work on observability, distributed systems, auditing and governance.

## Capstone problem

Large open source projects receive more issues than maintainers can triage. Issues arrive
incomplete, duplicated, in the wrong area and without reproduction. Maintainers spend time
investigating instead of developing, reporters wait days for a first reply and real bugs get
lost in the noise.

Overuse of AI to open issues and PRs makes all of this worse:

- **Inverted cost:** generating an issue or PR with AI takes seconds; reviewing it costs the maintainer as much time as ever, or more.
- **Text walls:** long, well-formatted, generic issues where the useful information (version, error, steps) is buried or missing.
- **Unverified claims:** invented APIs, configuration or stack traces; "fixes" that do not compile or do not touch the real cause.
- **Low-effort PRs:** cosmetic or speculative changes, inflated descriptions and authors who do not respond to review.
- **Volume:** more issues and PRs arriving, with less signal per item.

The system does not try to guess whether text was written by AI, because that kind of
detection is unreliable and penalizes legitimate AI use. The focus is **verifiable quality**:
does the cited version exist? Does the mentioned API exist? Is there a reproducer? Does the
stack trace match the code? How much of the text is concrete information? Issues and PRs that
fail these signals get an objective request for information instead of consuming
investigation time.

The solution does a first triage pass on each new issue and hands the maintainer a
**ready-made proposal**: type, area, possible duplicates, reproduction attempt, suggested
owner and draft reply. **Nothing is published to GitHub without human approval.**

The first 12 weeks cover issues only. From months 4–6, the same flow also triages **PRs**:
diff summary, whether it builds and passes tests, whether the change touches the cause of the
linked issue, and low-effort signals.

## First 12 weeks: Agentic

Months 1–3, about 6 hours per week. Each block ends with something concrete.

| Weeks | Focus | Study | Deliverable |
|---|---|---|---|
| 1–2 | Workflow vs. agent | Agentic patterns and when not to use an agent | ADR deciding, for each triage step, whether it is code, an LLM call or an agent |
| 3–4 | Tools and MCP | Contracts, model-readable errors, idempotency, permissions | Issue classifier using GitHub via MCP (read-only), with one trace per run |
| 5–6 | Evals | Outcome vs. trajectory, failure cases | 20 to 30 cases from historical, already-triaged issues and a baseline (including the rule-based bot, if one exists) |
| 7–8 | Orchestration | Sequential, parallel, loop and supervisor | Quality, cost and latency comparison between the workflow and a single agent |
| 9–10 | Context, memory and durability | Compaction, workflow state vs. conversation, checkpoints | Test that kills the process and resumes without repeating completed calls or GitHub comments and labels |
| 11–12 | Human-in-the-loop and A2A | Autonomy limits, agent-to-agent communication | Demo with maintainer approval, triage agent talking to the reproduction agent, and a short article |

Deliverables summary:

- Weeks 1–2: ADR
- Weeks 3–4: classifier with MCP
- Weeks 5–6: eval suite
- Weeks 7–8: pattern comparison
- Weeks 9–10: recovery test
- Weeks 11–12: demo and article

## Roadmap for months 4 to 12

Each phase deepens what the first 12 weeks started. Evals keep running in all of them.

| Months | Focus | Study | Apply in Quarkus Flow (triage) | Deliverable |
|---|---|---|---|---|
| 4–6 | Observability and distributed systems | OpenTelemetry, GenAI semantic conventions, idempotency, outbox/inbox, leases, backpressure | Tracing webhook → workflow → agent → LLM → GitHub; cost and token metrics per issue, latency and retries; extend the flow to PR triage (sandboxed build and tests, check against the linked issue) | Triage of an issue or PR investigable through traces and metrics |
| 7–9 | Auditing, security and governance | Agent identity, delegation, memory poisoning, tool misuse, OWASP, NIST AI RMF | Defense against prompt injection coming from issues; sandbox for the reproduction agent; least-privilege credentials; audit events separate from logs; versioned prompts, models and policies | Agent Audit Trail proposal |
| 10–12 | Reliability, advanced evals and reference | SLOs, error budgets, chaos engineering, probabilistic tests, cost limits | SLO for time to first response; cost limit per issue; GitHub API failure tests; patterns and anti-patterns | Public reference architecture and a talk or upstream contribution |

## Capstone project

**Tamandua: Quarkus Flow agentic reference architecture for triaging issues and PRs of an open source project.**
A flow that grows with each phase. Components: event intake, completeness check,
classification, duplicate detection, bug reproduction, owner suggestion, draft reply,
maintainer approval, publishing to GitHub and audit trail. From months 4–6 the PR components
come in: diff summary, sandboxed build and tests, and check against the linked issue. Not
every component needs to be an agent; the first ADR decides that, and a new ADR decides it
for the PR components.

| Capability | When it comes in | Evidence that it works |
|---|---|---|
| Evaluation | Weeks 5–6 | Accuracy against real historical labels and duplicates, with a baseline |
| Durability | Weeks 9–10 | Resume after a crash without duplicated comments or labels |
| Observability | Months 4–6 | Triage of an issue reconstructed from traces |
| Auditing and security | Months 7–9 | Every published action linked to who approved it, the policy applied and the tool used |
| Reliability | Months 10–12 | Cost limit per issue respected and controlled degradation when GitHub fails |

Open decisions:

- Target repository (issue volume, consistent labels, an existing bot to serve as baseline).
- Write environment: read from the real repository; comments and labels only on a fork or mirror.

## Books, courses and materials

| When | Material | Use |
|---|---|---|
| Weeks 1–2 | Building effective agents (Anthropic, 2024) | Concepts; some of the tools mentioned have changed |
| Weeks 1–12 | Hugging Face Agents Course | Selective, since the stack is Java |
| Weeks 1–12 | LangChain4j in Quarkus Flow | Practice; gaps become issues or PRs |
| Weeks 3–4 and 11–12 | A2A specification and MCP documentation | Check the current version before implementing |
| Weeks 5–6 | Demystifying evals for AI agents | Eval design |
| Months 1–3 | AI Engineering, Chip Huyen | Main book for the phase |
| Months 4–6 | Designing Data-Intensive Applications; Observability Engineering; OpenTelemetry | Fundamentals and tracing |
| Months 7–9 | Building Secure and Reliable Systems | Security |
| Months 10–12 | SRE Book and SRE Workbook | Operations |

Optional, if time allows: Fundamentals of Software Architecture, An Illustrated Guide to AI
Agents and the DeepLearning.AI short courses.

Related prior art worth studying: [apache/magpie](https://github.com/apache/magpie), an
agent-assisted maintainership framework for Apache projects (triage, mentoring, drafting with
human review).

## Weekly routine and next step

| Activity | Hours per week |
|---|---|
| Technical study | 2 |
| Implementation or experiment | 2 |
| RFCs, documentation and upstream projects | 1 |
| Writing, talks or sharing | 1 |

If a week gets tight, keep the implementation and postpone the optional reading.

**Next step:** choose the target repository and write the first ADR. For each triage step,
decide what is deterministic code, an LLM call or an agent.
