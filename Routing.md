# Routing

## Backend Routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/health` | Health check. |
| GET | `/api/gemini/test` | Gemini text connectivity test. |
| GET | `/api/gemini/analyze/test` | Gemini analysis test route. |
| GET | `/api/itunes/search` | iTunes metadata search. |
| GET | `/api/lyrics/search` | LRCLIB lyrics search. |
| GET | `/api/analyze/stream` | SSE analysis stream. |
| GET | `/api/analyze/history` | Analysis history. |
| POST | `/api/share-snapshots` | Save share snapshot. |
| GET | `/api/share-snapshots/:shareId` | Load share snapshot. |

## Frontend URL State

| URL | Behavior |
|---|---|
| `/` | Load default app state. |
| `/?share=<id>` | Load MySQL-backed snapshot by share id. |
| `/?snapshot=<compact>` | Legacy compact snapshot decode path. |

## Route Constants

Routes are defined in `shared/constants`.

```text
server.ts
gemini.ts
itunes.ts
lyrics.ts
analyzeStream.ts
shareSnapshot.ts
```
