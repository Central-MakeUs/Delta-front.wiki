이 페이지는 **세모(SeMo)** 프로젝트의 기술 스택을 한눈에 정리하고, “왜 이 스택을 쓰는지 / 어디에 쓰는지”를 팀 기준으로 공유하기 위한 문서입니다.  
(모노레포 기반)

---

<h3>🏗️ Project Overview</h3></summary>

> 세모는 **모노레포 구조**로 운영되며, 웹 클라이언트는 **Next.js(App Router)** 기반으로 구현되어 있습니다.  
> 상태/서버 데이터는 **TanStack Query**로 관리하고, UI 스타일링은 **Vanilla Extract**(토큰 기반)로 일관성을 유지합니다.  
> 배포는 **Vercel**을 기준으로 운영하며, 테스트는 **Vitest** + (필요 시) **Playwright**로 확장 가능한 구성을 사용합니다.



<details>
  <summary><h3>🧱 Monorepo</h3></summary>

- **Monorepo**  
  여러 앱/패키지를 하나의 저장소에서 관리해 공통 컴포넌트/유틸/규칙을 공유합니다.  
  CI에서 `pnpm --filter`로 앱 단위 실행이 가능해, 변경 범위를 좁혀 빠르게 검증할 수 있습니다.

- **pnpm Workspace**  
  의존성 설치 속도/캐시 효율이 좋고, 워크스페이스 필터링으로 앱 단위 명령 실행이 깔끔합니다.

</details>

<details>
  <summary><h3>⚛️ Framework & Runtime</h3></summary>

- **Next.js 16 (App Router)**  
  라우팅/레이아웃/메타데이터 등 프레임워크 레벨 기능을 활용해 앱 구조를 표준화합니다.  
  개발 환경에서는 `next dev --webpack`, 빌드도 `--webpack` 옵션으로 통일합니다.

- **React 19**  
  최신 React 런타임 기반으로 컴포넌트를 구성합니다.

- **TypeScript 5**  
  컴파일 타임 안정성과 협업을 위한 타입 시스템을 기본 전제로 합니다.

</details>


<details>
  <summary><h3>🔄 State & Data Fetching</h3></summary>

- **TanStack Query (React Query v5)**  
  서버 상태(캐시/로딩/에러/재시도/동기화)를 표준 패턴으로 관리합니다.  
  페이지 단위 데이터 패칭, mutation 처리, 캐시 무효화 등 앱 전반의 데이터 흐름을 단순화합니다.

- **Axios**  
  HTTP 클라이언트로 사용하며, 에러 타입/응답 스키마를 명확히 하기 좋습니다.

</details>


<details>
  <summary><h3>🎨 Styling & Design System</h3></summary>

- **Vanilla Extract** (`@vanilla-extract/css`, `recipes`, `sprinkles`)  
  디자인 토큰 기반의 타입 안정 스타일링을 사용합니다.  
  `recipes`로 variant 기반 컴포넌트 스타일을 만들고, `sprinkles`로 반복되는 레이아웃/스페이싱 규칙을 통일합니다.

- **clsx**  
  조건부 클래스 조합을 간단하게 처리합니다.

- **Lottie (lottie-react)**  
  스플래시/애니메이션 리소스 렌더링에 사용합니다.

</details>

<details>
  <summary><h3>🧪 Testing</h3></summary>

- **Vitest**  
  빠른 실행 속도와 DX를 위해 기본 테스트 러너로 사용합니다.  
  현재 스크립트: `vitest run --passWithNoTests`

- **Playwright** *(확장 옵션)*  
  브라우저 기반 E2E / 시나리오 테스트가 필요할 때 사용합니다.  
  (현재 devDependency로 포함되어 있어 점진적으로 적용 가능)

</details>


<details>
  <summary><h3>📚 Storybook & UI Docs</h3></summary>

- **Storybook 10 (Next.js preset)**  
  공통 컴포넌트/디자인 시스템을 독립적으로 확인하고 문서화합니다.

- **Chromatic**  
  스토리 기반의 시각적 회귀 테스트/프리뷰 공유에 사용합니다.

- Addons  
  - `addon-a11y` : 접근성 점검  
  - `addon-docs` : 문서화  
  - `addon-vitest` : 테스트 연동

</details>


<details>
  <summary><h3>✅ Quality & Tooling</h3></summary>

- **ESLint** (`eslint`, `eslint-config-next`, `eslint-config-prettier`)  
  코드 품질/규칙을 유지하고, 포맷 충돌은 Prettier와 분리해서 관리합니다.

- **Prettier**  
  팀의 포맷을 고정해 PR diff를 줄입니다.  
  스크립트: `format`, `format:check`

- **icons:gen (tsx)**  
  `tsx src/shared/scripts/gen-icons.ts` 로 아이콘 자산/타입 등을 자동 생성합니다.

</details>


<details>
  <summary><h3>🚀 Deployment (CD)</h3></summary>

- **Vercel**  
  Next.js 배포를 기준으로 운영합니다.  
  Preview 환경과 Production 환경을 분리해 PR 단위로 확인하기 좋습니다.

</details>


<details>
  <summary><h3>📦 Web App Scripts (apps/web)</h3></summary>

현재 `apps/web/package.json` 기준입니다.

- 개발: `pnpm --filter web dev`
- 린트: `pnpm --filter web lint`
- 타입체크: `pnpm --filter web typecheck`
- 테스트: `pnpm --filter web test`
- 빌드: `pnpm --filter web build`
- 스토리북: `pnpm --filter web storybook`
- 스토리북 빌드: `pnpm --filter web build-storybook`
- 포맷: `pnpm --filter web format`, `pnpm --filter web format:check`
- 아이콘 생성: `pnpm --filter web icons:gen`

</details>

<details>
  <summary><h3>🧷 Version Snapshot</h3></summary>

- Next.js: `16.1.1`
- React / ReactDOM: `19.2.3`
- TypeScript: `^5`
- TanStack Query: `^5.90.x`
- Vanilla Extract: `^1.18.x` (+ next/webpack plugin)
- Vitest: `^4.0.x`
- Storybook: `^10.1.x`
- Playwright: `^1.57.x`

</details>

---

## 🔗 Related Pages
- 🧾 [[CI/CD]]
- 🧱 [[Coding Convention]]
- 🧾 [[Commit Convention]]
- 📚 [[Storybook]]
- 🧵 [[Vanilla Extract Guide]]
