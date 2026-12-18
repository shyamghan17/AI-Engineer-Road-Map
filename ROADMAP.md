# AI Engineer Roadmap

A staged path from software engineer to AI engineer: someone who builds, evaluates and
runs products on top of large language models (LLMs).

> **Status:** outline (draft v0.1). Each phase lists goals, topics, a project and an exit check.
> Resources and timings are to be filled in.

## How to use this roadmap

- Work through the phases in order. Each one builds on the last.
- A phase is done when you pass its **exit check**, not when the time runs out.
- Build the project in each phase and keep it in your portfolio.
- Mark progress in the [checklist](#progress-checklist) at the end.

| Phase | Focus | Suggested time |
|---|---|---|
| 0 | Foundations | 4–6 weeks |
| 1 | Working with LLMs | 3–4 weeks |
| 2 | Retrieval-augmented generation (RAG) | 4–5 weeks |
| 3 | Tools, workflows and agents | 3–4 weeks |
| 4 | Evaluation and quality | 3 weeks |
| 5 | Production: deploy, observe, secure | 4–5 weeks |
| 6 | Specialise | ongoing |

---

## Phase 0 — Foundations

**Goal:** be fluent in the tools every later phase uses.

- Python: typing, async, packaging, virtual environments, testing with `pytest`
- Web APIs: HTTP, REST, JSON, building a service with FastAPI
- Data: SQL, PostgreSQL basics, pandas
- Git and GitHub: branches, pull requests, CI basics
- Linux shell and Docker
- Maths to read papers and docs: vectors, dot product and cosine similarity, probability basics

**Project:** a small FastAPI service with a database, tests and a Dockerfile.

**Exit check:** you can build, test and containerise an API without looking up the basics.

## Phase 1 — Working with LLMs

**Goal:** call models reliably and shape what they return.

- How LLMs work at a practical level: tokens, context window, temperature, sampling
- Using provider APIs and SDKs: messages, system prompts, streaming
- Prompt design: instructions, examples (few-shot), step-by-step reasoning
- Structured output: JSON schemas, validation with Pydantic, retries
- Cost and latency: token counting, caching, choosing a model size
- Comparing commercial APIs and open-weight models

**Project:** a command-line or web tool that extracts structured data from documents and
validates it.

**Exit check:** you can explain the cost and latency of each call and handle bad output.

## Phase 2 — Retrieval-augmented generation (RAG)

**Goal:** answer questions from your own documents, with sources.

- Embeddings: what they are, choosing a model, comparing them
- Chunking strategies and document parsing (PDF, HTML, Markdown)
- Vector search: pgvector, a dedicated vector database, hybrid search (keywords and vectors)
- Re-ranking and query rewriting
- Grounded answers and citations; saying "I don't know"
- Keeping the index fresh: updates, deletes, versions
- Access control: users see only the documents they are allowed to see

**Project:** a Q&A assistant over a document set, with citations and per-user access.

**Exit check:** you can measure retrieval quality and explain why an answer was wrong.

## Phase 3 — Tools, workflows and agents

**Goal:** let models take actions safely.

- Tool (function) calling and tool design
- Fixed workflows vs. agents: when each is the right choice
- State, memory and long-running tasks
- Orchestration frameworks and when to avoid them
- Model Context Protocol (MCP): using and writing servers
- Human approval steps for risky actions

**Project:** a workflow that uses tools to finish a multi-step task, with a human approval step.

**Exit check:** every action your system can take is limited, logged and reversible or approved.

## Phase 4 — Evaluation and quality

**Goal:** know whether your system works, and catch regressions.

- Building an evaluation set (a "golden set") from real cases
- Metrics: exact match, retrieval recall and precision, faithfulness, task success
- Model-graded evaluation and its limits
- Regression tests for prompts; versioning prompts
- Detecting and reducing hallucination
- Collecting user feedback and using it

**Project:** an evaluation suite for your Phase 2 or Phase 3 project that runs in CI.

**Exit check:** a prompt or model change cannot ship without a score you trust.

## Phase 5 — Production: deploy, observe, secure

**Goal:** run AI features that are reliable, safe and affordable.

- Deployment: containers, a cloud platform, background jobs and queues
- Observability: tracing LLM calls, logging without personal data, cost dashboards
- Reliability: timeouts, retries, fallback models, rate limits
- Security: prompt injection, data leakage, secrets, tenant isolation
- Privacy and regulation: GDPR, the EU AI Act, data retention
- Serving open-weight models: quantisation, inference servers, GPUs (overview)

**Project:** deploy one earlier project with tracing, cost limits and a security review.

**Exit check:** you can show what a request cost, how long it took and why it answered as it did.

## Phase 6 — Specialise

Pick one or two areas to go deep:

- Fine-tuning and adapters (LoRA) — when they beat prompting and RAG
- Multimodal systems: images, audio, documents
- Voice agents
- AI for a domain: education, health, finance, legal
- ML engineering foundations: training, PyTorch, classic ML
- AI product management and architecture

---

## Progress checklist

- [ ] Phase 0 — Foundations
- [ ] Phase 1 — Working with LLMs
- [ ] Phase 2 — RAG
- [ ] Phase 3 — Tools, workflows and agents
- [ ] Phase 4 — Evaluation and quality
- [ ] Phase 5 — Production
- [ ] Phase 6 — Specialisation chosen

## Next to add

- [ ] Resources for each phase (courses, docs, books)
- [ ] Project briefs with acceptance criteria
- [ ] Weekly plan for the chosen pace
