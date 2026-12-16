# ExpertOS

AI-enabled finance operations platform: businesses submit work, AI assists with structured workflows, operators verify outputs, and qualified reviewers approve regulated/high-risk work.

## Stack
- Frontend: Next.js App Router, TypeScript, Tailwind CSS
- Backend: FastAPI, SQLAlchemy 2, Pydantic, PostgreSQL
- Auth: JWT access tokens + role-based authorization (starter implementation)
- AI: OpenAI API (optional); deterministic mock mode works without a key
- Files: local development storage; replace with private object storage in production

## MVP scope
- Multi-tenant organizations and users
- Client workspaces, assignments and task lifecycle
- Document metadata and upload endpoint
- AI-assisted invoice extraction/reconciliation workflow
- Operator review and expert approval
- Audit events and dashboard metrics

This is a runnable foundation, not a production compliance certification or a substitute for professional review. Do not use real sensitive financial data until you configure production-grade secrets, storage, backups, retention, access controls and legal/compliance review.

## Run locally

### Requirements
- Python 3.11+
- Node.js 20+
- PostgreSQL 15+ (or Docker)

### 1. Backend
```bash
cd backend
cp .env.example .env
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
API docs: http://localhost:8000/docs

### 2. Frontend
In another terminal:
```bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev
```
Open http://localhost:3000

### 3. PostgreSQL with Docker (optional)
From the project root:
```bash
docker compose up -d db
```
Set `DATABASE_URL` in `backend/.env` to:
`postgresql+psycopg://expertos:expertos_dev@localhost:5432/expertos`

## Demo login
The backend seeds demo accounts on startup:
- Admin: `admin@expertos.local` / `ChangeMe123!`
- Operator: `operator@expertos.local` / `ChangeMe123!`
- Reviewer: `reviewer@expertos.local` / `ChangeMe123!`

Change these credentials immediately and disable demo seeding in any shared environment.

## AI configuration
Set `OPENAI_API_KEY` in `backend/.env` to enable model-assisted extraction. Without it, a deterministic demo extractor is used. The AI output is treated as a draft: operators must verify it against source documents and reviewers must approve any workflow configured to require review.

## Deploy
- Frontend: Vercel; set `NEXT_PUBLIC_API_URL` to the deployed API URL.
- Backend: Render, Railway, Fly.io or a managed container host; set all environment variables and run `uvicorn app.main:app --host 0.0.0.0 --port $PORT`.
- Database: managed PostgreSQL with automated backups, TLS and restricted network access.
- Files: private S3-compatible bucket; implement malware scanning, signed URLs and lifecycle/retention policies before production.
- Set a long random `SECRET_KEY`, `CORS_ORIGINS`, `DATABASE_URL`, `OPENAI_API_KEY`, and `DEMO_SEED=false`.

## Important production work before launch
1. Replace starter auth with hardened auth (refresh-token rotation, MFA, password reset, rate limiting).
2. Enforce tenant isolation in every query and add automated authorization tests.
3. Use private object storage, encryption, malware scanning and signed download URLs.
4. Add idempotency, background queues, retry policies and webhook signing.
5. Add accounting/tax rule versioning and source citations; never let an LLM invent tax treatment.
6. Add qualified professional review for regulated decisions, filings, attestations and advice.
7. Complete privacy, DPDP Act, contractual, security and jurisdiction-specific legal reviews.
8. Add monitoring, alerting, backups, disaster recovery and incident response.

## Project layout
```text
backend/
  app/
    api/             # routes
    core/            # config, auth, database
    models/          # SQLAlchemy models
    schemas/         # API schemas
    services/        # AI workflow
    main.py
  requirements.txt
frontend/
  app/               # Next.js pages
  components/
  lib/
docker-compose.yml
```

## Expanded modules in v2
- PDF text extraction, XLSX, CSV and TXT parsing.
- Image OCR integration via Tesseract (host binary required).
- Tenant-scoped knowledge sources with jurisdiction tags and source URLs.
- Grounded AI workflow that supplies retrieved knowledge excerpts and source IDs.
- Workforce Academy modules and skill assessment records.
- Operator job-card endpoint and job claiming.
- Multi-country/currency subscription records (payment provider not yet connected).
- Reviewer decision API with audit logging (from v1).
- Security hardening checklist in `backend/app/SECURITY_NOTES.md`.

### New API endpoints
- `POST /api/assignments/{id}/upload-and-extract`
- `POST /api/assignments/{id}/ai-run-grounded`
- `POST /api/knowledge` (admin/reviewer)
- `GET /api/knowledge`
- `POST /api/training/modules` (admin/reviewer)
- `GET /api/training/modules`
- `POST /api/training/assessments`
- `GET /api/workforce/job-cards`
- `POST /api/assignments/{id}/claim`
- `GET /api/workforce/skills`
- `POST /api/billing/subscribe` (records pending plan; no payment is charged)
- `GET /api/billing/subscription`

### OCR requirement
For image OCR, install Tesseract on the backend host. On macOS with Homebrew:
`brew install tesseract`
