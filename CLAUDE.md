# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Music Teaching Audio Community Platform (音乐教师音频社区) - A web platform for music teachers to access teaching audio resources, view musical scores, manage orchestral track playback, and interact via AI voice dialog.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    NGINX (Port 80)                          │
│         /api/* → backend:8000  |  /* → frontend:3000       │
└──────────────────┬──────────────────┬──────────────────────┘
                   │                  │
        ┌──────────▼──────────┐  ┌────▼──────────────┐
        │  Frontend (Port 3000)│  │ Backend (Port 8000)│
        │  Next.js + React    │  │ FastAPI + Python  │
        └─────────────────────┘  └───────────────────┘
                                         │
              ┌──────────────┬───────────┼───────────┬──────────────┐
              │              │           │           │              │
      ┌───────▼──────┐ ┌────▼────┐ ┌────▼────┐ ┌───▼──────┐ ┌────▼─────┐
      │Redis + Celery│ │Remotion │ │ librosa │ │豆包 Voice│ │Task JSON │
      │(Image Tasks) │ │(Video)  │ │(Audio)  │ │(WebSocket)│ │(State)   │
      └──────────────┘ └─────────┘ └─────────┘ └──────────┘ └──────────┘
```

- **Frontend:** Next.js 16, React 19, TypeScript 5, Tailwind CSS 4
- **Backend:** FastAPI, Python 3.11, uvicorn, Celery, librosa
- **Remotion:** React-based video rendering with Three.js for 3D visualizations
- **Infrastructure:** Docker Compose, Nginx, Redis

## Build & Run Commands

### Development

```bash
# Frontend
cd frontend && npm install && npm run dev    # localhost:3000

# Backend (FastAPI)
cd backend && pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Celery Worker (required for image generation)
cd backend && celery -A app.celery_app worker --loglevel=info

# Remotion Studio (for visualization development)
cd remotion && npm install && npm run start

# Redis (required for Celery)
redis-server
```

### Production (Docker)

```bash
docker-compose up --build    # Runs all services on port 80
```

### Linting

```bash
cd frontend && npm run lint  # ESLint check
```

## Backend Structure

The backend uses a modular FastAPI architecture under `backend/app/`:

- `main.py` - FastAPI app factory with CORS and exception handlers
- `config.py` - Settings via pydantic-settings (all env vars)
- `api/v1/endpoints/` - Route handlers (health, songs, audio, chat, visualization, image_generation, ppt, dialog)
- `services/` - Business logic
- `schemas/` - Pydantic request/response models
- `tasks/` - Celery async tasks
- `core/` - Security (CORS) and exception handlers

API docs: `/api/docs` (Swagger), `/api/redoc`

### Two Async Task Systems

The backend uses two different async patterns — this is a key architectural distinction:

**Image Generation** (Celery + Redis):
- `POST /api/v1/image-generation/generate` → returns task_id
- `GET /api/v1/image-generation/status/{task_id}` → poll for results
- Max concurrent: 3 (configurable via `MAX_CONCURRENT_IMAGE_TASKS`)

**Visualization Rendering** (FastAPI BackgroundTasks + JSON file persistence):
- `POST /api/v1/visualization/render` → returns task_id
- `GET /api/v1/visualization/status/{task_id}` → check status
- `GET /api/v1/visualization/download/{task_id}` → download video
- Task state stored as JSON files in `backend/data/tasks/` (not Redis)
- Max concurrent renders: 2 (asyncio.Semaphore in `task_manager.py`)
- Status flow: pending → analyzing → rendering → completed/failed

### Audio Analysis Pipeline

`audio_analysis_service.py` uses librosa to extract per-frame audio data for Remotion:
- RMS amplitude (normalized 0-1)
- Mel-spectrogram (128 bands)
- Output: JSON with duration, fps, total_frames, and frame array
- Saved to `remotion/public/data/` for Remotion to consume

### Voice Dialog System

`dialog.py` + `services/voice/` implement AI voice conversation via 豆包 (ByteDance) Realtime API:
- `POST /api/v1/dialog/audio` - Upload WAV, get AI voice response
- `GET /api/v1/dialog/output/{filename}` - Download response PCM audio
- Uses WebSocket binary protocol with gzip compression
- Audio: Input 16kHz mono PCM, Output 24kHz mono PCM
- File storage in `voice_data/uploads/` and `voice_data/outputs/` (auto-cleanup keeps max 5 sessions)
- System role configured as "音乐老师" (music teacher)

## Visualization Workflow

1. Frontend submits render request → `POST /api/v1/visualization/render`
2. Backend analyzes audio with librosa → saves JSON to `remotion/public/data/`
3. Backend invokes Remotion CLI → `npx remotion render <Composition>`
4. Video saved to `frontend/public/videos/` → returned via download endpoint

**Adding New Visualizations:**
1. Create composition in `remotion/src/compositions/`
2. Register in `remotion/src/Root.tsx`
3. Add style mapping in `backend/app/services/render_service.py` (`composition_map` dict)
4. Add option in `frontend/src/components/VisualizationGenerator.tsx`

Current compositions: CircularWaveform, RadialWaveform, BarWaveform, ParticleBreathing (Three.js)

Remotion compositions use a delayRender/continueRender pattern to load audio data JSON before rendering. Props schema requires `dataFile`, `audioSrc`, and `colorScheme`.

## Frontend

TypeScript path alias: `@/*` → `./src/*`

Next.js output mode: `standalone` (for Docker deployment)

### API Client Layer

`frontend/src/lib/api/` provides a typed API client:
- `client.ts` - Fetch wrapper returning `APIResponse<T>`, throws `APIError` on failure
- `endpoints/` - Domain-specific functions (songs, chat, visualization, image_generation, audio, ppt)
- `hooks/` - React hooks (useSongs, useChat)

### Data Model

Songs defined in `frontend/src/data/songs.json`:

```typescript
interface Song {
  slug: string;           // URL identifier
  title: string;
  composer: string;
  category: 'classical' | 'folk';
  totalAudio: string;     // Path to full mix
  totalScore?: string;    // Path to full score PDF
  tracks: Track[];        // Individual instrument tracks
}
```

## Environment Variables

Copy `backend/.env.example` to `backend/.env`:

- `CORS_ORIGINS` - Allowed origins (JSON array)
- `REDIS_URL` - Redis connection for Celery
- `AI_API_KEY`, `AI_BASE_URL`, `AI_MODEL` - AI chat service
- `AUDD_API_KEY` - Audio analysis API
- `IMAGE_API_PROVIDER` - "openai" or "google"
- `OPENAI_IMAGE_*` / `GOOGLE_IMAGE_*` - Image generation config
- `VOICE_API_APP_ID`, `VOICE_API_ACCESS_KEY`, `VOICE_API_APP_KEY` - 豆包 voice dialog API

## Asset Locations

- Audio: `frontend/public/audio/`
- Scores: `frontend/public/scores/`
- Generated videos: `frontend/public/videos/`
- Song metadata: `frontend/src/data/songs.json`
- Audio analysis JSON: `remotion/public/data/`
- Voice dialog files: `voice_data/uploads/`, `voice_data/outputs/`
