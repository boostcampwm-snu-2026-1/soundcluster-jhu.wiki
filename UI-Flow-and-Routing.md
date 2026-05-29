# 🗺️ 화면 흐름도 및 라우팅 설계

본 문서는 SoundCluster의 단일 페이지 애플리케이션(SPA) 내에서 발생하는 화면 간의 흐름(UI Flow)과 클라이언트 사이드 라우팅(Routing) 메커니즘을 정의합니다.

---

## 1. 클라이언트 사이드 라우팅 규칙 (Routing Table)

서비스는 기본적으로 단일 페이지 상에서 컨텍스트가 전환되는 구조를 취하지만, **공유 기능(Short URL)**의 정상 작동을 위해 아래와 같이 라우팅을 분기합니다.
---

### 📍 메인 대시보드 (Default Route)
* **경로(Path):** `/`
* **컴포넌트:** `<MainDashboard />`
* **접근 권한:** Public (비로그인 전체 허용)
* **상세 설명:** 빈 성단 공간과 기본 2D HUD 컨트롤 패널이 주어지는 서비스의 기본 시작 화면입니다.

### 🔗 공유 성단 대시보드 (Dynamic Route)
* **경로(Path):** `/:share_id`
* **컴포넌트:** `<SharedDashboard />`
* **접근 권한:** Public (비로그인 전체 허용)
* **상세 설명:** NanoID 기반의 고유 진입 경로입니다. 브라우저 주소창의 파라미터에서 `share_id`를 파싱한 뒤, 백엔드 API를 통해 특정 유저가 생성해 둔 성단 데이터를 조회하여 R3F 3D 공간에 즉시 실시간 복원 렌더링을 수행합니다.

### ⚠️ 에러 페이지 (Fallback Route)
* **경로(Path):** `*` (모든 예외 경로)
* **컴포넌트:** `<NotFound />`
* **접근 권한:** Public
* **상세 설명:** 지정되지 않은 잘못된 경로로 접근했을 때 사용자에게 안내 팝업(Toast)을 띄운 뒤, 안전하게 메인 대시보드(`/`)로 강제 리다이렉트 처리합니다.

---
---

## 2. 화면 흐름도 (UI Flow Diagram)

사용자의 진입 경로(일반 진입 vs 공유 링크 진입)에 따른 화면 상태 전환과 데이터 파이프라인의 유기적인 흐름도입니다.
```
[일반 진입 (/)] 
  -> 빈 3D 우주 생성 
  -> [검색창 입력]
  -> 백엔드 인프라 구동 (MySQL 캐시 확인 / Cache Miss 시 Gemini API 가동)
  -> <SSE 실시간 스트리밍 푸시> 
  -> [실시간 3D 성단 형성]
  -> [공유 버튼 클릭] 
  -> NanoID 주소 생성 및 클립보드 복사

[공유 링크 (/:share_id)] 
  -> 백엔드 API 호출 
  -> [기존 성단 즉시 복원] 
  -> 복원된 3D 우주 활성화
```
---

## 3. 컴포넌트 트리 및 레이어 구조 (Architecture)

대시보드 내부에서 2D UI 레이어(HUD)와 3D 렌더링 레이어(WebGL)가 어떻게 계층을 이루고 상호작용하는지 정의합니다.
```
<App /> (BrowserRouter)
  |
  +-- <MainDashboard /> or <SharedDashboard /> (Page Layer)
        |
        +-- <CanvasLayer /> (Z-Index: 1 / Background WebGL)
        |     |
        |     +-- <StarsCanvas /> (R3F 우주 배경)
        |           |-- <OrbitControls /> (카메라 제어)
        |           |-- <GridBase /> (네온 그리드)
        |           +-- <StarNodeCollection /> (별 노드 집합)
        |                 +-- <StarNode /> (개별 곡 Node)
        |
        +-- <HudDashboardLayer /> (Z-Index: 2 / Foreground HTML)
              |-- <SearchBar /> (곡 검색 창)
              |-- <ControlPanel /> (MDS 축 슬라이더)
              |-- <StreamingLogViewer /> (SSE 로그 뷰어)
              +-- <ShareModal /> (Short URL 모달)
```
---

## 4. 라우팅 흐름별 예외 처리 (Exception Handling)

* **유효하지 않은 share_id로 접근 시:**
  * 프런트엔드는 백엔드 API 호출 후 404 Not Found 혹은 빈 데이터를 수신하면, 사용자에게 알림(Toast)을 띄운 후 강제로 메인 대시보드 URL(/)로 리다이렉트 시킵니다.
* **실시간 스트리밍 중 라우팅 이탈 시:**
  * 유저가 분석(SSE 스트리밍) 도중 브라우저를 닫거나 다른 경로로 이탈할 경우, 클라이언트의 useEffect 클린업 함수에서 EventSource.close()를 명시적으로 가동하여 좀비 커넥션을 방지합니다.