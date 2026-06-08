# Database Schema

SoundCluster currently uses MySQL for analysis cache and share snapshot persistence.

## analysis_cache

Purpose:

- Avoid repeated Gemini calls for the same normalized title and artist.
- Store the full analysis JSON and queryable emotion columns.

```sql
CREATE TABLE IF NOT EXISTS analysis_cache (
  cache_key CHAR(64) PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  artist VARCHAR(255) NOT NULL,
  analysis_json JSON NOT NULL,
  energy DOUBLE NULL,
  valence DOUBLE NULL,
  tempo_density DOUBLE NULL,
  space_depth DOUBLE NULL,
  tension DOUBLE NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_analysis_cache_title_artist (title, artist),
  INDEX idx_analysis_cache_emotions (
    energy,
    valence,
    tempo_density,
    space_depth,
    tension
  )
);
```

Notes:

- `cache_key` is derived from normalized title and artist.
- `analysis_json` stores the original validated Gemini result.
- Emotion columns mirror values from `analysis_json.emotions`.

## share_snapshots

Purpose:

- Store shareable cluster snapshots behind short `nanoid` URLs.
- Reuse an existing share id when snapshot content is identical.

```sql
CREATE TABLE IF NOT EXISTS share_snapshots (
  share_id VARCHAR(32) PRIMARY KEY,
  snapshot_hash CHAR(64) NULL,
  snapshot_json JSON NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_share_snapshots_hash (snapshot_hash)
);
```

Notes:

- `share_id` is returned to the frontend and used as `?share=<id>`.
- `snapshot_hash` prevents duplicate share rows for identical snapshots.
- `snapshot_json` stores the validated `ClusterShareSnapshot`.

## Schema Maintenance

The schema bootstrap lives in `server/src/database/schema.ts`.

It also contains migration helpers for:

- adding missing share snapshot hash column
- creating missing share snapshot hash index
- adding missing analysis emotion columns
- backfilling emotion columns from `analysis_json`
- creating missing analysis emotion index
