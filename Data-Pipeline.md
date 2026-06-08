# Data Pipeline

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
```

## Share Pipeline

```text
[Client]                         [Express Server]                 [MySQL DB]
   |                                      |                              |
   |--- 1. POST /api/share-snapshots --->|                              |
   |                                      |--- 2. Validate snapshot       |
   |                                      |--- 3. Hash snapshot --------->|
   |                                      |--- 4. Reuse or insert ------->|
   |<-- 5. shareId ----------------------|                              |
   |                                      |                              |
   |--- 6. GET /api/share-snapshots/:id ->|                              |
   |                                      |--- 7. Load snapshot --------->|
   |<-- 8. snapshot ---------------------|                              |
```
