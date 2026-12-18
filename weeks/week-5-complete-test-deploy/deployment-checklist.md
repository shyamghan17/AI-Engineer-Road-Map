# Deployment and operations checklist (Evidence Pack 7)

Learner / team:
Project:
Date:

## 1. Where it runs

- Live URL, or how to run the package:
- Hosting (VPS, cloud, other):
- Domain, DNS and HTTPS (where it applies):

## 2. Release checklist

- [ ] Environment variables documented (names only, never the values)
- [ ] Secrets stored outside the code and the repository
- [ ] Database migrations run on the deployed environment
- [ ] CI runs the tests on every push
- [ ] The deployed version matches a tagged commit
- [ ] Health check responds
- [ ] Logs and errors are visible
- [ ] Database backup taken, and restore tried once
- [ ] Rollback steps written and understood

## 3. Run instructions

Step by step, so someone else can start the system from a clean machine.

## 4. Operations evidence

| Item | Evidence or link |
|---|---|
| Health check | |
| Logs or error monitoring | |
| Backup and restore | |
| Rollback steps | |
