> **Historical MVP snapshot (October 2026).** This file is retained for its original setup notes and is not the current source of truth. See [README.md](README.md) for the current web-first product, module map, architecture and privacy boundaries. In particular, the web diary and pregnancy tracker now persist data in unencrypted browser-local storage, while the separate Android app has its own offline-first storage and optional Supabase synchronization. Do not rely on the older statements below about there being no sensitive personal-data persistence.

# MiniMe Lab MVP
Next.js + TypeScript frontend in `frontend/`, Python FastAPI in `backend/`.
## Run
```sh
cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload
cd frontend && npm install && npm run dev
```
Frontend currently runs calculations locally; backend provides equivalent educational APIs.
No database, auth, analytics, or sensitive personal data persistence.
The models are illustrations, not clinically validated individual probabilities.
Deploy frontend to a Next.js-compatible host and backend with `uvicorn app.main:app --host 0.0.0.0 --port $PORT` from the backend directory.
