이 문서는 우리 팀의 코드 품질과 유지보수성을 높이기 위한 기본 코딩 컨벤션을 정리합니다. 모든 신규/수정 코드는 본 규칙을 기본으로 따르며, 예외가 필요한 경우 PR에서 근거를 함께 남깁니다.

---

## 기본 원칙

TypeScript 기반으로 작성하고, 스타일은 Vanilla Extract(`.css.ts`)만 사용합니다. 절대 경로 import를 사용하며, index를 key로 쓰지 않습니다. `var` 키워드는 금지합니다.

또한 공통(shared) 코드는 특정 페이지/도메인에 강하게 의존하지 않도록 설계하여 결합도를 낮게 유지합니다. 전역 상태 접근이나 사이드 이펙트는 최소화하고, 필요 시 props/인터페이스로 주입해 교체 가능성을 확보합니다.

---

## 네이밍 컨벤션

| 대상 | 규칙 | 예시 |
|---|---|---|
| 폴더/파일명 | kebab-case | `bar-graph-01.tsx`, `use-bar-graph-motion.ts` |
| 컴포넌트/타입 | PascalCase | `BarGraph01`, `CardGraph01Props` |
| 변수/함수 | camelCase | `handleClick`, `isActive` |
| 상수 | BIG_SNAKE_CASE | `GRAPH_TABS`, `STATE_KEY` |
| Props 타입 | 컴포넌트명 + `Props` | `ButtonProps`, `AnswerSectionProps` |
| API 응답 타입 | `XXXResponse` | `GetUserListResponse` |
| 함수 접두사 | 의미에 맞는 접두사 사용 | `get/create/check/handle/is/has/can...` |
| TanStack Query 훅 | `use` + 행위 + 대상 + `Query/Mutation` | `useGetUserListQuery`, `usePostCommentMutation` |

---

## React 컴포넌트 규칙

컴포넌트는 접근성을 기본으로 고려합니다. 버튼/탭/다이얼로그 등 상호작용 요소는 적절한 role과 aria 속성을 제공하고, 클릭 가능한 요소는 키보드 조작 가능해야 합니다. 렌더 성능을 위해 불필요한 재렌더를 피하고, `useMemo`, `useCallback`, `React.memo`는 “효과가 명확한 경우에만” 적용합니다.

리스트 렌더링 시 key는 반드시 안정적인 식별자(id)를 사용합니다. `index` key는 금지합니다.

---

## 스타일링 규칙 (Vanilla Extract)

스타일은 반드시 `.css.ts`에서 정의하고, 디자인 토큰을 우선 사용합니다. 컴포넌트 상태나 타입 변화는 `recipe`와 `variant`로 표현하고, 불필요하게 중복되는 style 선언은 제거합니다. 반응형은 `@media`, `@container` 등을 사용하되, 동일 패턴이 반복되면 공통 상수/유틸로 승격합니다.

---

## Hooks 규칙

커스텀 훅은 파일명/함수명이 반드시 `use*`로 시작해야 합니다. 훅이 로딩/에러 상태를 다룬다면 호출부에서 상태를 명확히 구분할 수 있도록 설계합니다. 제네릭 훅은 타입 매개변수 기본값이 적절한지 검토하고, TanStack Query 훅은 네이밍 컨벤션(`use + 행위 + 대상 + Query/Mutation`)을 따릅니다.

---

## API 규칙

API 코드는 TanStack Query 통합을 전제로 작성하며, QueryKey Factory 사용을 권장합니다. 응답 타입은 제네릭/불변 데이터 기준으로 타입 안정성을 확보하고, 네이밍은 `HTTP메서드 + 명사` 형태를 따릅니다(`getUserList`, `postComment` 등). `async/await` 패턴은 프로젝트 내에서 일관되게 유지합니다.

---

## 라우팅 규칙

라우팅 구조는 중첩 레이아웃과 에러 경계를 적절히 활용합니다. 동적 import 기반 코드 스플리팅을 고려해 chunk 분리를 검토하고, 라우트 전환 시 상태 보존이 필요한 경우 전략을 명확히 합니다.

---

## 상수 규칙

상수는 BIG_SNAKE_CASE로 작성하고 `export const`로 내보냅니다. 의미 있는 이름을 사용하며, 리터럴은 `as const`로 타입을 좁혀 안정성을 확보합니다.

---

## 보안/성능 체크

민감한 값(API 키/시크릿 등)은 하드코딩하지 않고 환경 변수로 관리합니다. 외부 라이브러리를 추가할 때는 “왜 필요한지”와 “대체 가능성/교체 용이성”을 PR에 남깁니다. 성능 최적화 도구(`memo`, `useMemo`, `useCallback`)는 근거가 있는 곳에만 적용합니다.

---

## Storybook 규칙

스토리 파일은 가능한 한 props 변형을 충분히 커버하도록 작성합니다. 주요 variant, disabled/active 상태, edge case 값(빈 값/최대치/최소치 등)을 포함해 컴포넌트 사용 범위를 문서화합니다.

