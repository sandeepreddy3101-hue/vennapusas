# ConstructionOS AI

Multi-tenant construction management SaaS MVP for contractors and project owners.

## MVP capabilities
- Tenant-aware project management API
- JWT authentication and tenant-scoped authorization
- PostgreSQL persistence with SQLAlchemy and Alembic migrations
- Project creation/listing with INR and multi-currency support
- Next.js web dashboard
- AI assistant scaffold with safe, deterministic fallback responses
- React Native / Expo mobile foundation
- Docker Compose local deployment

> This is a runnable MVP foundation, not a complete enterprise construction platform. Financial approvals, contractual notices, safety determinations, and AI-generated project changes require human review.

## Quick start

Requirements: Docker Desktop / Docker Engine with Compose.

1. Copy environment defaults:
   ```bash
   cp .env.example .env
   ```
2. Start services:
   ```bash
   docker compose up --build
   ```
3. Open:
   - Web: http://localhost:3000
   - API docs: http://localhost:8000/docs
   - Health: http://localhost:8000/health

The API seeds a demo tenant and user on startup:
- Email: `admin@constructionos.local`
- Password: `ChangeMe123!`

Change the password and `JWT_SECRET` before any shared or production deployment.

## Local development without Docker

### Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
cp ../.env.example ../.env
alembic upgrade head
uvicorn app.main:app --reload
```

### Web
```bash
cd apps/web
npm install
npm run dev
```

## API overview

- `POST /api/v1/auth/login` — obtain access token
- `GET /api/v1/auth/me` — current user
- `GET /api/v1/projects` — list projects in current tenant
- `POST /api/v1/projects` — create project
- `POST /api/v1/ai/ask` — AI assistant scaffold
- `GET /health` — health check

Pass the bearer token in `Authorization: Bearer <token>`.

## Multi-tenancy and security notes

- Every project row has a `tenant_id`.
- API queries are scoped to the authenticated user's tenant.
- The MVP uses application-level tenant scoping. Before production, add PostgreSQL Row Level Security, stronger tenant isolation tests, managed secrets, MFA/SSO, rate limiting, audit retention, malware scanning, and a formal backup/restore process.
- Do not use the demo credentials or development JWT secret in production.
- CORS is restricted by `WEB_ORIGIN`; configure it to your real frontend origin.
- Store uploaded project documents in private object storage; this MVP does not expose public file uploads.

## Database migrations

```bash
cd backend
alembic upgrade head
alembic revision --autogenerate -m "describe change"
alembic upgrade head
```

## Repository map

```text
apps/web/              Next.js web application
apps/mobile/           Expo mobile foundation
backend/app/           FastAPI application
backend/alembic/       Database migrations
backend/tests/         API tests
infra/                 Deployment notes
```

## Next enterprise increments

1. Project membership and fine-grained permissions
2. WBS, activities, dependencies and Gantt scheduling
3. BOQ, measurement books and variation workflows
4. Drawings, revisions, RFIs and submittals
5. Procurement, inventory and vendor management
6. Quality inspections, NCRs, permits and safety observations
7. Cost commitments, invoices, cash flow and earned value
8. Document ingestion, OCR, RAG and evidence-grounded AI
9. Mobile offline queue and conflict resolution
10. BIM/IFC, IoT and computer vision integrations

## License
Proprietary starter project. Add your organization's legal license before distribution.
