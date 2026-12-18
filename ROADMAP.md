# AI Engineer Roadmap

The learner's path through **AI-Powered Software & Product Development**: from a real problem
to an approved, working MVP that you demonstrate and defend.

This roadmap follows the
[Final Course Design](Final_Course_Design_AI_Powered_Software_Product_Engineering.docx).
If the two ever disagree, the course design wins. Section numbers (§) refer to that document.

> **Status:** draft v0.2. The core path (Stages 0–6) restates the course design. The
> [AI engineering track](#ai-engineering-track-tier-c-projects) and
> [After the course](#after-the-course) are proposed additions, not yet part of the course.

## The path at a glance

| Stage | Days | Hours | Modules | Ends with |
|---|---|---|---|---|
| 0. Before you start | — | 15–25 (if needed) | Foundation module | Ready for the main program |
| 1. Find the problem | 1–5 | 10 | 1, 2 | **Gate 1 — Problem approval** |
| 2. Propose and design | 6–15 | 20 | 3, 4, 5 | **Gate 2 — Solution approval** |
| 3. Learn to engineer with AI | 16–19 | 8 | 6 | Implementation plan |
| 4. Build the MVP | 20–34 | 30 | 7 | Release-scope freeze (day 34) |
| 5. Prove it works | 35–41 | 14 | 8, 9 | **Gate 3 — Release approval** |
| 6. Deliver and defend | 42–45 | 8 | 10 | Live demo and viva |

Guided time is 90 hours over 45 training days, about 2 hours a day (§5). Plan **60–100 more
hours** of your own project work on top. The 90 hours are not enough to build the whole
project alone.

**The rule for every stage:** Understand → Inspect → Analyze → Plan → Design → Implement →
Test → Validate → Document → Report (§2.2).

---

## Stage 0 — Before you start

**Who needs it:** beginners on the Foundation Path (§3). If you already program in one
language, go straight to Stage 1.

A separate 15–25 hour preparatory module:

- Programming basics (Python or JavaScript)
- Git and the command line
- HTTP and APIs
- Databases
- Basic web concepts

**You also need:** a laptop that runs a modern development setup (Docker if your hardware
allows it), reliable internet, and time for independent work (§3.1).

- [ ] I can write and run a small program in one language
- [ ] I can make a commit and push it to GitHub
- [ ] I can explain what an API request and response are

## Stage 1 — Find the problem (days 1–5, modules 1–2)

**Goal:** a real problem, backed by research, that is worth solving.

| Day | Focus |
|---|---|
| 1 | Course orientation; the modern software lifecycle |
| 2 | Environment, AI development tools, Git and GitHub |
| 3 | Finding problems and opportunities |
| 4 | User and domain research |
| 5 | Existing solutions, gap analysis, problem validation |

**You learn:** SDLC, product vs. project mindset, AI-assisted vs. traditional engineering,
interviews, surveys and observation, competitor analysis, stakeholder mapping, research ethics
and source quality.

**AI-assisted practice:** use AI to summarise sources and compare solutions. **You** check the
important facts and the quality of each source (§9).

**Evidence:** Pack 1 — Research Pack.

### Gate 1 — Problem approval

- [ ] Problem statement
- [ ] Target users and stakeholders
- [ ] Research findings (interviews, surveys, observation or references)
- [ ] Existing solutions and the gap they leave

Outcome: approve, revise or redirect the problem.

## Stage 2 — Propose and design (days 6–15, modules 3–5)

**Goal:** an approved proposal, requirements a developer can build from, and an approved
architecture.

| Day | Focus |
|---|---|
| 6 | Proposal structure and solution concept |
| 7 | MVP scope, feasibility, risk, presentation and approval |
| 8 | User-centred design; user and stakeholder models |
| 9 | User journeys and system flows |
| 10 | PRD, user stories and acceptance criteria |
| 11 | Wireframe, prototype or technical interaction model |
| 12 | Architecture: context, components and boundaries |
| 13 | Data model, data flow and integrations |
| 14 | Technology comparison and trade-offs |
| 15 | Architecture review and stack approval |

**You learn:**

- **Proposal (§7.1):** value proposition, MVP scope as Must / Should / Could / Out of scope,
  risks, project tier and timeline
- **Requirements:** personas, journeys, flows, wireframes (Figma where there is a UI), PRD,
  epics, stories, acceptance criteria, backlog and milestones
- **Architecture:** system context, components, data stores, API boundaries, authentication
  and authorisation, AI or RAG design where relevant, deployment, technology trade-offs

**Choose your project tier (§8.1):**

| Tier | Typical project | Suits |
|---|---|---|
| A. Standard | CRUD web or mobile workflow, simple data, few integrations | Less experienced learners |
| B. Integrated | Auth, API integrations, roles, richer data and deployment | Prepared learners or small teams |
| C. Advanced | RAG, AI/ML, IoT, complex integrations | Only when capability, data, time and mentoring allow |

Start from a reference architecture (§8.2). You may change it when your approved requirements
justify it.

**AI-assisted practice:** use AI to structure personas, flows and acceptance criteria, and to
compare architecture options. **You** confirm what users actually need, then choose and justify
the architecture.

**Evidence:** Pack 2 — Approved Proposal, Pack 3 — Product Requirements, Pack 4 — Architecture.

### Gate 2 — Solution approval

- [ ] Project proposal with all §7.1 sections
- [ ] MVP scope: Must / Should / Could / Out of scope
- [ ] PRD, requirements, stories and acceptance criteria
- [ ] Architecture and the reasons for the stack
- [ ] Risks and timeline

Outcome: approve implementation, reduce scope, or revise. **Do not start a large build
before this gate.** Any scope change after it must be written down and agreed.

## Stage 3 — Learn to engineer with AI (days 16–19, module 6)

**Goal:** use AI tools to build faster without losing control of the code.

| Day | Focus |
|---|---|
| 16 | The AI-assisted engineering workflow |
| 17 | Prompting, repository context and task breakdown |
| 18 | AI for debugging, refactoring and testing |
| 19 | AI for review, security and documentation |

**You learn:** AI code editors and agents, prompts for software tasks, giving the tool your
repository's context and constraints, breaking work into tasks, debugging from logs, test
generation and review, security review, managing context in a large codebase.

**The responsible AI rules (§16.1):**

- Inspect and verify AI output before you accept it.
- Reproduce a bug yourself before you trust a suggested fix.
- You are accountable for every line of code, test and document you submit.
- Never paste confidential, personal or regulated data into an AI service without permission.
- Never commit secrets, API keys or passwords.

**Evidence:** AI workflow exercises and your implementation plan.

## Stage 4 — Build the MVP (days 20–34, module 7)

**Goal:** the approved MVP working end to end, built in thin vertical slices.

| Days | Focus |
|---|---|
| 20 | Setup and the first vertical slice |
| 21–22 | Core features I and II |
| 23 | Data and API integration |
| 24 | UI, client or interaction layer |
| 25 | Authentication and authorisation, where relevant |
| 26 | AI, RAG or automation, where relevant |
| 27–28 | Core feature III; secondary features and workflows |
| 29 | **Integration milestone I** |
| 30–31 | Defect fixing, refactoring, core feature completion |
| 32 | **Integration milestone II** |
| 33 | Performance and reliability fixes |
| 34 | Milestone review and **release-scope freeze** |

**Working habits:** one branch per piece of work, small commits, a review at each milestone, and
a focused human review of every AI-written change.

Build the **Must** items first. Start **Should** items only while the Musts are on track.

**Evidence:** Pack 5 — Implementation (repository, working MVP, migrations and configuration,
implementation notes).

## Stage 5 — Prove it works (days 35–41, modules 8–9)

**Goal:** show that the critical flows work, the major risks are handled, and the system runs
outside your laptop.

| Day | Focus |
|---|---|
| 35 | Test strategy; unit and API tests |
| 36 | Integration, end-to-end or workflow tests |
| 37 | Security, validation and secrets review |
| 38 | Regression tests and quality fixes |
| 39 | Deployment preparation; containers and configuration |
| 40 | Hosting (VPS or cloud); DNS and HTTPS where relevant |
| 41 | Monitoring, logs, health checks, release verification |

**You learn:** risk-based testing, acceptance tests against your approved requirements,
OWASP basics, AI and RAG quality evaluation where relevant, Docker, CI/CD with GitHub Actions,
backups and rollback.

**Check against the quality standard (§15):** correctness, security, reliability,
maintainability, testing, data integrity, AI/RAG quality, deployment, observability,
documentation.

**Evidence:** Pack 6 — Quality, Pack 7 — Deployment & Operations.

### Gate 3 — Release approval

- [ ] Working MVP
- [ ] Tests for the critical flows
- [ ] Security and configuration evidence; no unresolved critical security issue
- [ ] Live deployment or a runnable package
- [ ] Documentation
- [ ] Ready to demo

Outcome: approve the final demonstration, or require fixes first.

## Stage 6 — Deliver and defend (days 42–45, module 10)

**Goal:** a complete project you can demonstrate and explain.

| Day | Focus |
|---|---|
| 42 | Final requirement check and bug fixes |
| 43 | Technical and user documentation; evidence package |
| 44 | Presentation, demo rehearsal and mock viva |
| 45 | Final demo, technical defense, assessment and retrospective |

**Prepare for the viva (§13.2).** Be ready to answer:

- Why did you choose this architecture?
- How does this endpoint or data flow work?
- Which AI suggestions did you reject, and why?
- How did you test a critical feature?
- What happens when a component fails?
- What security risk did you find, and how did you fix it?

**Evidence:** Pack 8 — Final Delivery (README, documentation, presentation, demo, defense,
retrospective).

---

## How you are assessed (§13)

| Component | Weight | Stage |
|---|---|---|
| Research & problem validation | 10% | 1 |
| Project proposal & approval | 10% | 2 |
| Product requirements & architecture | 15% | 2 |
| AI-assisted engineering practice | 10% | 3–6 |
| Project implementation | 35% | 4 |
| Testing, security & deployment | 10% | 5 |
| Final documentation, demo & defense | 10% | 6 |

**To be certified you also need** (recommended baselines): at least 60% overall, at least 50%
in implementation, every critical requirement built or formally de-scoped, no unresolved
critical security issue, the repository and evidence submitted, a live demo, and a passed viva.

---

## AI engineering track (Tier C projects)

> **Proposed — not part of the course design yet.** Extra preparation for learners whose
> approved project is a Tier C RAG or AI system. It adds detail inside the same stages; it does
> not add hours or change the gates.

| Stage | Add this |
|---|---|
| 1. Find the problem | Check that the data exists, that you may use it, and that it is good enough. No data, no Tier C. |
| 2. Propose and design | Write AI requirements: accuracy target, latency, cost per request, what to do when the model fails. Design retrieval: document parsing, chunking, embeddings, pgvector, citations. Plan who may see which documents. |
| 3. AI engineering | Calling model APIs; structured output validated with a schema; token counting and cost; prompt versioning. |
| 4. Build | Build retrieval first and measure it before adding generation. Answer only from retrieved sources, cite them, and say "I don't know" when the sources don't cover the question. Add tool calling only with limits and human approval for risky actions. |
| 5. Prove it works | Build a small evaluation set from real questions. Measure retrieval recall and answer faithfulness. Test for prompt injection and data leakage. Log requests without personal data. |
| 6. Deliver and defend | Show your evaluation scores, failure cases and the cost per request. Explain why an answer was wrong when it was. |

Reference pattern (§8.2): Python/FastAPI + embeddings + pgvector + LLM + grounding and evaluation.

## After the course

> **Proposed.** Next steps from the course's post-course pathways (§19.3), expanded for AI
> engineering.

- **Portfolio:** publish a case study, the repository and a demo video.
- **Go deeper in AI engineering:** agents and tool orchestration, the Model Context Protocol
  (MCP), evaluation at scale, fine-tuning and LoRA, serving open-weight models.
- **Other specialisms:** cloud and DevOps, security, data and ML, product engineering.
- **Rules to know:** GDPR and the EU AI Act for AI products that handle personal data.

---

## Progress checklist

- [ ] Stage 0 — Ready for the main program (if needed)
- [ ] Gate 1 — Problem approved · Pack 1
- [ ] Gate 2 — Solution approved · Packs 2, 3, 4
- [ ] Stage 3 — Implementation plan ready
- [ ] Stage 4 — Scope frozen on day 34 · Pack 5
- [ ] Gate 3 — Release approved · Packs 6, 7
- [ ] Stage 6 — Demo and viva passed · Pack 8

## Next to add

- [ ] Templates for each evidence pack
- [ ] Recommended resources for each module
- [ ] Worked example project for each tier
