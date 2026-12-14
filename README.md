# Swift-HCM Lite

AI-assisted Human Capital Management system built with React, FastAPI, SQLAlchemy, and PostgreSQL/SQLite.

## Core Modules

- Authentication and role-based access
- Organization setup, departments, designations, and holidays
- Employee management and CSV import/export
- Attendance, geofencing, face verification, and corrections
- Leave management and balances
- Payroll, payslips, and tax calculations
- Dashboards, AI assistant, notifications, and audit logs

## Technology

- Frontend: React 19, TypeScript, Vite
- Backend: Python, FastAPI, Pydantic
- Database: SQLite for local development; PostgreSQL for production
- Deployment: Docker Compose or unified Vercel project

## Local Development

### 1. Start the backend

```powershell
python -m pip install -r backend/requirements.txt
python -m uvicorn app.main:app --app-dir backend --reload --port 8000
```

API documentation: http://localhost:8000/docs

### 2. Start the frontend

```powershell
cd frontend
npm install
npm run dev
```

Application: http://localhost:5173

## Docker

```powershell
docker compose up --build
```

Frontend: http://localhost:3000  
Backend: http://localhost:8000

<<<<<<< HEAD
## Vercel Deployment
=======
### Option C: Unified Vercel Deployment

The repository can be deployed as one Vercel project. The root `vercel.json` builds the Vite app from `frontend/`, serves it as static output, and rewrites `/api/*` requests to the FastAPI serverless entry point at `api/index.py`.

In the Vercel project settings, set `DATABASE_URL` (or a Vercel PostgreSQL `POSTGRES_URL` / `POSTGRES_PRISMA_URL`) to a managed PostgreSQL database. Set `JWT_SECRET` and any optional AI or face-verification secrets. Local relative SQLite paths fall back to `/tmp` on Vercel; serverless SQLite data is ephemeral, so PostgreSQL is recommended for persistent production data.

```powershell
vercel --prod
```

---

## Automated Backend Tests
>>>>>>> origin/main

Deploy the frontend and FastAPI backend as a single project:

```powershell
vercel --prod
```

Configure these Vercel environment variables:

- `DATABASE_URL` or `POSTGRES_URL`: managed PostgreSQL connection
- `JWT_SECRET`: secure secret of at least 32 characters
- `GEMINI_API_KEY`: optional Gemini API key
- `AI_MODEL`: optional Gemini model name
- `FACE_ENCRYPTION_KEY`: optional Fernet key for face templates

The frontend uses same-origin `/api/v1` requests. Vercel routes `/api/*` to the FastAPI serverless function in `api/index.py`.

Serverless SQLite is ephemeral and stored under `/tmp`. PostgreSQL is required for persistent production data.

## Tests

```powershell
python -m pytest backend/tests/ -v
cd frontend
npm run build
```

## Environment Configuration

Use a project-root `.env` file. Never commit secrets or database files.

Main variables:

```text
DATABASE_URL=sqlite+aiosqlite:///./swift_hcm.db
JWT_SECRET=replace-with-a-long-random-secret
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
GEMINI_API_KEY=
FACE_ENCRYPTION_KEY=
FACE_MATCH_THRESHOLD=0.65
```

## Face Verification

Local and Docker deployments support AuraFace through ONNX Runtime and OpenCV. Install the complete `backend/requirements.txt` for this feature.

The Vercel serverless configuration excludes heavy ML dependencies. Face verification returns HTTP 503 when those optional dependencies are unavailable.

## Team

- Murtaza Ali Khan: [Portfolio](https://www.murtazalikhan.com) • [GitHub](https://github.com/murtazakhanpro) • [LinkedIn](https://www.linkedin.com/in/murtazakhanpro)
- Fiza Baneen Khan: [Portfolio](https://www.fizabaneen.com) • [GitHub](https://github.com/fizabaneen) • [LinkedIn](https://www.linkedin.com/in/fizabaneen)
