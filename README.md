# MiniMe Lab

MiniMe Lab is a **web-first, playful biology learning platform** for a broad audience interested in biology and reproductive health. It combines interactive science experiences with optional personal learning and tracking tools.

The project is in prototype and validation. It is educational software, not a medical service, diagnostic tool, fertility guarantee, contraception method, or substitute for professional care.

## Product direction

- **Audience:** broad and inclusive; educational material should be age-appropriate.
- **Primary platform:** responsive web.
- **Scope:** preserve and improve the existing modules rather than rebuild.
- **Design:** Playful Biology — curious, supportive, nonjudgmental, accessible.
- **Prototype cycle:** 2–31 January 2027; see [30-day execution plan](docs/PROTOTYPE_EXECUTION_PLAN_2027-01.md).

Personal reproductive-health tracking and sensitive-data features remain adult-oriented (18+) until child-safety, consent, privacy and applicable legal requirements are reviewed.

## Existing experiences

| Area | Purpose |
|---|---|
| Home | Product entry point and navigation |
| Labs | Interactive science and discovery experiences |
| Science | Biology, hormones and genetics learning |
| Period diary | Optional local cycle and symptom records |
| Pregnancy | Educational timeline and local check-ins |
| Safe sex | Sexual health, protection, consent and rights education |
| Health library | Reproductive-health topics and source links |
| Companion | Source-grounded educational question retrieval |
| Privacy / Editorial | Data handling, evidence and content policies |

Some experiences are prototypes. Their presence does not imply clinical validation or medical review.

## Architecture

- `frontend/`: Next.js 15, React 19, TypeScript and static export.
- `backend/`: Python 3.11+ / FastAPI modular monolith for educational APIs.
- `supabase/`: migration used by the separate native Android app; do not assume web tracking is synchronized to Supabase.
- `mobile/`: separate Expo / React Native Android companion. Web is the primary prototype platform; Android is maintained separately.
- `docs/`: architecture, science registry, design system, QA and execution plans.
- `scripts/`: production smoke checks and build helpers.
- `.github/workflows/`: CI, Android builds and scheduled production smoke checks.

## Run locally

Use two terminals.

### Backend

```sh
cd backend
python -m venv .venv
# Activate the virtual environment for your OS
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`. The health endpoint is `/health`; interactive API documentation is available at `/docs`.

### Web frontend

```sh
cd frontend
npm ci
# Optional: point the browser app to the local API
# Create .env.local with NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

The web app runs at `http://localhost:3000`. The backend CORS allow-list is configured with `CORS_ORIGINS`; include the frontend origin when testing locally.

The production frontend is configured for static export. Use the CI workflow to validate the export before deployment.

## Privacy and data handling

- The web period diary and pregnancy tracker use browser-local storage; browser-local data is **not encrypted**. Anyone with access to the same browser profile may be able to view it.
- Diary records are not automatically uploaded or synchronized with the API.
- Educational questions and illustrative calculations sent to backend endpoints are processed by the backend. Do not include identifying or sensitive personal health information in those requests.
- The native Android app has a separate offline-first storage design and optional explicit cloud synchronization. Its SQLCipher implementation and Supabase policies do not apply to the web app.
- Review the [Privacy page](frontend/app/privacy/page.tsx) and [Editorial policy](frontend/app/editorial/page.tsx) before changing data collection.

## Scientific and safety principles

- Clearly distinguish educational models, population statistics and individual clinical estimates.
- Every numeric result needs a source, population, denominator, units, assumptions and uncertainty.
- Never present calendar estimates as safe contraception.
- Never imply that genetics or a classroom model can predict a child's traits with certainty.
- Do not diagnose, prescribe, or claim an individualized fertility probability.
- Medical claims require credible sources and editorial review.

See [Scientific Data & UX Plan](docs/SCIENCE_DATA_AND_UX_PLAN.md) and [Production Readiness](docs/PRODUCTION_READINESS.md).

## Quality checks

Pull requests run the GitHub Actions CI workflow:

- Backend compilation, pytest and C++ math tests.
- Frontend unit tests, TypeScript checks and static build/export checks.

The scheduled production smoke test checks the live frontend and key backend endpoints. A green CI build does not by itself prove that the live deployment, privacy controls or clinical content are production-ready.

## Project links

- [GitHub repository](https://github.com/logan9e7/MiniMe-Lab)
- [30-day prototype execution plan](docs/PROTOTYPE_EXECUTION_PLAN_2027-01.md)
- [Architecture audit](docs/ARCHITECTURE_AUDIT_2026-10-29.md)
- [Science registry](docs/SCIENCE_DATA_AND_UX_PLAN.md)
- [Playful Biology design system](docs/playful-biology-design-system.md)
