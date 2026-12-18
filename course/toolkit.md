# Technology toolkit

A menu to choose from, not a list to cover. Each project uses only what its approved
requirements need: users, architecture, data, AI needs, deployment, integrations, performance
and security. Learners justify their choices in the Architecture Pack (week 2).

Taken from the earlier course outline (see `archive/`), which the final course design does not
repeat.

| Area | Possible technologies | Typical use |
|---|---|---|
| Programming | Python, JavaScript, TypeScript | Applications, AI, backend and automation |
| Web UI | HTML/CSS, React, Next.js, Tailwind CSS, shadcn/ui | Web apps, portals, dashboards |
| Mobile | React Native + Expo (Flutter where it fits) | Cross-platform mobile apps |
| Backend / APIs | Node.js, Express.js, FastAPI | REST APIs, services, business logic |
| Relational data | PostgreSQL, SQLite | Application data and prototypes |
| Other data stores | MongoDB or specialised databases, where justified | Document-centred or special data needs |
| ORM / data access | Prisma, SQLAlchemy | Database access and migrations |
| RAG / retrieval | Embeddings, vector search, pgvector, re-ranking | Knowledge assistants, document Q&A |
| AI / LLM | Approved LLM APIs, local models where appropriate | Generation, extraction, classification |
| Automation | APIs, webhooks, workflow tools | Process automation and integrations |
| Version control | Git + GitHub | Source control, collaboration, evidence |
| API quality | OpenAPI/Swagger, Postman | API contracts and documentation |
| Testing | Pytest, Vitest/Jest, Supertest, Playwright | Unit, API and end-to-end tests |
| Containers | Docker | Repeatable environments and packaging |
| CI/CD | GitHub Actions | Automated checks and releases |
| Infrastructure | VPS or cloud hosting, Nginx, DNS, HTTPS | Public deployment |
| Monitoring | Application logs, Sentry or equivalent | Errors and runtime visibility |
| Design | Figma / FigJam | Flows, wireframes, prototypes |

## Reference architectures

Start from one of these (course design §8.2). Change it only when the approved requirements
justify it and the trainer can support the risk.

| Project type | Reference pattern |
|---|---|
| Web business system | React/Next.js + Node.js/FastAPI + PostgreSQL |
| Mobile service app | React Native/Expo + API backend + PostgreSQL |
| API / backend product | FastAPI or Node.js/Express + database + OpenAPI + auth |
| RAG / knowledge assistant | Python/FastAPI + embeddings + pgvector + LLM + grounding and evaluation |
| Automation / workflow | APIs + webhooks + workflow logic + database + optional AI |
| Analytics dashboard | Web UI + backend/API + SQL or analytics source |
| Recommendation / ML | Python/ML + data pipeline + API + app interface |
| Enterprise internal tool | Web UI + database + role-based access + integrations |
| IoT-connected system | Device/API integration + backend + data store + monitoring dashboard |
