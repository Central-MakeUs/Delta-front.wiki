우리 레포는 `commitlint`로 커밋 메시지를 검사하며 Conventional Commits 규칙을 기반으로 합니다.

현재 설정:

* `extends: @commitlint/config-conventional`
* 허용 type: `feat | fix | docs | style | test | chore | build | refactor`
* subject의 대소문자 규칙은 강제하지 않음 (`subject-case: [0]`)

---

## 기본 형식 (괄호/스코프 사용 안 함)

```
<type>: <subject>
```

* `type`은 반드시 아래 허용 목록 중 하나여야 합니다.
* `subject`는 변경 내용을 한 줄로 요약합니다.

---

## Type 목록

| Type | 의미 | 예시 |
|---|---|---|
| ✨ `feat` | 기능 구현 / 신규 기능 추가 | `feat: 홈 그래프 모션 추가`<br/>`feat: 카카오 로그인 콜백 처리 추가` |
| 🐛 `fix` | 버그 수정 | `fix: 스플래시가 로그인 리다이렉트 후 다시 뜨는 문제 수정`<br/>`fix: 그래프 탭 전환 시 모션 미적용 문제 수정` |
| 📝 `docs` | 문서 수정 (README/Wiki/PR, ISSUE 템플릿 등) | `docs: PR 템플릿 추가` |
| 🎨 `style` | 포맷/스타일 변경(동작 변화 없음) | `style: import 정렬 및 포맷 정리` |
| ✅ `test` | 테스트 추가/수정 | `test: 그래프 유틸 테스트 추가` |
| 🧹 `chore` | 설정/잡무(기능과 직접 관련 없음) | `chore: husky 설정 추가`<br/>`chore: 의존성 업데이트` |
| 🏗️ `build` | 빌드/번들/배포 관련 변경 | `build: next 빌드 설정 수정` |
| ♻️ `refactor` | 리팩토링(동작 변화 없이 구조 개선) | `refactor: bar graph 모션 로직 훅으로 분리` |


---

## Subject 작성 가이드

커밋 메시지는 “무엇을 했는지”가 한 줄로 바로 읽히게 씁니다.

* 너무 짧게 쓰지 않기 (`fix: bug` ❌)
* 변경 지점을 추측하게 하지 않기 (`feat: update` ❌)
* 가능하면 결과/대상 포함하기 (`fix: 홈 진입 시 그래프 모션 미동작 수정` ✅)

---

## 예시

```
feat: 오답 상세에서 정답 보기 인터렉션 추가
fix: 첫 진입 시 BarGraph01 모션이 안 도는 문제 수정
refactor: 그래프 모션 관련 유틸 분리
docs: CI/CD 위키 페이지 추가
chore: commitlint 규칙 추가
build: pnpm workspace 설정 수정
style: 린트 규칙에 맞게 포맷 정리
test: auth 콜백 테스트 케이스 추가
```
