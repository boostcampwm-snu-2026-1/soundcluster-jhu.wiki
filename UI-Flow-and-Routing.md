# UI Flow And Routing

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
