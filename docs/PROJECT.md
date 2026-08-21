# StudyM8 — Project Overview

> This document is the entry point for anyone (human or AI coding agent)
> working on this codebase. Read this first, then refer to
> `docs/features/*.md` for the detailed behavior spec of whichever feature
> you're implementing.

## 1. What is StudyM8?

StudyM8 is an AI-powered study assistant for school students. Version 1
focuses exclusively on **Maths**, aligned to the UK curriculum and building
toward GCSE. It helps students understand topics, revise effectively,
practise questions, prepare for tests/exams, and identify what they need to
work on — acting like a personal AI tutor rather than a chatbot that just
gives answers.

**One-sentence definition:** StudyM8 is an all-in-one AI Maths study
assistant that understands a student's work, identifies what they need to
learn, creates a personalised plan, teaches them, provides targeted
practice, tracks their mistakes and progress, and continuously adapts their
revision to help them achieve better exam results.

**Long-term vision:** Maths is subject #1 of a multi-subject platform. The
architecture must not assume Maths-only.

## 2. Core Design Principles

These principles should guide every implementation decision:

- **Core-first**: get a working, accurate tutor in front of students before
  building personalisation, memory, or tracking layers on top of it.
- **Teach, don't just answer**: default behavior is to guide the student to
  the answer (hint → show working → find the error), not hand it over.
  See `docs/features/ai-tutor-phase-1.md`.
- **Accuracy and safety are day-one requirements**, not a later phase. Every
  feature that touches Maths content must show its working, flag
  uncertainty rather than guess, and never help a student cheat on an
  assessment. See `docs/features/safety-and-accuracy.md`.
- **Cheap version first, expensive version later**: several features (Mistake
  Bank, Student Profile, Smart Recommendations) have a simple v1 and a much
  heavier v2 (e.g. RAG/vector DB). Build the v1 unless a feature doc says
  otherwise — do not jump straight to the heavy version.
- **Data-driven personalisation, not vibes**: recommendations, difficulty
  adjustment, and study plans must be driven by tracked student data, never
  hardcoded or random.

## 3. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (React, TypeScript) |
| Backend | Python, FastAPI |
| Database | Neon (serverless Postgres) |
| ORM / Migrations | SQLAlchemy + Alembic (assumed — confirm before first migration) |
| Frontend hosting | Vercel (confirmed) |
| Backend hosting | TBD — separate from Vercel (e.g. Railway/Render); see `docs/CI_CD_SETUP.md` |
| Source control | GitHub, single monorepo |

**Repo layout:**
```
/frontend    → Next.js app
/backend     → FastAPI app
/.github     → CI/CD workflows
/docs        → this documentation
```

## 4. Branching Model

This repo uses a layered integration-branch strategy, **not** simple
trunk-based development. Full details and permissions live in
`docs/CI_CD_SETUP.md` — summary:

```
production   ← live app. Merge restricted to approved release team. Manual approval required.
   ↑ PR
preview      ← staging. Merge restricted to approved release team.
   ↑ PR
frontend     backend   ← open to all contributors, day-to-day work happens here
   ↑ PR         ↑ PR
feat-frontend-*  feat-backend-*   ← anyone creates/pushes freely, run locally
```

**Rule of thumb:** if you're implementing a feature, branch off `frontend`
or `backend` as `feat-frontend-<short-name>` / `feat-backend-<short-name>`,
PR back into `frontend`/`backend`. You do not need approval for this step.
Promotion to `preview`/`production` is handled by the release team.

## 5. Roadmap & Phases

The full feature list, MVP scope, and post-MVP phase 2 plan live in
`StudyM8_Roadmap.xlsx` (three sheets: Feature-Phase Breakdown, MVP Scope,
MVP Phase 2). Key facts to know before writing code:

- **Phase 0** is infra-only: auth, dashboard shell, theme, CI/CD, tech
  stack decisions. No product features.
- **MVP = Phase 0 through Phase 5**: Login/Signup → Onboarding + AI Tutor
  Phase 1 + Upload Phase 1 + Safety & Accuracy → Maths Topic System → AI
  Tutor Phase 2 → Upload Phase 2 → Practice Question Generator.
- **MVP explicitly excludes**: mistake tracking, student profile/memory,
  study planning, smart recommendations, gamification, rich tutor delivery
  (voice/slides), games, podcasts, GCSE-specific modes. Do not build these
  ahead of schedule even if they look easy — they depend on data layers
  that don't exist yet in the MVP.
- **Post-MVP (MVP Phase 2)**: AI Tutor Phase 3 → Upload Phase 3 → Student
  Full Profile Tracking → Mistake Tracking (report only) → Mistake
  Tracking + AI Tutor Integration → Safety & Accuracy (expanded).

Some features have multiple phases with the *same feature name* (e.g. "AI
Tutor Phase 1/2/3", "Document/Image Upload Phase 1/2/3"). Each phase has
its own doc under `docs/features/` — check the phase number in the
filename before implementing, since Phase 2 behavior often depends on
Phase 1 already existing.

## 6. Feature Documentation Index

Every feature in the roadmap has a corresponding behavior spec in
`docs/features/`. File naming: `docs/features/<feature-slug>.md`. Each doc
covers: what the feature does, exact expected behavior, inputs/outputs,
edge cases, what it depends on, and what phase it belongs to.

**Read the relevant feature doc fully before implementing that feature.**
If a feature doc references a dependency that isn't built yet, flag it
rather than stubbing around it silently.

## 7. Non-Negotiables (apply across all features)

- Never let the AI tutor state a confident Maths answer without showing
  working.
- Never generate content that could facilitate cheating during an actual
  assessment (the app must distinguish "help me learn this" from "give me
  the answer to my exam right now" contexts where relevant).
- Student data handling must follow data protection requirements
  appropriate for minors — do not log or expose more student data than a
  feature explicitly needs.
- Every AI-generated Maths question or explanation should be traceable to
  the curriculum-aligned knowledge base where one exists, not purely
  freeform generation ungrounded in the syllabus.

## 8. Where to Go Next

- Implementing a specific feature → `docs/features/<feature-slug>.md`
- Setting up or debugging CI/CD → `docs/CI_CD_SETUP.md`
- Understanding overall phasing/scope → `StudyM8_Roadmap.xlsx`
