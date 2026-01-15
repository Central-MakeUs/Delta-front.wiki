이 문서는 우리 프로젝트의 CI(지속적 통합)와 CD(지속적 배포) 흐름을 정리합니다. PR 단계에서 자동으로 코드 품질을 검증하고, 배포는 Vercel을 통해 운영합니다.

---

## CI (Continuous Integration)

CI는 GitHub Actions로 관리하며, `develop`, `main` 브랜치로 들어오는 Pull Request에서 자동으로 실행됩니다. PR이 생성되거나 업데이트될 때마다 lint/typecheck/test/build를 순서대로 수행해서, 머지 전에 “빌드 가능한 상태”인지 검증하는 목적입니다.

워크플로우는 동시에 여러 번 실행될 수 있는 상황을 고려해, 같은 PR(ref)에 대해서는 이전 실행을 취소하고 최신 실행만 남기도록 `concurrency` 설정을 적용합니다.

### 트리거

- `pull_request`
- 대상 브랜치: `develop`, `main`

### 수행 작업

- `pnpm install --frozen-lockfile`로 의존성을 고정된 상태로 설치합니다.
- `web` 앱을 대상으로 아래 작업을 수행합니다.
  - Lint
  - Typecheck
  - Test
  - Build

### GitHub Actions 워크플로우

```yaml
name: CI check

on:
  pull_request:
    branches: [develop, main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  web:
    name: web - lint / typecheck / test / build
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm

      - name: Install
        run: pnpm install --frozen-lockfile

      - name: Lint (web)
        run: pnpm --filter web lint

      - name: Typecheck (web)
        run: pnpm --filter web typecheck

      - name: Test (web)
        run: pnpm --filter web test

      - name: Build (web)
        run: pnpm --filter web build
```

---

## CD (Continuous Deployment)

배포는 Vercel을 통해 운영합니다. GitHub 레포지토리를 Vercel 프로젝트에 연결해두면, 특정 브랜치에 대한 푸시/머지를 기준으로 자동 배포가 수행됩니다.

우리는 브랜치 역할을 다음처럼 사용하므로, Vercel도 이에 맞춰 배포 흐름을 구성합니다.

* `main`: Production 배포 대상 브랜치
* `develop`: Preview(또는 Staging 용도) 배포 대상 브랜치
* PR 브랜치: PR 단위 Preview Deployment가 자동 생성됩니다.

즉, “GitHub Actions가 CD를 수행한다”기보다는, **Vercel이 GitHub 이벤트를 감지해 자동 배포를 수행하는 형태**로 운영 중입니다.

---

## 전체 흐름 요약

PR이 `develop` 또는 `main`으로 열리면 GitHub Actions CI가 먼저 코드 품질을 검사합니다. CI가 통과된 변경만 리뷰/승인을 거쳐 머지하며, 머지된 브랜치는 Vercel에서 자동으로 빌드/배포됩니다. 이 구조로 머지 이전에 문제를 조기에 발견하고, 머지 이후에는 배포가 자동으로 이어지도록 합니다.

---

## 운영

CI에서 실패가 발생하면 로그에서 어떤 단계(lint/typecheck/test/build)에서 실패했는지 먼저 확인하고, 로컬에서도 동일 명령어로 재현한 뒤 수정합니다. `--frozen-lockfile`을 사용하므로 lockfile 변경이 필요한 의존성 수정이 있다면 PR에 lockfile 업데이트가 포함되어야 합니다.