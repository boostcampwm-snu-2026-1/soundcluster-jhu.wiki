# Database Schema

SoundCluster uses MongoDB Atlas for analysis cache and share snapshot persistence.

## analysis_cache

Purpose:

- Avoid repeated Gemini calls for the same normalized title and artist.
- Store the full validated analysis response.
- Keep emotion values queryable as a nested object.

Document shape:

```json
{
  "cacheKey": "normalized-title-artist-hash",
  "title": "Song title",
  "artist": "Artist name",
  "analysis": {
    "summary": "Validated Gemini response",
    "emotions": {
      "energy": 0.5,
      "valence": 0.5,
      "tempoDensity": 0.5,
      "spaceDepth": 0.5,
      "tension": 0.5
    }
  },
  "emotions": {
    "energy": 0.5,
    "valence": 0.5,
    "tempoDensity": 0.5,
    "spaceDepth": 0.5,
    "tension": 0.5
  },
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

Indexes:

```text
unique: cacheKey
normal: title + artist
normal: emotions.energy + emotions.valence + emotions.tempoDensity + emotions.spaceDepth + emotions.tension
```

Notes:

- `cacheKey` is derived from normalized title and artist.
- `analysis` stores the original validated Gemini result.
- `emotions` mirrors `analysis.emotions` for simple query/index access.

## share_snapshots

Purpose:

- Store shareable cluster snapshots behind short `nanoid` URLs.
- Reuse an existing share id when snapshot content is identical.
- Keep URLs compact by storing the snapshot body on the backend.

Document shape:

```json
{
  "shareId": "short-nanoid",
  "snapshotHash": "stable-snapshot-hash",
  "snapshot": {
    "version": 1,
    "selectedTrackId": "track-id",
    "cameraPosition": [0, 0, 0],
    "cameraTarget": [0, 0, 0],
    "tracks": []
  },
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

Indexes:

```text
unique: shareId
unique: snapshotHash
```

Notes:

- `shareId` is returned to the frontend and used as `?share=<id>`.
- `snapshotHash` prevents duplicate documents for identical snapshots.
- `snapshot` stores the validated `ClusterShareSnapshot`.

## Schema Maintenance

MongoDB connection and index bootstrap live in `server/src/config/db.ts`.

Repository-level read/write logic lives in:

```text
server/src/repositories/analysisCache.ts
server/src/repositories/shareSnapshot.ts
```
