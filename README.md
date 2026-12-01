# 📝 CodeShare Platform

Paste code, get a link, share it. Snippets expiry themselves — no accounts required to read.

**[▶ Try it live](https://codeshares-swart.vercel.app)**

## What it is

A modern take on Pastebin, built for sharing code rather than logs. A Monaco
editor gives you real syntax highlighting for 100+ languages, and every snippet
gets a clean shareable URL with an automatic expiry so nothing outlives its purpose.

## Features

- **Monaco editor** — the same engine as VS Code, with language detection and highlighting
- **Shareable links** — one URL, no login to open
- **Auto-expiring snippets** — content is removed on a schedule you choose
- **Optional accounts** — sign in to manage your history, or stay anonymous
- **Syntax-aware rendering** — readers see highlighted code, not a wall of grey text

## Architecture

```
┌──────────────┐     HTTPS      ┌───────────────┐
│   Next.js    │ ─────────────► │   FastAPI     │
│  (Vercel)    │                │   (Render)    │
│  Monaco UI   │ ◄───────────── │  REST + auth  │
└──────────────┘                └───────┬───────┘
                                        │
                                  ┌─────▼──────┐
                                  │  Supabase  │
                                  │ PostgreSQL │
                                  └────────────┘
```

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), TailwindCSS, shadcn/ui, Monaco Editor |
| API | Python 3.12, FastAPI |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth (JWT) |
| Hosting | Vercel (frontend) · Render (backend) |

## Run it locally

**Frontend**

```bash
cd frontend
npm install
npm run dev          # http://localhost:3000
```

**Backend**

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload # http://localhost:8000/docs
```

Create `.env` files in both folders with your Supabase URL and keys.

## Project layout

```
codeshare-platform/
├── frontend/          # Next.js app — Monaco editor, snippet pages
│   ├── app/           # routes: home, snippet/[id]
│   └── components/
└── backend/           # FastAPI service
    └── app/
        ├── main.py    # app entry + routes
        ├── crud.py    # snippet reads/writes
        ├── models.py  # schemas
        ├── auth.py    # JWT verification
        └── tests/
```

## Deploying

- Frontend → Vercel (zero-config with Next.js)
- Backend → Render (see `render.yaml`) or any container host
- Database + auth → Supabase

Set the backend URL in the frontend env so the two stay linked.
