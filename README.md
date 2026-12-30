# Gadkille Sanvardhan Pratishthan

Full-stack web platform for **Gadkille Sanvardhan Pratishthan** — showcasing forts, conservation projects, events, news, galleries, volunteer & event registrations, donations, contact forms, and certificate verification.

> **Note:** This replaces the earlier Phase 1 (Spring Boot) README located inside `gadkille-project/`. The current stack is **React + Vite + TypeScript** with a **FastAPI + Supabase** backend.

## Tech Stack

- **Frontend (`gadkille-project/gadkille-vite/`):** React 19, TypeScript, Vite 6, Tailwind CSS v4, React Router v7, MapLibre GL, Lucide Icons, Supabase JS
- **Backend (`gadkille-project/fastapi-backend/`):** FastAPI, Uvicorn, Pydantic v2, Supabase Python SDK
- **Database & Storage:** Supabase (PostgreSQL + Storage) — schemas in `gadkille-project/supabase.sql` & `gadkille-project/supabase_migration.sql`

## Project Structure

```text
├── gadkille-project/
│   ├── fastapi-backend/        # FastAPI REST API + Supabase SDK integration
│   │   ├── main.py             # API routes
│   │   ├── models.py           # Pydantic schemas
│   │   ├── config.py           # Environment configuration
│   │   ├── database.py         # Supabase client setup
│   │   ├── requirements.txt
│   │   └── .env.example
│   ├── gadkille-vite/          # React 19 + Vite + TypeScript frontend
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── context/
│   │   │   ├── lib/
│   │   │   └── pages/
│   │   └── package.json
│   ├── supabase.sql            # Base database schema
│   └── supabase_migration.sql  # Schema migrations
└── README.md
```

## Quick Start

### 1. Database (Supabase)
Run `gadkille-project/supabase.sql` (and then `gadkille-project/supabase_migration.sql`) in your Supabase project's SQL Editor.

### 2. Backend (`fastapi-backend/`)

```bash
cd gadkille-project/fastapi-backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # Fill in your Supabase credentials
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Required environment variables (see `.env.example` & `config.py`):

```env
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_KEY=your-supabase-service-or-anon-key
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@db.YOUR_PROJECT_REF.supabase.co:5432/postgres?sslmode=require
ADMIN_USERNAME=your-admin-username
ADMIN_PASSWORD=your-strong-admin-password
CORS_ALLOWED_ORIGIN=http://localhost:3000
```

Interactive API docs: `http://127.0.0.1:8000/docs`

### 3. Frontend (`gadkille-vite/`)

```bash
cd gadkille-project/gadkille-vite
npm install
npm run dev
```

Runs at `http://localhost:3000`.

## API Overview

| Domain | Endpoints |
| :--- | :--- |
| **System & Storage** | `GET /`, `GET /api/health`, `POST /api/upload` |
| **Admin** | `POST /api/admin/login`, `GET /api/admin/stats`, `POST /api/admin/seed` |
| **Settings** | `GET /api/settings`, `PUT /api/settings` |
| **Forts** | `GET /api/forts`, `GET /api/forts/{fort_id}`, `POST /api/forts`, `DELETE /api/forts/{fort_id}` |
| **Events** | `GET /api/events`, `POST /api/events`, `PUT /api/events/{event_id}`, `DELETE /api/events/{event_id}`, `POST /api/events/register`, `GET /api/events/registrations` |
| **Projects** | `GET /api/projects`, `POST /api/projects`, `PUT /api/projects/{project_id}`, `DELETE /api/projects/{project_id}` |
| **News & Gallery** | `GET/POST/DELETE /api/news`, `GET/POST/DELETE /api/gallery` |
| **Volunteers** | `POST /api/volunteers`, `GET /api/volunteers`, `DELETE /api/volunteers/{vol_id}` |
| **Contacts & Donations** | `POST /api/contact`, `GET /api/contacts`, `DELETE /api/contacts/{contact_id}`, `POST /api/donations`, `GET /api/donations`, `DELETE /api/donations/{donation_id}` |
| **Certificates** | `GET /api/certificates`, `POST /api/certificates`, `GET /api/certificates/{cert_query}`, `DELETE /api/certificates/{cert_id}` |
