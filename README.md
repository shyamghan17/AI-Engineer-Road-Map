# AI-Engineer-Road-Map

Course materials for **AI-Powered Software & Product Development**, a project-driven software
product engineering program by Ghanshyam Kumar Mahato.

Learners start on day 1 with the scope of a real product. They follow the whole lifecycle on
that one project: research, proposal, requirements, architecture, build, test, deploy, and a
final demo and technical defense. AI tools help at every step, and the learner checks and
answers for everything the AI produces. The problem decides the solution, and the solution
decides the technology.

## Schedule

| Item | Detail |
|---|---|
| Length | 6 weeks |
| Sessions | 4 days a week, 4 hours a day: 24 sessions, 96 guided hours |
| Course modules | 90 hours, the 10 modules of the course design, plus 2 h for Gate 3 fixes |
| Spare time | 4 hours in week 6 for rehearsal and the final demos and vivas |
| Independent project work | About 60–100 extra hours in total, about 10–17 hours a week |
| Format | Instructor-led, project-driven, individual or small team |
| Final outcome | An approved working MVP or prototype, the evidence behind it, and a live technical defense (viva) |

> **Note:** the course design document still describes 45 training days of 2 hours. This
> repository uses the 6-week schedule above. The modules, gates, assessment and evidence are
> the same.

## Weekly plan

| Week | Folder | Modules | Ends with |
|---|---|---|---|
| 1 | [week-1-product-scope-and-proposal](weeks/week-1-product-scope-and-proposal/) | 1, 2, 3, 4 (start) | **Gate 1** — problem approved; proposal presented |
| 2 | [week-2-requirements-and-architecture](weeks/week-2-requirements-and-architecture/) | 4, 5, 6 (start) | **Gate 2** — solution approved |
| 3 | [week-3-ai-engineering-and-first-slice](weeks/week-3-ai-engineering-and-first-slice/) | 6, 7 | First vertical slice working |
| 4 | [week-4-core-build](weeks/week-4-core-build/) | 7 | Integration milestone I |
| 5 | [week-5-complete-test-deploy](weeks/week-5-complete-test-deploy/) | 7, 8, 9 | Scope frozen; tested; first deployment |
| 6 | [week-6-release-and-defense](weeks/week-6-release-and-defense/) | 9, 10 | **Gate 3** — release approved; demo and viva |

Each week folder has a `README.md` with the sessions, the course content, **trainer tasks**,
**learner tasks**, the evidence due and the gate checklist. It also holds templates for the
evidence learners hand in that week.

**The rule for every week:** Understand → Inspect → Analyze → Plan → Design → Implement →
Test → Validate → Document → Report.

## Approval gates

| Gate | When | Evidence required |
|---|---|---|
| 1. Problem approval | Week 1, day 3 | Problem statement, target users, research findings, existing solutions, identified gap |
| 2. Solution approval | Week 2, day 8 | Proposal, MVP scope (Must / Should / Could / Out of scope), PRD, architecture, stack rationale, risks, timeline |
| 3. Release approval | Week 6, day 21 | Working MVP, tests, security and config evidence, deployment or package, documentation, demo readiness |

No large build starts before Gate 2. Any scope change after a gate must be written down and
agreed.

## Assessment

| Component | Weight | Week |
|---|---|---|
| Research & problem validation | 10% | 1 |
| Project proposal & approval | 10% | 1 |
| Product requirements & architecture | 15% | 2 |
| AI-assisted engineering practice | 10% | 3–6 |
| Project implementation | 35% | 3–5 |
| Testing, security & deployment | 10% | 5–6 |
| Final documentation, demo & defense | 10% | 6 |

To be certified, learners also need (recommended baselines):
- at least 60% overall and at least 50% in implementation
- every critical requirement built, or formally de-scoped
- no unresolved critical security issue
- the repository and the evidence submitted
- a live demo and a passed viva

## Evidence packs

| # | Pack | Due |
|---|---|---|
| 1 | Research Pack | Week 1 |
| 2 | Approved Proposal Pack | Week 1 (approved in week 2) |
| 3 | Product Requirements Pack | Week 2 |
| 4 | Architecture Pack | Week 2 |
| 5 | Implementation Pack | Week 5 |
| 6 | Quality Pack | Week 5 |
| 7 | Deployment & Operations Pack | Week 6 |
| 8 | Final Delivery Pack | Week 6 |

## Repository layout

```
README.md                  this overview
course/
  course-design.docx       the final course design and program specification (source of truth)
  toolkit.md               technology toolkit and reference architectures
weeks/
  week-1-…/ to week-6-…/   weekly plan, tasks and templates
business/
  README.md                fees, pilot targets and revenue (not course content)
  business-proposal.docx   the final business proposal for the pilot
archive/                   earlier drafts, kept for history only; do not teach from them
```

If anything in this repository disagrees with `course/course-design.docx`, the course design
wins, except for the schedule, which is the 6-week plan above.

## Author

Ghanshyam Kumar Mahato, [LinkedIn](https://www.linkedin.com/in/ghanshyam-kumar-mahato-64ba5254/)
