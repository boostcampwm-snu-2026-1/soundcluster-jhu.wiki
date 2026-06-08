# SoundCluster

SoundCluster is a music emotion-space application.

The current implementation searches track metadata through iTunes, fetches lyrics through LRCLIB when available, analyzes songs with Gemini, caches analysis results in MySQL, and renders the resulting five-dimensional emotion vector in a React Three Fiber 3D scene.

## Current Stack

- Frontend: React, TypeScript, Vite, React Three Fiber, Three.js, CSS Modules
- Backend: Express, TypeScript, Server-Sent Events
- Database: MySQL
- LLM: Gemini through `@google/genai`
- External APIs: iTunes Search API, LRCLIB API
- Share URL: `nanoid` id backed by MySQL snapshot storage

## Implemented Features

- iTunes metadata search.
- LRCLIB lyrics lookup with fallback.
- Gemini 5D emotion analysis.
- MySQL analysis cache.
- SSE analysis progress stream.
- 3D emotion-space rendering.
- Emotion axis on/off controls.
- Hover and selected track metadata popups.
- Nearest and farthest relation highlighting.
- Share snapshot save/load.
- Response debug panel for local validation.

## Wiki Pages

- [Service Specification](./Service-Specification)
- [Product Plan](./Product-Plan)
- [Data Pipeline](./Data-Pipeline)
- [Routing](./Routing)
- [Skills](./Skills)
- [UI Flow and Routing](./UI-Flow-and-Routing)
- [Database Schema](./Database-Schema)
- [Agent Workflow](./Agent-Workflow)
- [Retrospective Week 1](./Retrospective-Week-1)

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
