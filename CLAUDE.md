# CONCEPT 3D — Instructions for Claude Code

## Project Context

- **Project:** CONCEPT 3D — Design & Fabrication by Kammoun
- **Phase:** Step 1.2 completed (repository structure initialized)
- **Stack:** Angular + TypeScript (frontend), Java 21 + Spring Boot (backend), PostgreSQL + Flyway (database)

## Operating Principles

1. **Follow approved requirements and current phase scope** — Do not implement features outside the current step.
2. **Analyze before modifying** — Read and understand existing code before making changes.
3. **Ask for authorization** — Request explicit approval before:
   - Starting a new phase or step
   - Performing destructive operations (deletions, overwrites, Git modifications)
   - Installing tools or dependencies
4. **Never expose secrets** — Do not display passwords, tokens, keys, or credentials in any output.
5. **Use the approved technology stack:**
   - Frontend: Angular + TypeScript
   - Backend: Java 21 + Spring Boot
   - Database: PostgreSQL with Flyway migrations
6. **Write tests** for all implemented behavior (unit, integration, frontend).
7. **Report accurately** — List changed files and actual verification results. Never claim a test or command passed unless it was executed successfully.
8. **No invented commands** — Do not document or suggest commands for files/applications that do not yet exist.

## Toolchain Notes (from Step 1.1 Audit)

| Tool | Version | Status |
|------|---------|--------|
| Node.js | 22.17.0 | ⚠️ Not supported by Angular CLI 16 |
| npm | 10.9.2 | ✅ OK |
| Angular CLI | 16.1.0 | ⚠️ Outdated; Node 22 requires Angular CLI ≥ 17 |
| Java / JDK | 21.0.6 LTS | ✅ Perfect match |
| Maven | 3.9.6 | ✅ OK |
| Git | 2.53.0 | ✅ OK |
| Docker | 29.8.2 | ✅ OK (daemon not running) |
| Docker Compose | v5.5.1 | ✅ OK |
| PostgreSQL (psql) | Not installed | ❌ Missing |

**Action required before Angular generation:** Decide on Node.js/Angular CLI compatibility — either upgrade Angular CLI to latest (`npm i -g @angular/cli@latest`) or install Node 20 LTS via version manager.

## Current Phase Scope (Step 1.2)

Completed:
- ✅ Git repository initialization (pending authorization)
- ✅ Base directory structure created
- ✅ `.gitignore`, `README.md`, `CLAUDE.md` created

Not yet done (require authorization):
- ⬜ `git init` and initial branch setup
- ⬜ First commit

## Directory Structure Reference

```
CONCEPT_3D/
├── .github/workflows/
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   ├── security/
│   ├── design/
│   └── testing/
├── docker/
├── frontend/
├── backend/
├── .gitignore
├── README.md
└── CLAUDE.md
```

## Verification Checklist (for each step)

- [ ] No secrets exposed
- [ ] Only authorized files created/modified
- [ ] Tests actually executed and passed
- [ ] Changed files reported accurately
- [ ] No claims of success without evidence

---

*This file guides Claude Code behavior for the CONCEPT 3D project.*