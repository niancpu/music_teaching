# Repository Guidelines

## Project Structure & Module Organization
- `frontend/`: Next.js 16 + TypeScript app (`src/app` routes, `src/components` UI, `src/lib` API/hooks, `public/` static audio/scores).
- `backend/`: FastAPI service (`app/api/v1/endpoints` routes, `app/services` business logic, `app/schemas` contracts, `app/core` shared middleware/exceptions).
- `remotion/`: standalone Remotion video generation project (`src/compositions`, `src/components`).
- `nginx/default.conf`: reverse proxy for `/api/*` to backend and all other traffic to frontend.
- `语音模块/`: local voice-dialog experiments and scripts; keep production API integration in `backend/app/services/voice/`.

## Build, Test, and Development Commands
- Frontend dev: `cd frontend && npm ci && npm run dev` (serves on `http://localhost:3000`).
- Frontend checks/build: `npm run lint`, `npm run build`, `npm run start`.
- Backend dev: `cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload --port 8000`.
- Celery worker (async image tasks): `cd backend && celery -A app.celery_app worker --loglevel=info`.
- Full stack in containers: `docker-compose up --build` (frontend + backend + redis + worker + nginx).
- Remotion local render: `cd remotion && npm ci && npm run start` or `npm run build`.

## Coding Style & Naming Conventions
- TypeScript/React: follow ESLint (`frontend/eslint.config.mjs`) and strict TS (`frontend/tsconfig.json`).
- Python: PEP 8, 4-space indentation, type hints for public functions, module-level docstrings for entry points.
- Naming:
  - React components: `PascalCase` file names (example: `TrackCard.tsx`).
  - TS/Python helpers and services: `camelCase` (TS vars/functions), `snake_case` (Python modules/functions).
  - API endpoints live under `backend/app/api/v1/endpoints/*.py`.

## Testing Guidelines
- No standardized automated test suite is currently checked in; no `test` script is defined in package files.
- Minimum pre-PR validation:
  - `frontend`: `npm run lint` and `npm run build`.
  - `backend`: start API locally and verify `GET /api/v1/health`.
- For new tests, prefer `pytest` in `backend/tests/` and `*.test.ts(x)` naming in frontend once a runner is introduced.

## Commit & Pull Request Guidelines
- Follow observed commit style: concise summaries, often conventional prefixes (`feat:`, `docs:`, `chore:`), Chinese or English is acceptable.
- Recommended format: `type: short imperative summary` (example: `feat: add audio visualization endpoint`).
- PRs should include:
  - clear scope and risk notes,
  - linked issue/task,
  - screenshots or short recordings for UI changes,
  - API examples (request/response) for backend behavior changes.

## Security & Configuration Tips
- Keep secrets in environment variables (`AUDD_API_KEY`, `AI_API_KEY`, image provider keys, voice API keys); never commit real keys.
- Use local `.env` files and verify CORS/host settings before exposing services beyond localhost.
