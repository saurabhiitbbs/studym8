# StudyM8 CI/CD Setup Guide

This covers the repo settings that have to be configured manually in GitHub
(they can't be expressed in workflow YAML alone).

## 1. Branch structure

Create these branches (all off `production` initially, since it's a fresh repo):

- `production` (this is your default branch)
- `preview`
- `frontend`
- `backend`

Feature branches (`feat-frontend-*`, `feat-backend-*`) are created by
developers as needed — no setup required for these.

## 2. Branch protection rules

Go to **Settings → Branches → Add rule** for each of these:

### `production`
- Require a pull request before merging
- Require approvals: **1** (manual approval, as agreed)
- Require status checks to pass before merging:
  - `Test Frontend / test`
  - `Test Backend / test`
- Do not allow force pushes
- Do not allow direct pushes (PR only)
- **Restrict who can push to matching branches**: enable this and add only
  the approved release group (see Section 2a) — this controls who can
  *merge* the PR, on top of who can *approve* it
- Restrict who can create/merge PRs targeting this branch to the same
  approved group, if you want to prevent anyone else from even opening a
  merge PR into `production`

### `preview`
- Require a pull request before merging
- Require status checks to pass before merging:
  - `Test Frontend / test`
  - `Test Backend / test`
  - `Integration Tests (PR into preview) / backend-integration`
  - `Integration Tests (PR into preview) / frontend-build-check`
- **Restrict who can push to matching branches**: enable this and add the
  same approved group as `production` — anyone can *open* a PR into
  `preview` from `frontend`/`backend`, but only the approved group can
  merge it
- No separate approval review required (tests + restricted merge rights
  are the gate here)

### `frontend` and `backend`
- Require a pull request before merging
- Require status checks to pass before merging (the relevant `Test Frontend`
  or `Test Backend` job)
- No approval required, no merge restriction — anyone on the team can open
  and merge PRs here freely, since this is the everyday working branch
- **Do not restrict pushes** — this is deliberately open so any contributor
  can create `feat-frontend-*` / `feat-backend-*` branches and merge into
  `frontend` / `backend` without waiting on anyone

### `feat-frontend-*` / `feat-backend-*`
- No branch protection needed — these are short-lived, per-developer
  branches used locally. Anyone with repo write access can create, push to,
  and delete these freely.

## 2a. Setting up the approved release group

Go to **Settings → Collaborators and teams** (or your org's **Teams** page
if this repo lives under an organization):

1. Create a team called something like `studym8-release-approvers`
2. Add only the people who should be able to merge into `preview` and
   `production` (e.g. you + a lead dev)
3. In the branch protection rules for `preview` and `production`, under
   **Restrict who can push to matching branches**, add this team
4. This means: anyone can open the PR from `frontend`/`backend` → `preview`
   or `preview` → `production`, but the **merge button stays disabled**
   for everyone outside this team, even after checks pass

This gives you exactly the split you described:
- Everyone: create `feat-*` branches, push freely, merge into
  `frontend`/`backend`
- Only approved people: merge `frontend`/`backend` → `preview`, and
  `preview` → `production`

## 3. GitHub Environments (for the production approval gate)

Go to **Settings → Environments → New environment**, name it `production`.

- Add **Required reviewers**: add yourself (and anyone else who should
  approve releases)
- This makes the `deploy-production.yml` workflow **pause and wait for
  approval** before running, as a second gate independent of the PR review

Optionally create a `preview` Environment too (no required reviewers needed,
but useful for scoping preview-only secrets like `NEON_PREVIEW_DATABASE_URL`).

## 4. Repository secrets

Go to **Settings → Secrets and variables → Actions** and add:

| Secret | Used by | Notes |
|---|---|---|
| `NEON_API_KEY` | PR integration tests | For creating/deleting temporary branches |
| `NEON_PROJECT_ID` | PR integration tests | Your Neon project ID |
| `NEON_PREVIEW_DATABASE_URL` | Staging deploy | Connection string for the persistent `preview` Neon branch |
| `NEON_PRODUCTION_DATABASE_URL` | Production deploy | Connection string for the production Neon branch |
| `VERCEL_TOKEN` | Frontend deploys | From Vercel account settings |
| `RAILWAY_TOKEN` | Backend deploys | From Railway account settings (swap for Render equivalent if you go that route) |

## 5. Neon setup

- Your main Neon project should have (at minimum) a `production` branch and
  a `preview` branch, matching the two persistent environments
- The `integration-preview-pr.yml` workflow creates **temporary** branches
  off `preview` per open PR (`preview-pr-<number>`) and deletes them when
  the PR closes or merges — no manual action needed here beyond the API key

## 6. Issue & PR templates (from Phase 0)

Add these under `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md`:

- Bug report template
- Feature request template (reference the Phase/Feature number from the
  roadmap spreadsheet, e.g. "Phase 1 - AI Tutor Phase 1")
- PR template with a checklist: which Phase/Feature this addresses, tests
  added, screenshots if UI-facing

## 7. First-time flow check

Once everything above is set up, verify end-to-end with a throwaway change:

1. Branch `feat-frontend-test` off `frontend`
2. Open PR into `frontend` → confirm only `Test Frontend` runs
3. Merge → confirm nothing deploys
4. Open PR from `frontend` into `preview` → confirm integration tests run
   and a temporary Neon branch appears in the Neon dashboard, then
   disappears after merge/close
5. Merge into `preview` → confirm staging deploy fires on both Vercel and
   Railway
6. Open PR from `preview` into `production` → confirm it requires your
   approval and won't merge until given
7. Merge → confirm the `production` Environment pauses for a second
   approval, then deploys and tags a release
