> 이 문서는 `apps/web/src/app` 기준 라우팅 구조(Next App Router)와 페이지 구성 규칙을 정리합니다.


### 1) Next App Router 기반

세모 web은 Next.js App Router를 사용합니다.

- 라우트는 `src/app/**/page.tsx` 단위로 정의됩니다.
- 공통 레이아웃은 `src/app/layout.tsx`에서 관리합니다.
- 클라이언트 전용 “앱 셸”은 `src/app/client-shell.tsx`에서 관리합니다.


### 2) 현재 라우트 구조(폴더 기반)

`src/app`에 존재하는 주요 폴더는 아래 흐름을 형성합니다.

- `(home)/` : 홈(라우트 그룹)  
  - 라우트 그룹은 URL에 세그먼트로 노출되지 않으며, 폴더 정리 목적입니다.
- `graph/` : 그래프/분석
- `login/` : 로그인
- `my/` : 마이페이지
- `oauth/` : 소셜 로그인 콜백 등
- `wrong/` : 오답 기능(목록/상세/생성/수정 등)

> 세부 경로/쿼리스트링은 `src/shared/constants/routes`의 `ROUTES`를 단일 진실 소스로 둡니다.


### 3) 라우팅 규칙

#### ✅ 링크/이동은 ROUTES를 사용
- `router.push(ROUTES.X)`
- `router.replace(ROUTES.X)`

문자열 하드코딩 대신, 경로 변경/확장 시 영향 범위를 줄이기 위해 **ROUTES 상수 기반**으로만 이동합니다.

#### ✅ 쿼리 기반 탭/상태는 replace 선호
그래프 탭(`?tab=`)처럼 “같은 페이지 내 상태” 성격이면
- `router.replace(..., { scroll: false })`를 우선 고려합니다.


### 4) AppBar / BottomNav 같은 “전역 UI”의 라우트 의존

전역 UI는 `ClientShell` 아래에서 렌더링되며, 라우트에 따라 노출/형태가 달라질 수 있습니다.

- `AppBarGate` : pathname 기반으로 AppBar variant를 결정
- `BottomNav` : 특정 라우트에서 숨김/노출 정책 적용 가능
- `FabButton` : 페이지 조건에 따라 노출 정책 적용 가능

> 라우트 조건 분기는 가능한 한 `shared`의 routing util로 모아 관리합니다.
