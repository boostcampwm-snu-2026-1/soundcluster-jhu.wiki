# Service Specification

## Example
<p align="center">
  <img src="https://github.com/user-attachments/assets/36efb241-60e5-4935-8b04-7173912c26f4" width="900">
</p>

## Purpose

SoundCluster lets a user search for songs, analyze their emotional characteristics, and compare tracks in a 3D space.

The app is not a streaming player. It is a visual analysis and exploration tool.

## User Flow

```text
Search song or artist
  |
  v
Select iTunes result
  |
  v
Fetch lyrics from LRCLIB when available
  |
  v
Run Gemini emotion analysis
  |
  v
Render 5D emotion vector in 3D
  |
  v
Select tracks and compare nearest/farthest relation
  |
  v
Share snapshot URL
```

## Emotion Dimensions

Gemini returns five values.

```text
energy
valence
tempoDensity
spaceDepth
tension
```

Rules:

- Each value must be a number.
- Each value must be between `0.0` and `1.0`.
- Values are bound to the song.
- Users cannot edit values directly.
- Users can toggle axes on or off before projection.

## Main Features

### Search

- User enters title or artist.
- Frontend calls `/api/itunes/search`.
- Backend queries iTunes Search API.
- Search results show title, artist, album image, and add button.

### Extract

- User clicks `+` on a search result.
- Frontend adds a temporary track with default emotion values.
- Frontend calls `/api/lyrics/search`.
- Frontend starts `/api/analyze/stream`.
- Backend checks MongoDB analysis cache.
- Cache miss calls Gemini.
- Final analysis result replaces the temporary emotion values.

### 3D Space

- R3F renders the central scene.
- Track nodes are small glowing points.
- Background stars are rendered in the R3F scene.
- The scene keeps thin dotted 3D axis reference lines.
- No XY grid or axis text labels are shown.

### Relation View

- Selected track is the relation source.
- Nearest and farthest tracks are recalculated when selection changes.
- Nearest relation uses a solid line.
- Farthest relation uses a dashed line.
- Selected, nearest, and farthest tracks are emphasized by scale.

### Share

- Frontend sends snapshot data to `/api/share-snapshots`.
- Backend validates and stores snapshot JSON in MongoDB Atlas.
- Identical snapshot hashes reuse the existing share id.
- Shared URLs use `?share=<id>`.

