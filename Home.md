# SoundCluster

SoundCluster is a music emotion-space application.

The current implementation searches track metadata through iTunes, fetches lyrics through LRCLIB when available, analyzes songs with Gemini, caches reusable results in MongoDB Atlas, and renders the resulting five-dimensional emotion vector in a React Three Fiber 3D scene.

## Current Stack

- Frontend: React, TypeScript, Vite, React Three Fiber, Three.js, CSS Modules
- Backend: Express, TypeScript, Server-Sent Events
- Database: MongoDB Atlas
- LLM: Gemini through `@google/genai`
- External APIs: iTunes Search API, LRCLIB API
- Share URL: `nanoid` id backed by MongoDB snapshot storage
- Deployment: Vercel frontend, Render backend, MongoDB Atlas database

## Implemented Features

- iTunes metadata search.
- LRCLIB lyrics lookup with fallback.
- Gemini 5D emotion analysis.
- MongoDB analysis cache.
- SSE analysis progress stream.
- 3D emotion-space rendering.
- Emotion axis on/off controls.
- Hover and selected track metadata popups.
- Nearest and farthest relation highlighting.
- Share snapshot save/load.
- Duplicate share id reuse through snapshot hashing.

## Wiki Pages

- [Service Specification](./Service-Specification)
- [Data Pipeline](./Data-Pipeline)
- [Skills](./Skills)
- [UI Flow and Routing](./UI-Flow-and-Routing)
- [Database Schema](./Database-Schema)
- [Agent Workflow](./Agent-Workflow)
- [Retrospective Week 1](./Retrospective-Week-1)
- [Retrospective Week 2](./Retrospective-Week-2)
- [Retrospective Week 3](./Retrospective-Week-3)

## Local Docs

Repository documents:

- `docs/Architecture.md`
- `docs/product-plan.md`
- `docs/pipeline.md`
- `docs/routing.md`
- `docs/design.md`
- `docs/checklist.md`
- `docs/agents.md`

## Validation Commands

```powershell
corepack pnpm run test
corepack pnpm run lint
corepack pnpm run server:build
corepack pnpm run build
```
