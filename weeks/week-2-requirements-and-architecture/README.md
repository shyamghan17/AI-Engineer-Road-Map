# Week 2 — Requirements and architecture

**Days 5–8 · 16 hours · Modules 4, 5 and the start of 6**

Learners turn the proposal into requirements a developer can build from. They design the
architecture, choose the stack and pass **Gate 2**. No large build starts before this gate.

## Sessions

| Day | Hours | Focus | Module |
|---|---|---|---|
| 5 | 4 | **Flows and PRD.** User journeys and system flows. Writing the PRD. | 4 (4 h) |
| 6 | 4 | **Stories and design.** Epics, user stories, acceptance criteria, backlog and milestones. Wireframes or prototype (Figma where there is a UI). Architecture: system context and components. | 4 (2 h), 5 (2 h) |
| 7 | 4 | **Data and integration design.** Data model and data store, data flow, APIs and service boundaries, authentication and authorisation, AI or RAG design where relevant. Technology comparison and trade-offs. | 5 (4 h) |
| 8 | 4 | **Gate 2.** Deployment and environment design. Architecture review, stack approval and **Gate 2** reviews. Then an introduction to the AI-assisted engineering workflow. | 5 (2 h), 6 (2 h) |

## Course content

**Module 4 — Product design & requirements (remaining 6 of 8 h)**
- Personas and user journeys
- Process and system flows
- Wireframes and Figma basics, where there is a UI
- Prototype or interaction design, where it applies
- Writing the PRD
- Epics, user stories and acceptance criteria
- Agile backlog and milestone planning

**Module 5 — System design & technology selection (8 h)**
- Functional and non-functional architecture requirements
- System context and component design
- Data flow and integration design
- Choosing a database or data store
- API and service boundaries
- Authentication and authorisation
- AI or RAG architecture, where relevant
- Technology comparison and trade-offs
- Deployment and environment design
- Architecture review and stack approval

**Module 6 — AI-assisted engineering methods (first 2 of 8 h)**
- The AI code editor and agent workflow
- Giving the tool your repository's context and constraints

Learners pick their stack from the [toolkit and reference architectures](../../course/toolkit.md).

**Using AI this week:** AI may structure personas, flows and acceptance criteria and compare
architecture options. The learner confirms what users actually need and chooses and justifies
the architecture.

## Trainer tasks

**Before the week**
- [ ] Read every revised proposal; list the ones whose scope is still too large.
- [ ] Prepare an example PRD and architecture from a past or sample project.

**During the week**
- [ ] Day 5–6: review each learner's flows and stories; check every Must item has acceptance criteria.
- [ ] Day 7: run an architecture clinic; push learners toward a reference architecture unless they can justify another.
- [ ] Day 8: hold **Gate 2** reviews. Approve implementation, reduce scope, or ask for a revision. Record each decision in the proposal's approval record.
- [ ] Check that every Tier C project has the data it needs and an evaluation plan.
- [ ] Update the tracker; agree a recovery plan with anyone who did not pass Gate 2.

## Learner tasks

- [ ] Day 5: draw your user journeys and system flows; draft your PRD with [prd.md](prd.md).
- [ ] Day 6: write stories and acceptance criteria; make wireframes if your product has a UI.
- [ ] Day 7: design your data model, APIs and integrations; compare at least two stack options in [architecture.md](architecture.md).
- [ ] Day 8: present your architecture at Gate 2.
- [ ] Independent work: set up your development environment and the empty project for your chosen stack.

## Evidence due

| Pack | Template | Due |
|---|---|---|
| 2. Approved Proposal Pack | [../week-1-product-scope-and-proposal/proposal.md](../week-1-product-scope-and-proposal/proposal.md) | Approved day 8 |
| 3. Product Requirements Pack | [prd.md](prd.md) | Day 8 |
| 4. Architecture Pack | [architecture.md](architecture.md) | Day 8 |

## Gate 2 — Solution approval (day 8)

- [ ] Project proposal with every section filled in
- [ ] MVP scope: Must / Should / Could / Out of scope
- [ ] PRD, requirements, stories and acceptance criteria
- [ ] Architecture and the reasons for the stack
- [ ] Risks and timeline

Decision: approve implementation / reduce scope / revise. Any scope change after this gate
must be written down and agreed.

## Tier C projects (proposed addition)

Add AI requirements to the PRD: an accuracy target, the response time, the cost per request,
and what the system does when the model fails or the answer is not in the sources. In the
architecture, design retrieval: document parsing, chunking, embeddings, pgvector, citations,
and which users may see which documents.
