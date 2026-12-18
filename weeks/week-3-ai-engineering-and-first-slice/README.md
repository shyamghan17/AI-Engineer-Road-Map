# Week 3 — AI-assisted engineering and the first slice

**Days 9–12 · 16 hours · Modules 6 and 7**

Learners learn to build with AI tools without losing control of the code, and use that skill
straight away on their approved project. By the end of the week, the first thin vertical slice
works end to end.

## Sessions

| Day | Hours | Focus | Module |
|---|---|---|---|
| 9 | 4 | **AI engineering workflow.** Prompting for software tasks, giving the tool repository context and constraints, breaking work into tasks, generating code within limits. Learners write their implementation plan. | 6 (4 h) |
| 10 | 4 | **AI for quality.** Debugging from logs, refactoring, test generation and review, security review, documentation, large-codebase context. Then project scaffolding and coding standards. | 6 (2 h), 7 (2 h) |
| 11 | 4 | **First vertical slice.** One user story working through every layer: UI or client, API, database. | 7 (4 h) |
| 12 | 4 | **Core feature I.** Build the first Must feature on top of the slice. | 7 (4 h) |

## Course content

**Module 6 — AI-assisted engineering methods (remaining 6 of 8 h)**
- Prompt engineering for software tasks
- Repository-aware context and constraints
- Task breakdown and implementation planning
- Code generation with constraints
- Debugging from logs and evidence
- Refactoring and maintainability review
- Test generation and review
- Security-focused review
- Managing context in a large codebase
- Generating documentation and checking it

**Module 7 — Project implementation (first 10 of 30 h)**
- Project scaffolding, coding standards and planning vertical slices
- Frontend, web or mobile development, where relevant
- Backend and API development, where relevant
- Database schema, migrations and data access
- Git branches, commits and reviews

**What AI may do, and what the learner must do**

| Area | AI may | The learner must |
|---|---|---|
| Implementation | Generate or change code within the repository's rules | Read every change, run it, and keep the design intact |
| Debugging | Read logs and suggest causes and fixes | Reproduce the bug and confirm the real cause |
| Testing | Suggest and write test cases | Choose tests by risk and check the results |
| Security review | Point out validation, access, secret and dependency issues | Confirm the real risk and fix it |
| Documentation | Draft setup, API and architecture docs | Make sure the docs match what was built |

**Responsible AI rules**
- Inspect and verify AI output before you accept it.
- Check important facts and assumptions against real evidence or the running system.
- You are accountable for every line of code, test and document you submit.
- Never put confidential, personal or regulated data into an AI service without permission.
- Never commit secrets, API keys or passwords.
- Record significant AI help in [ai-usage-log.md](ai-usage-log.md). You may be asked about it in the viva.

## Trainer tasks

**Before the week**
- [ ] Prepare a demo repository to show the AI workflow live, including a case where the AI is wrong.
- [ ] Confirm every learner has the AI tools and accounts they need.

**During the week**
- [ ] Day 9: demo the workflow; review each implementation plan for size and order.
- [ ] Day 10: check every repository has a clear structure, a README and no secrets.
- [ ] Day 11: walk round; make sure each learner builds one thin slice through all layers, not one layer at a time.
- [ ] Day 12: code clinic; pick one AI-written change per learner and ask them to explain it.
- [ ] Update the tracker; flag anyone without a working slice by day 12.

## Learner tasks

- [ ] Day 9: write your [implementation plan](implementation-plan.md).
- [ ] Day 10: set up the project structure, coding standards and a `.gitignore` that keeps secrets out.
- [ ] Day 11: get one user story working end to end.
- [ ] Day 12: build your first Must feature; commit in small steps on branches.
- [ ] All week: log significant AI help in [ai-usage-log.md](ai-usage-log.md).
- [ ] Independent work: finish the first slice if it is not done; add its first tests.

## Evidence this week

| Evidence | Template |
|---|---|
| Implementation plan | [implementation-plan.md](implementation-plan.md) |
| AI usage log (kept until week 6) | [ai-usage-log.md](ai-usage-log.md) |
| Repository with the first vertical slice | — |

## Tier C projects (proposed addition)

Learn to call the model API, validate structured output against a schema, count tokens and
cost, and keep prompts in versioned files. Build retrieval first, and measure whether it finds
the right documents before you add answer generation.
