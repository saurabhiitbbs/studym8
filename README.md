<a id="top"></a>

<div align="center">

# StudyM8

**An all-in-one AI Maths study assistant for school students.**

[![Frontend: Next.js](https://img.shields.io/badge/frontend-Next.js-000000?logo=next.js)](https://nextjs.org/)
[![Backend: FastAPI](https://img.shields.io/badge/backend-FastAPI-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Database: Neon Postgres](https://img.shields.io/badge/database-Neon%20Postgres-00E599)](https://neon.tech/)
[![CI: GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=github-actions)](https://github.com/features/actions)

*Maths is subject #1 of a multi-subject platform.*

</div>

---

## What is StudyM8?

StudyM8 is an AI-powered study assistant for school students. Version 1 focuses
exclusively on **Maths**, aligned to the UK curriculum and building toward GCSE.
It helps students understand topics, revise effectively, practise questions,
prepare for tests and exams, and identify what they need to work on — acting
like a personal AI tutor rather than a chatbot that just hands over answers.

Long-term, Maths is the first subject of a multi-subject platform, so the
architecture is deliberately designed not to assume Maths-only.

<details>
<summary><strong>One-sentence definition</strong></summary>

StudyM8 is an all-in-one AI Maths study assistant that understands a student's
work, identifies what they need to learn, creates a personalised plan, teaches
them, provides targeted practice, tracks their mistakes and progress, and
continuously adapts their revision to help them achieve better exam results.
</details>

---

## Core Design Principles

- **Core-first** — ship a working, accurate tutor before personalisation, memory, or tracking layers.
- **Teach, don't just answer** — guide the student (hint → show working → find the error), don't hand them the answer.
- **Accuracy and safety are day-one requirements** — show working, flag uncertainty, never facilitate cheating.
- **Cheap version first, expensive later** — build v1 before reaching for RAG/vector DBs.
- **Data-driven personalisation, not vibes** — recommendations and plans are driven by tracked student data, never hardcoded.

---

## MVP Scope

The MVP spans **Phase 0 through Phase 5**:

| Phase | Scope |
|-------|-------|
| **Phase 0** | Infra only — auth, dashboard shell, theme, CI/CD, stack decisions |
| **Phase 1** | Login/Signup, Onboarding, AI Tutor Phase 1, Upload Phase 1, Safety & Accuracy |
| **Phase 2** | Maths Topic System |
| **Phase 3** | AI Tutor Phase 2 |
| **Phase 4** | Upload Phase 2 |
| **Phase 5** | Practice Question Generator |

The MVP **explicitly excludes** mistake tracking, student profile/memory, study
planning, smart recommendations, gamification, rich tutor delivery
(voice/slides), games, podcasts, and GCSE-specific modes. These depend on data
layers that don't exist yet in the MVP.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | [Next.js](https://nextjs.org/) (React, TypeScript) |
| Backend | [Python](https://www.python.org/), [FastAPI](https://fastapi.tiangolo.com/) |
| Database | [Neon](https://neon.tech/) (serverless Postgres) |
| ORM / Migrations | SQLAlchemy + Alembic (assumed — confirm before first migration) |
| Frontend hosting | [Vercel](https://vercel.com/) (confirmed) |
| Backend hosting | TBD — separate from Vercel (e.g. Railway/Render); see `docs/CI_CD_SETUP.md` |
| CI/CD | GitHub Actions |
| Source control | GitHub, single monorepo |

---

## Repository Structure

```
studym8/
├── frontend/          → Next.js app
├── backend/           → FastAPI app
├── .github/           → CI/CD workflows, issue & PR templates
├── docs/              → project documentation & feature specs
│   ├── PROJECT.md                       → entry point — read this first
│   ├── CI_CD_SETUP.md                   → branch protection, secrets, deploy setup
│   └── features/                        → per-feature behaviour specs
│       ├── ai-tutor-phase-1.md
│       ├── ai-tutor-phase-2.md
│       ├── ai-tutor-phase-3.md
│       ├── core-academic-knowledge-base.md
│       ├── document-image-upload-phase-1.md
│       ├── document-image-upload-phase-2.md
│       ├── document-image-upload-phase-3.md
│       ├── login-signup.md
│       ├── maths-topic-system.md
│       ├── mistake-tracking-ai-tutor-integration.md
│       ├── mistake-tracking-report-only.md
│       ├── practice-question-generator.md
│       ├── safety-and-accuracy.md
│       ├── safety-and-accuracy-expanded.md
│       ├── student-full-profile-tracking.md
│       └── student-onboarding.md
├── .gitignore         → ignored files (env, deps, build output)
└── .gitleaks.toml     → secret-scan rules (runs in CI)
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+ (or the version pinned by `frontend/package.json`)
- [Python](https://www.python.org/) 3.11+ (or the version pinned by `backend/pyproject.toml`)
- [`uv`](https://docs.astral.sh/uv/) or `pip` for Python dependency management
- A [Neon](https://neon.tech/) Postgres project
- Git

### 1. Clone the repository

```bash
git clone https://github.com/saurabhiitbbs/studym8.git
cd studym8
```

### 2. Set up the backend

```bash
cd backend

# Create a virtual environment and install dependencies
uv sync
# or, if using pip:
# python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt

# Apply database migrations
alembic upgrade head

# Start the API server
uvicorn app.main:app --reload
```

### 3. Set up the frontend

```bash
cd frontend

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The frontend runs at `http://localhost:3000` and the API at
`http://localhost:8000` by default.

### 4. Configure environment variables

Copy the example env file and fill in real values:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

The backend requires a Neon Postgres connection string:

```bash
DATABASE_URL=postgresql://user:password@host/database
```

> Never commit `.env` files. Real secrets live in GitHub Actions → Secrets and
> per-environment Vercel configuration (plus the backend host once chosen).
> See `docs/CI_CD_SETUP.md`.

---

## Branching Model

This repo uses a **layered integration-branch strategy** (not simple
trunk-based development):

```
production   ← live app. Merge restricted to approved release team. Manual approval required.
    ↑ PR
preview      ← staging. Merge restricted to approved release team.
    ↑ PR
frontend     backend   ← open to all contributors, day-to-day work happens here
    ↑ PR         ↑ PR
feat-frontend-*  feat-backend-*   ← anyone creates/pushes freely, run locally
```

**Rule of thumb:** branching off `frontend` or `backend` as
`feat-frontend-<short-name>` / `feat-backend-<short-name>` and opening a PR
back into `frontend`/`backend` requires no approval. Promotion to
`preview`/`production` is handled by the release team.

Full details and permissions live in [`docs/CI_CD_SETUP.md`](docs/CI_CD_SETUP.md).

---

## CI/CD

CI/CD runs on GitHub Actions with a promotion-based release flow:

- **Feature branches → `frontend`/`backend`**: unit/type checks only.
- **`frontend`/`backend` → `preview`**: integration tests + temporary Neon branch per PR.
- **`preview` → `production`**: manual approval gate, then deploy + release tag.

Every push and PR also runs a **secret scan** (gitleaks) that fails the build
and surfaces any leaked keys/tokens/connection strings in the job summary and
as a PR comment. See `.github/workflows/secret-scan.yml` and `.gitleaks.toml`.

Deploys target Vercel (frontend) with Neon database branches per environment
(`preview` / `production`). Backend hosting is TBD — separate from Vercel
(e.g. Railway/Render). Setup instructions for branch protection, environments,
and secrets are in [`docs/CI_CD_SETUP.md`](docs/CI_CD_SETUP.md).

---

## Documentation

| Document | Purpose |
|----------|---------|
| [`docs/PROJECT.md`](docs/PROJECT.md) | Entry point — project overview, principles, roadmap. **Read this first.** |
| [`docs/CI_CD_SETUP.md`](docs/CI_CD_SETUP.md) | Branch protection, environments, secrets, Neon setup. |
| [`docs/features/`](docs/features/) | Per-feature behaviour specs (inputs, outputs, edge cases, dependencies). |

**Read the relevant feature doc fully before implementing that feature.** Many
features have multiple phases with the same name — check the phase number in
the filename (`ai-tutor-phase-1.md` vs `ai-tutor-phase-2.md`), since Phase 2
behaviour often depends on Phase 1 already existing.

---

## Roadmap

The full feature list, MVP scope, and post-MVP phase 2 plan live in
`StudyM8_Roadmap.xlsx` (three sheets: Feature-Phase Breakdown, MVP Scope, MVP
Phase 2). Post-MVP expands into student profile tracking, mistake tracking,
and a broadened Safety & Accuracy layer.

---

## Non-Negotiables

These apply across all features:

- Never state a confident Maths answer without showing working.
- Never generate content that could facilitate cheating during an actual assessment.
- Student data handling must meet data protection requirements appropriate for
  minors — don't log or expose more student data than a feature explicitly needs.
- Every AI-generated Maths question or explanation should be traceable to the
  curriculum-aligned knowledge base where one exists.

---

## Contributing

1. Read [`docs/PROJECT.md`](docs/PROJECT.md) and the relevant feature doc.
2. Branch off `frontend` or `backend` as `feat-frontend-<short-name>` /
   `feat-backend-<short-name>`.
3. Open a PR back into `frontend`/`backend` using the PR template.

See [`docs/CI_CD_SETUP.md`](docs/CI_CD_SETUP.md) for the branch protection and
release rules.

---

<p align="right"><a href="#top">↑ Back to top</a></p>
