# 💾 데이터베이스 스키마 및 파이프라인 설계

본 문서는 SoundCluster 서비스의 데이터 저장 구조와 백엔드(Express)에서 프런트엔드(React/R3F)로 이어지는 실시간 데이터 스트리밍 파이프라인 아키텍처를 정의합니다.

---

## 1. 기술 스택 및 선택 이유 (Design Decisions)

* **MySQL:** Spotify 고유 ID를 PK로 잡는 정형화된 메타데이터 구조를 가지며, 공유 성단의 가변적인 곡 ID 목록을 JSON 데이터 타입 컬럼으로 안전하게 격리 저장할 수 있어 채택합니다.
* **Google Gemini SDK (Structured Outputs):** OpenAI 대비 현저히 짧은 지연 시간(Low Latency)을 제공하는 gemini-1.5-flash 모델을 채택합니다. 또한 SDK 차원의 responseSchema를 활용하여 AI의 환각(Hallucination) 현상을 원천 차단하고 정형화된 5차원 실수 데이터를 파싱합니다.

---

## 2. 데이터베이스 ERD 및 스키마 (Database Schema)

데이터베이스는 관계형 데이터의 안정성을 보장하면서도 유연한 데이터 처리를 위해 MySQL을 채택합니다. 유저가 생성한 성단 공간의 식별 및 URL 단축을 위해 고유 키로 NanoID를 활용합니다.

```markdown
### 📊 Entity Relationship Diagram

```text
  +-----------------------+              +-----------------------+
  |        tracks         |              |     shared_spaces     |
  +-----------------------+              +-----------------------+
  | PK | spotify_id       | <--------+   | PK | share_id (NanoID)|
  |    | title            |          |   |    | space_name       |
  |    | artist           |          +---|    | track_ids (JSON) |
  |    | album_image      |              |    | created_at       |
  |    | vector_x (FLOAT) |              +-----------------------+
  |    | vector_y (FLOAT) |
  |    | vector_z (FLOAT) |
  |    | tag              |
  +-----------------------+

### 📋 테이블 세부 명세

#### 1. tracks (음악 메타데이터 및 Gemini 원본 벡터 캐싱)
Spotify API로 조회한 기본 메타데이터와 Gemini AI가 분석한 곡 고유의 5차원 감성 수치 중 공간 좌표 매핑에 필수가 되는 3가지 차원의 실수 값(0.0 ~ 1.0)을 저장합니다.

| Field | Type | Null | Key | Default | Extra | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **spotify_id** | VARCHAR(30) | NO | PRI | NULL | | Spotify 고유 곡 ID (캐싱 기준점) |
| **title** | VARCHAR(100) | NO | | NULL | | 곡 제목 |
| **artist** | VARCHAR(100) | NO | | NULL | | 아티스트 이름 |
| **album_image** | TEXT | YES | | NULL | | 앨범 아트 고화질 URL |
| **vector_x** | FLOAT | NO | | NULL | | Gemini 감성 축 1 (ex: 활기참-잔잔함) |
| **vector_y** | FLOAT | NO | | NULL | | Gemini 감성 축 2 (ex: 비트감-우울함) |
| **vector_z** | FLOAT | NO | | NULL | | Gemini 감성 축 3 (ex: 대중성 분기) |
| **tag** | VARCHAR(20) | YES | | NULL | | 대표 감성 키워드 (ex: "몽환적인") |

#### 2. shared_spaces (비로그인 기반 성단 공유 공간)
로그인 없이 유저가 커스텀한 성단 상태를 영구 저장하기 위해, NanoID 기반 해시와 MySQL의 JSON 데이터 타입을 활용합니다.

| Field | Type | Null | Key | Default | Extra | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **share_id** | VARCHAR(12) | NO | PRI | NULL | | NanoID로 생성된 12자리 고유 해시 주소 |
| **space_name** | VARCHAR(50) | NO | | 'My Cluster' | | 성단 공간의 이름 |
| **track_ids** | JSON | NO | | NULL | | 성단에 포함된 spotify_id 배열 (ex: ["id1", "id2"]) |
| **created_at** | TIMESTAMP | NO | | CURRENT_TIMESTAMP | | 공간 생성 일시 |

---

## 3. 데이터 파이프라인 아키텍처 (Data Pipeline)

Gemini 분석 연산의 지연 시간(Latency)을 극복하고 매끄러운 UX를 구현하기 위한 온디맨드 캐싱 가동 및 SSE(Server-Sent Events) 스트리밍 데이터 흐름입니다.

### 🔄 전체 데이터 흐름도 (Data Flow Diagram)

[Client]              [Express Server]            [MySQL DB]          [External API]
   |                         |                         |                    |
   |--- 1. 곡 검색 요청 ---->|                         |                    |
   |                         |--- 2. 캐시 데이터 조회 ->|                    |
   |                         |<-- 3. Cache Hit (반환) -|                    |
   |                         |                         |                    |
   |                         |--- 4. [Cache Miss] ---------------------->| (Spotify API)
   |                         |<-- 5. 메타데이터 수신 ---------------------|
   |                         |                         |                    |
   |                         |--- 6. 감성 분석 요청 -------------------- >| (Gemini SDK)
   |                         |<-- 7. 5D 구조화 JSON 수신 -----------------|
   |                         |                         |                    |
   |                         |--- 8. 원본 데이터 캐싱 ->|                    |
   |                         |                         |                    |
   |<-- 9. SSE 실시간 푸시 --|                         |                    |

### 🛰️ 파이프라인 단계별 메커니즘

1. **On-Demand Cache 레이어 검증:**
   * 클라이언트가 특정 키워드 검색 시, 백엔드는 MySQL tracks 테이블을 우선 쿼리합니다.
   * Hit: 즉시 기존 데이터를 클라이언트로 반환하고 커넥션을 종료합니다.
   * Miss: 외부 파이프라인(Spotify -> Gemini)을 가동합니다.
2. **Gemini SDK 기반 Structured Output 제어:**
   * @google/genai SDK의 responseSchema 스펙을 적용하여 AI 출력을 application/json 형태로 강제합니다.
   * 백엔드는 가공되지 않은 순수 원본 5차원 실수 데이터를 파싱하여 tracks 테이블에 영구 적재(캐싱)합니다.
3. **Express SSE(Server-Sent Events) 스트리밍 프로토콜:**
   * 복수의 곡을 대량 검색하거나 분석할 때, 백엔드는 응답 헤더를 text/event-stream으로 설정하고 커넥션을 유지합니다.
   * Gemini 엔진으로부터 분석이 완료된 개별 곡 데이터가 들어오는 즉시 data: JSON.stringify(track) 포맷으로 클라이언트에 단방향 스트리밍 푸시를 수행합니다.