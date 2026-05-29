# SoundCluster (사운드클러스터)

> **"내 취향의 음악을 3차원 우주 공간에서 탐색하다."**
> 스포티파이 기반 메타데이터와 LLM 감성 분석을 결합한 실시간 인터랙티브 3D 음악 지도 서비스

---

## 🚀 프로젝트 개요
`SoundCluster`는 텍스트 차트의 한계를 넘어, 음악 간의 감성적 거리를 3차원 성단(Stellar Cluster) 형태로 시각화하는 프로젝트입니다. 사용자는 자신이 선택한 감성 축(Dimension)에 따라 실시간으로 재정렬되는 우주 공간을 탐색하고, 나만의 성단을 만들어 링크 하나로 전 세계와 공유할 수 있습니다.

* **교육 과정:** AI를 활용한 실무 front-end 개발
* **개발 기간:** 2026.05 ~ 2026.06 (3주)
* **개발자:** 정현우 ([@jhu-01](https://github.com/jhu-01))
* **저장소:** `boostcampwm-snu-2026/soundcluster-jhu`

---

## 🛠️ 기술 스택 및 아키텍처 (Tech Stack)

### Architecture Diagram


### Core Stacks
* **Frontend:** `React 18` / `TypeScript` / `React Three Fiber (R3F)` / `Three.js`
* **Backend:** `Node.js` / `Express` / `Server-Sent Events (SSE)`
* **Database & Infra:** `MySQL` / `NanoID`
* **AI Engine:** `OpenAI API (JSON Mode)`

### 기술 선택 이유 (Design Decisions)
1. **React Three Fiber & Lerp 애니메이션:** WebGL 기반의 고성능 3D 렌더링을 리액트 컴포넌트 단위로 관리하고, 매 프레임 선형 보간(`lerp`) 연산을 통해 별들이 부드럽게 안착하는 인터랙티브 UX를 구현합니다.
2. **Express SSE (Server-Sent Events) 스트리밍:** LLM의 대량 데이터 분석 병목(3초 이상)을 해결하기 위해, 한 곡의 분석이 끝날 때마다 프런트엔드로 데이터를 실시간 푸시하는 스트리밍 파이프라인을 전담합니다.
3. **On-Demand Local Caching (MySQL):** 변하지 않는 스포티파이 정보와 LLM 5차원 벡터를 DB에 캐싱하여, 중복 검색 시 외부 API 호출을 차단하고 0.05초 미만의 광속 응답을 보장합니다.

---

## 🗺️ 1주차 핵심 마일스톤 및 산출물

### 📝 1. 기획 및 설계 문서
* [서비스 상세 기획서 (Features & Wireframe)](./Service-Specification)
* [데이터베이스 스키마 및 파이프라인 설계](./Database-Schema)
* [화면 흐름도 및 라우팅 초안](./UI-Flow-and-Routing)

### 🤖 2. Agent 개발 워크플로우 (My Agent Workflow)
AI를 단순한 코드 작성기가 아닌 시스템 빌드업 파트너로 부려먹기 위한 나만의 개발 체계 문서입니다.
* [Agent Skill 및 프롬프트 패턴 정의](./Agent-Workflow)
* [인간 개발자 검증 체크포인트 목록](./Human-Verification-Checklist)

### 📊 3. Task 관리
* 모든 개발 태스크는 세부 단위로 쪼개어 [GitHub Issues](https://github.com/boostcampwm-snu-2026/soundcluster-홍길동/issues)로 관리합니다.

---

## 📋 주차별 회고록 (Retrospective)
* [1주차 회고: 기획과 아키텍처, 그리고 기술 검증(PoC)](./Retrospective-Week-1)
* *2주차 회고: 미정*
* *3주차 회고: 미정*