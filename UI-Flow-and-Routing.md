# UI Flow And Routing

## Data Flow

```text
[Client]                         [Express Server]                 [MySQL DB]                  [External API]
   |                                      |                              |                              |
   |--- 1. Search request -------------->|                              |                              |
   |    GET /api/itunes/search           |                              |                              |
   |                                      |--- 2. iTunes search ---------------------------------------------->|
   |                                      |                              |                         iTunes Search API
   |                                      |<-- 3. Track metadata ---------------------------------------------|
   |<-- 4. Search results ---------------|                              |                              |
   |                                      |                              |                              |
   |--- 5. Lyrics request -------------->|                              |                              |
   |    GET /api/lyrics/search           |                              |                              |
   |                                      |--- 6. Lyrics lookup ---------------------------------------------->|
   |                                      |                              |                         LRCLIB API
   |                                      |<-- 7. Lyrics or no match ------------------------------------------|
   |<-- 8. Lyrics response --------------|                              |                              |
   |                                      |                              |                              |
   |--- 9. Analysis SSE connect -------->|                              |                              |
   |    GET /api/analyze/stream           |                              |                              |
   |                                      |--- 10. Cache lookup ----------->|                              |
   |                                      |<-- 11. Cache hit or miss ------|                              |
   |                                      |                              |                              |
   |                                      |--- 12. [Cache miss] Gemini request ------------------------------->|
   |                                      |                              |                         Gemini API
   |                                      |<-- 13. 5D JSON response -------------------------------------------|
   |                                      |--- 14. Cache result ---------->|                              |
   |<-- 15. SSE events -------------------|                              |                              |
   |    fetching, analyzing, done         |                              |                              |
```

## Frontend UI Regions

```text
Top left:      SoundCluster brand
Top center:    Search input and Search button
Top right:     Reset button
Left panel:    Search Results
Center:        R3F 3D emotion space
Right panel:   Emotions axis toggles
Bottom center: Selected track HUD
Bottom left:   Response debug panel
Bottom right:  Share button
```

## Frontend URL Behavior

| URL | Behavior |
|---|---|
| `/` | Loads default local cluster state. |
| `/?share=<id>` | Fetches saved snapshot from backend and restores the cluster. |
| `/?snapshot=<compact>` | Legacy compact snapshot decode path remains supported. |

## Backend Routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/health` | Health check. |
| GET | `/api/gemini/test` | Gemini text connectivity test. |
| GET | `/api/gemini/analyze/test` | Gemini analysis contract test route. |
| GET | `/api/itunes/search` | iTunes metadata search. |
| GET | `/api/lyrics/search` | LRCLIB lyrics search. |
| GET | `/api/analyze/stream` | SSE analysis stream. |
| GET | `/api/analyze/history` | Persisted analysis history. |
| POST | `/api/share-snapshots` | Save share snapshot. |
| GET | `/api/share-snapshots/:shareId` | Load share snapshot. |

## SSE Events

```text
fetching
analyzing
done
failed
```

The final `done` event contains the validated `MusicAnalysisResponse`.
