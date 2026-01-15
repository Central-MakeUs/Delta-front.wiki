
> 로컬/CI/배포(Vercel)에서 **동일한 환경으로 개발/빌드/테스트가 가능하도록** 필요한 런타임/도구 버전과 환경변수(.env) 규칙을 정리합니다.


## ✅ Requirements

### Runtime / Package Manager
- **Node.js**: `>= 22.12.0`
- **pnpm**: `>= 9.0.0`
- Monorepo: **pnpm workspace 기반** (`cmc-apps`)

> `engines`에 명시된 버전을 기준으로 맞춰 주세요.  
> 로컬에서 버전이 다르면 `next build`, `tsc`, `vitest` 결과가 달라질 수 있습니다.

---

## 📦 Package Overview

### Root (`cmc-apps`)
- 주요 실행 스크립트
  - `pnpm web` → `apps/web` 개발 서버 실행
  - `pnpm build:web` → web 빌드
  - `pnpm lint:web` / `pnpm format:web`
  - `pnpm icons:gen` → web 아이콘 스크립트 실행
- Git hooks
  - `husky`, `lint-staged` 사용
  - staged 된 `*.{js,jsx,ts,tsx}`에 대해 `apps/app`, `apps/web` lint fix 수행

### Web (`apps/web`)
- Framework: Next.js (`next dev --webpack`, `next build --webpack`)
- Test: Vitest (`vitest run --passWithNoTests`)
- UI Docs: Storybook (`storybook dev -p 6006`)
- Styling: Vanilla Extract
- Data Fetching: TanStack Query
- HTTP: Axios

---

## 🔑 Environment Variables

환경변수는 **클라이언트 번들에 포함되는 값**이므로, 현재는 전부 `NEXT_PUBLIC_` prefix를 사용합니다.

### Required
| Key | Description | Example |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | API Base URL | `https://api.example.com` |
| `NEXT_PUBLIC_KAKAO_CLIENT_ID` | Kakao OAuth Client ID | `********` |
| `NEXT_PUBLIC_KAKAO_SCOPES` | Kakao OAuth scopes (comma-separated) | `profile_nickname,account_email` |

---

## 🗂️ .env 관리 규칙

- 로컬 개발은 **`.env`** 사용을 권장합니다.
- `.env`은 **커밋 금지**(gitignore 대상)
- env 변경 후에는 **dev 서버 재시작**이 필요합니다.

### `.env.example`
```bash
NEXT_PUBLIC_API_BASE_URL=
NEXT_PUBLIC_KAKAO_CLIENT_ID=
NEXT_PUBLIC_KAKAO_SCOPES=
````

---

## ▶️ Local Setup

### 1) Install

```bash
pnpm install
```

### 2) Run Web (dev)

```bash
pnpm web
# (= pnpm --filter web dev)
```

### 3) (Optional) Generate Icons

아이콘 스프라이트/매핑이 변경되었거나 에셋이 추가된 경우 실행합니다.

```bash
pnpm icons:gen
# (= pnpm -C apps/web icons:gen)
```

---

## 🧪 Quality Checks (Web)

```bash
pnpm lint:web
pnpm --filter web typecheck
pnpm --filter web test
pnpm build:web
```

---

## ☁️ Deployment (Vercel)

Vercel 프로젝트 설정에서 아래 환경변수를 등록해야 합니다.

* `NEXT_PUBLIC_API_BASE_URL`
* `NEXT_PUBLIC_KAKAO_CLIENT_ID`
* `NEXT_PUBLIC_KAKAO_SCOPES`

> Preview/Production이 서로 다른 API를 사용한다면, Vercel의 Environment 별로 값을 분리해서 등록하세요.

---

## 🧯 Troubleshooting

### env가 반영되지 않아요

* `next dev`는 실행 중 env 변경을 자동 반영하지 않는 경우가 많아서 **서버 재시작**이 필요합니다.

### Kakao OAuth가 redirect mismatch가 나요

* Redirect URI가 환경(origin)에 따라 달라질 수 있어요.
  Vercel(Preview/Prod)과 로컬 각각의 **redirect uri가 Kakao 개발자 콘솔에 등록**되어 있어야 합니다.



