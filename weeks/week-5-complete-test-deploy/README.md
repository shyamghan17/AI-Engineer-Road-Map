# Week 5 — Complete, test and deploy

**Days 17–20 · 16 hours · Modules 7, 8 and 9**

Learners finish the build and freeze the scope on day 17. They then prove the critical flows
work, deal with the major security risks, and get a first deployment running.

## Sessions

| Day | Hours | Focus | Module |
|---|---|---|---|
| 17 | 4 | **Complete and freeze.** Finish the core features, fix defects, performance and reliability fixes. **Integration milestone II and release-scope freeze.** | 7 (4 h) |
| 18 | 4 | **Testing.** Risk-based test strategy. Unit, API and integration tests. End-to-end or workflow tests. Acceptance tests against the approved requirements. | 8 (4 h) |
| 19 | 4 | **Security and quality.** Input validation and error handling, checking authentication and authorisation, secrets and configuration, OWASP basics, AI or RAG quality evaluation where relevant, regression tests after AI-written changes. | 8 (4 h) |
| 20 | 4 | **Deployment.** Environment configuration, Docker, CI/CD with GitHub Actions, deploying to a VPS, cloud or other suitable host. | 9 (4 h) |

## Course content

**Module 7 — Project implementation (last 4 of 30 h)**
- System integration and fixing defects
- Performance and reliability fixes
- Milestone review and scope freeze

**Module 8 — Testing, security & quality (8 h)**
- Risk-based test strategy
- Unit tests, where they help
- API and integration tests
- End-to-end or workflow tests
- Acceptance tests against the approved requirements
- Input validation and error handling
- Checking authentication and authorisation
- Secrets and environment configuration
- OWASP security basics
- AI or RAG quality evaluation, where it applies
- Regression tests after AI-written changes

**Module 9 — Deployment, DevOps & operations (first 4 of 6 h)**
- Environment configuration
- Docker, where it fits
- CI/CD concepts and GitHub Actions
- VPS, cloud or other suitable hosting

## Trainer tasks

- [ ] Day 17: run **integration milestone II** reviews with [milestone-review.md](../week-4-core-build/milestone-review.md) and freeze each project's release scope. Record every Must item that is formally de-scoped.
- [ ] Day 18: review each test strategy; check the critical flows are covered.
- [ ] Day 19: run a security review with every learner using [quality-checklist.md](quality-checklist.md). Mark any critical issue — it blocks certification until fixed.
- [ ] Day 20: help with deployment; check secrets are kept out of the code and the CI configuration.
- [ ] Check hosting accounts and domains are ready for every learner who needs them.
- [ ] Update the tracker; list who is at risk of failing Gate 3.

## Learner tasks

- [ ] Day 17: finish the core features; agree the frozen scope with the trainer.
- [ ] Day 18: write the test strategy and the tests for your critical flows.
- [ ] Day 19: complete [quality-checklist.md](quality-checklist.md); fix what it finds.
- [ ] Day 20: deploy, or package the system so it runs with clear instructions; start [deployment-checklist.md](deployment-checklist.md).
- [ ] Independent work: fix the remaining defects and security issues; keep tests passing.

## Evidence due

| Pack | Template | Due |
|---|---|---|
| 5. Implementation Pack | Repository, working MVP, migrations and configuration, implementation notes | Day 17 |
| 6. Quality Pack | [quality-checklist.md](quality-checklist.md) | Day 19 |
| 7. Deployment & Operations Pack | [deployment-checklist.md](deployment-checklist.md) | Started day 20, finished day 21 |

## Tier C projects (proposed addition)

Build a small evaluation set from real questions. Measure whether retrieval finds the right
sources and whether answers stay faithful to them. Test for prompt injection and data leaking
between users. Log requests without personal data.
