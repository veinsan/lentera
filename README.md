# Lentera

A web application that turns DSCO 2026 week 4 at-risk predictions into actionable intervention plans for student success advisors, course coordinators, and academic leaders.

## Problem Solved

At the week 4 cutoff, an institution may know which students a model flags as at-risk, but not whom to contact first with limited advisor hours, what each student needs, or which courses need structural adjustments. Lentera ranks students by calibrated risk probability, groups them into intervention archetypes, explains each prediction with actionable signals, allocates outreach within advisor capacity, and highlights modules where week 4 data cannot reliably separate at-risk students.

## Key Features

- Explore the cohort in an interactive 3D star-atlas dashboard (`X-Ray kohort`) showing risk tiers, archetypes, follow-up progress, campus rules and pilot scope, and module-by-presentation risk breakdowns.
- Upload a week 4 cohort CSV and review an automated data quality and repair report before scoring.
- Plan outreach for a given number of advisors and hours (`Rencana intervensi`), with expected at-risk reach, cost scenarios, marginal advisor impact, and per-advisor allocation boards.
- Work through a prioritized, filterable list of flagged students (`Daftar prioritas`) scoped by role and module, with CSV export and command-palette lookup (`Ctrl/Cmd+K`).
- Open a student profile with actionable TreeSHAP reason codes, a what-if lever simulator, counterfactual targets, weekly interaction charts, and Indonesian outreach message templates.
- Log advisor interventions and follow-up outcomes directly on student profiles.
- Inspect course design insights (`Insight course`) per module, including risk heatmaps, weekly interaction trends, and rule-based recommendations.
- Monitor model performance (`Model & monitoring`) across the model card, fairness breakdown, feature and probability drift (PSI), API health, and DSCO test cohort outcomes.
- Upload end-of-semester final outcomes to estimate the observational impact of advisor contacts and verify model accuracy against real results.
- Switch between role-based portals (`koordinator`, `konselor`, `admin`) protected by Supabase Row Level Security, with an in-app usage guide (`Panduan pemakaian`).

## Screenshot or Demo

Live demo: **https://lentera-khaki.vercel.app**

Open the sign-in page and pick a demo role—no password is required:

- **Koordinator** (`/demo/koordinator`): sees all modules, cohort dashboard, and capacity planning.
- **Konselor** (`/demo/konselor`): sees modules `M03` and `M06` only, enforced by Row Level Security.
- **Admin** (`/demo/admin`): sees everything, including API monitoring and health.

Static screenshots are not committed in this repository; the live demo showcases the full interface.

## Tech Stack and Rationale

- **Next.js 16 (App Router, React 19, TypeScript) & Tailwind CSS 4** for the dashboard frontend (`web/`), paired with HeroUI 3, Recharts, Motion, and React Three Fiber for charts and the 3D cohort sky; hosted on Vercel.
- **FastAPI (Python 3.13)** for the model-serving API (`api/`), ensuring inference runs with the exact same Python preprocessing pipeline and library versions as the DSCO model; built via GitHub Actions and hosted on Azure Container Apps from `ghcr.io`.
- **LightGBM + Denoising-Autoencoder MLP (NumPy)** for the DSCO final ensemble model (5-fold CV F1 `0.7758`; Kaggle F1 `0.80150` public, `0.79363` private) and LightGBM TreeSHAP explanations. Running the DAE-MLP half in NumPy keeps PyTorch out of the production container image (PyTorch is used for offline training only).
- **Supabase (PostgreSQL, Auth, Row Level Security, Storage)** for ES256 JWT authentication, module-scoped Row Level Security across roles, persistent cohorts/predictions/interventions/plans, and uploaded CSV storage.
- **pnpm & uv** for deterministic, lockfile-pinned dependency management in `web/` and `api/`.

## Installation and Setup

### Prerequisites

- Node.js and `pnpm` (12.18)
- Python 3.13 and `uv`
- A Supabase project
- Optional (only for offline retraining or rebuilding artifacts): `train.csv`, `test.csv`, and `sample_submission.csv` placed in `data/` (not committed)

### 1. Configure Environment Variables

From the repository root, copy both environment templates and fill in your values. Never commit `.env` or `.env.local`.

```bash
cp api/.env.example api/.env
cp web/.env.example web/.env.local
```

### 2. Set Up Supabase and Seed Demo Users

1. Run the SQL migrations in `supabase/migrations/` in order (`0001_init.sql`, `0002_harden_policies.sql`, `0003_outcome_report.sql`) in the Supabase SQL Editor.
2. Turn off public new user sign-ups in Supabase Authentication settings.
3. From `api/`, install dependencies and create the demo accounts:

```bash
cd api
uv sync
uv run --env-file .env python scripts/seed_demo_users.py
```

### 3. Run the API Locally

From `api/`:

```bash
uv run --env-file .env python -m uvicorn app.main:app --reload
```

- Local API URL: `http://127.0.0.1:8000`
- Interactive docs: `http://localhost:8000/docs` (hidden in production)
- Run API tests:

```bash
uv run python -m pytest
```

### 4. Run the Web App Locally

From `web/`:

```bash
cd web
pnpm install
pnpm dev
```

- Local web URL: `http://localhost:3000`

### Optional: Retraining and Rebuilding Model Artifacts

Prebuilt artifacts are already committed in `api/artifacts/`. To retrain or regenerate them locally from `api/` (after placing competition CSV files in `data/`):

```bash
# Retrain LightGBM + DAE-MLP (~2 hours on CPU) and finalize threshold
uv run --frozen --with torch==2.15.0 python scripts/train.py
uv run --frozen python scripts/train.py --finalize

# Verify parity with the DSCO workspace
uv run python scripts/parity_check.py <path-to-dsco-workspace>

# Rebuild schema, model card, course insights, and landing metrics
uv run python scripts/build_input_schema.py
uv run python scripts/build_model_card.py <path-to-dsco-workspace>
uv run python scripts/build_insights.py <path-to-dsco-workspace>
uv run python scripts/build_landing.py
```

## Deployment

Secrets live in Azure Container Apps and Vercel settings—never in the repository.

### API (Azure Container Apps)

1. Push to `main`. The GitHub Actions workflow (`.github/workflows/api.yml`) runs `pytest`, builds `api/Dockerfile`, smoke-tests `GET /health`, and pushes `ghcr.io/veinsan/lentera-api` tagged with the commit SHA and `latest`.
2. Create a GitHub classic token with only the `read:packages` scope so Container Apps can pull the private image.
3. After `az login`, run `bash infra/azure-setup.sh` to provision the resource group, Container Apps environment (`malaysiawest`, 1 vCPU, 2 GiB, scale 0 to 1), and GitHub Actions OIDC credentials.
4. Add the five printed repository variables (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_RESOURCE_GROUP`, `AZURE_CONTAINERAPP`). Subsequent pushes to `main` touching `api/` deploy automatically and verify `/health`.

### Web (Vercel)

1. Import `veinsan/lentera` in Vercel with the root directory set to `web`.
2. Configure `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `DEMO_PASSWORD`, `API_URL`, and `NEXT_PUBLIC_API_URL`.
3. Allow the deployed Vercel origin on the API:

```bash
az containerapp update -n lentera-api -g lentera-rg --set-env-vars CORS_ORIGINS=https://<vercel-domain>
```

Before a live demo, you can avoid scale-to-zero cold starts with `--min-replicas 1` and return it to `0` afterwards.
