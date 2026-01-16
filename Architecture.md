> 이 문서는 세모(Delta-front)의 전체 구조와 모노레포 구성, web/app의 역할 분리를 설명합니다.


### 1) Monorepo 개요

세모는 **pnpm workspace 기반 모노레포**로 운영합니다.

- `apps/web` : **Next.js(Web)** 앱 (실제 서비스 UI/기능의 중심)
- `apps/app` : **React Native(App)** 앱 (향후 WebView로 `web`을 감싸서 앱 제공)

루트에는 공통 개발 도구/정책이 위치합니다.

- `.github/` : GitHub Actions, 이슈/PR 템플릿 등
- `.husky/`, `commitlint.config.cjs` : 커밋/훅 규칙
- `pnpm-workspace.yaml`, `pnpm-lock.yaml` : 워크스페이스/락파일
- `package.json` : workspace 스크립트 및 엔진(Node/pnpm) 관리


### 2) apps/web 구조 (pages + shared)

`apps/web/src`는 크게 두 축으로 나뉩니다.

- `src/app` : **페이지(라우트) 단위 코드** (Next App Router)
- `src/shared` : **공통 레이어** (재사용 컴포넌트/스타일/유틸/API 등)

#### 📁 Directory Map

- `apps/web/src/app/`
  - 실제 라우트 폴더들: `(home)`, `graph`, `login`, `my`, `oauth`, `wrong` ...
  - `layout.tsx` : 전역 레이아웃(HTML/Body/Theme/Provider 래핑)
  - `client-shell.tsx` : 클라이언트 전용 셸(스플래시, AppBar, BottomNav 등)

- `apps/web/src/shared/`
  - `apis/` : axios 기반 API 모듈 + TanStack Query 훅
  - `components/` : 공통 UI 컴포넌트(디자인 시스템 포함)
  - `styles/` : Vanilla Extract 토큰/타이포/테마
  - `constants/` : 라우트, 키, 상수
  - `hooks/` : 공통 훅
  - `utils/` : 유틸 함수
  - `assets/` : 이미지/Lottie/SVG sprite 등
  - `types/` : 공통 타입

- `apps/web/src/stories/`
  - Storybook 스토리(문서/시각 테스트)



### 3) “페이지는 얇게, shared는 두껍게”

기본 방향은 아래처럼 가져갑니다.

- `src/app/*` : 라우팅/데이터 바인딩/페이지 조립 역할 (얇게)
- `src/shared/*` : UI/상태/유틸/데이터 fetching의 재사용 로직 (두껍게)

즉, **도메인 로직·UI 재사용이 가능하면 `shared`로 올리는 것**을 기본으로 합니다.



### 4) Provider / Layout 구성 흐름

전역 엔트리 구성은 아래와 같습니다.

- `app/layout.tsx`
  - `<html className={theme}>`
  - `<SvgSpriteInjector />`
  - `<ClientShell>{children}</ClientShell>` (Suspense 아래)

- `client-shell.tsx` (Client Component)
  - `QueryProvider` (TanStack Query)
  - `Splash` (초기 UX)
  - `AppBarGate` (라우트 기반 AppBar 제어)
  - `{children}` (page)
  - `BottomNav`, `FabButton`


### 5) apps/app에서 WebView로 감싸는 구조

향후 앱 배포를 위해 `apps/app`은 **RN WebView 컨테이너** 역할을 수행합니다.

- RN 앱은 최소한의 네이티브 UI(권한, 딥링크, 푸시 등) + WebView를 제공
- 실제 화면/기능은 `apps/web`이 담당
- 네이티브 ↔ 웹 통신이 필요하면
  - `postMessage` / `onMessage`
  - 딥링크 스키마
  - 토큰 브릿지 같은 전략으로 확장합니다.

