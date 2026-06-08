# Product Plan

SoundCluster is a visual music analysis tool.

## Current Scope

- Search tracks through iTunes.
- Fetch lyrics through LRCLIB when available.
- Analyze songs through Gemini.
- Store analysis cache in MySQL.
- Render tracks in a 3D emotion space.
- Toggle emotion axes for projection.
- Compare nearest and farthest tracks from the selected track.
- Share the current cluster through a short URL.

## Emotion Values

```text
energy
valence
tempoDensity
spaceDepth
tension
```

The user does not edit these values.
Gemini generates them and the server validates them.

## Current Non-Goals

- Spotify integration.
- Playlist import.
- Music playback.
- User accounts.
- Manual emotion score editing.
