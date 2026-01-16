> 세모(Delta-front) 디자인 시스템/컴포넌트를 **문서화 + 검증**하기 위해 Storybook을 사용합니다.  
> 모든 스토리는 **Autodocs 기반**으로 작성하며, “재사용 가능한 API + 유지보수 가능한 문서”를 목표로 합니다.

<br />

[<img width="40%" alt="image" src="https://github.com/user-attachments/assets/ca880eda-ad38-446c-acd1-84a81f735a65" />](https://6958ed998a70eb8f766fada4-yclvlnzvvg.chromatic.com/?path=/story/foundations-logo--logo)

<br />


---

## ✅ 기본 원칙

- 스토리는 **Autodocs**를 기본으로 사용합니다.
- 문서 설명은 `meta.parameters.docs.description`에 작성합니다.
- 제목(`meta.title`)은 규칙에 맞게 **PascalCase**로 작성합니다.
- 스토리는 **해당 컴포넌트의 모든 Props 변형**을 포함합니다.
- 공통 컴포넌트는 **Shared/ComponentName**
- 페이지 하위 컴포넌트는 **PageName/ComponentName**
- 스토리 파일은 `*.stories.tsx`로 작성합니다.

---

## 🧭 Title 규칙 (필수)

### 1) 공통 컴포넌트(Shared)
- 형식: `Shared/ComponentName`
- 예시:
  - `Shared/Button`
  - `Shared/BottomSheet/BottomSheetFilter`
  - `Shared/TabBar`
  - `Shared/CardGraph/CardGraph01`

### 2) 페이지 하위 컴포넌트(Page scoped)
- 형식: `PageName/ComponentName`
- 예시:
  - `Home/ViewAllButton`
  - `Wrong/AnswerSection`
  - `Graph/WrongStatus`

> `Shared`, `Home`, `Wrong`, `Graph` 등 **각 세그먼트 이름도 PascalCase**로 작성합니다.  
> (ex. `my-page` 같은 kebab-case 금지 → `MyPage` 권장)

---

## 🧩 Autodocs 설정 규칙 (필수)

### Meta 기본 템플릿

- **`tags: ["autodocs"]`** 필수
- docs 설명은 **`parameters.docs.description.component`**에 작성
- 레이아웃 필요 시 `parameters.layout` 지정 (`centered`, `fullscreen`, `padded`)

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { ComponentName } from "./component-name";

const meta = {
  title: "Shared/ComponentName",
  component: ComponentName,
  tags: ["autodocs"],
  parameters: {
    layout: "centered",
    docs: {
      description: {
        component: [
          "컴포넌트 설명을 여기에 작성합니다.",
          "",
          "### 사용 시나리오",
          "- ...",
          "",
          "### 접근성",
          "- ...",
        ].join("\n"),
      },
    },
  },
} satisfies Meta<typeof ComponentName>;

export default meta;

type Story = StoryObj<typeof meta>;
````

---

## 🧷 Docs 작성 위치 가이드

### ✅ 작성 위치

* **컴포넌트 설명**: `meta.parameters.docs.description.component`
* **스토리 설명(변형별)**: 각 story의 `parameters.docs.description.story`
* **props 제어**: `argTypes` / `args`로 명확히 설정

### ❌ 금지(팀 규칙)

* docs 설명을 코드 중간/주석으로만 남기기
* Autodocs 없이 커스텀 문서만 쓰기
* title에 kebab-case / snake_case 사용

---

## 🎛️ Props 커버리지 규칙 (필수)

스토리는 **모든 Props 변형**을 반드시 포함합니다.

### 1) Variant / Size / Tone 등 모든 조합

* `variant`, `size`, `tone`, `shape` 등 옵션성 props는 최소 1개 이상 스토리로 분리

### 2) 상태값 포함

* `disabled`, `loading`, `active`, `selected`, `error`, `empty` 등 UI 상태 스토리 포함

### 3) Slot/children 포함

* `leftSlot`, `rightSlot`, `icon`, `children` 등 노출 방식이 달라지는 props는 스토리로 표현

### 4) Edge case 포함

* 긴 텍스트(overflow)
* 최소/최대 값(그래프, progress 등)
* 빈 배열/데이터 없음

---

## 🧪 권장 Story 구성 패턴

### 1) “대표 스토리 + 변형 스토리 + 인터랙션 스토리”

* `Default` : 가장 기본 형태
* `Variants` : 옵션별 변형
* `States` : disabled/loading/error/empty
* `WithSlots` : slot/children
* `Interaction` : 클릭/토글/탭 전환 등

---


## 🧱 예시 1) Shared 컴포넌트 스토리 템플릿 (모든 Props 포함)

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { useState } from "react";
import { TabBar } from "./tab-bar";
import type { TabItem } from "./types";

type Value = "A" | "B" | "C";

const meta = {
  title: "Shared/TabBar",
  component: TabBar,
  tags: ["autodocs"],
  parameters: {
    layout: "centered",
    docs: {
      description: {
        component: [
          "탭 전환 UI 컴포넌트입니다.",
          "",
          "### 언제 쓰나요?",
          "- 섹션 전환이 필요한 화면에서 사용합니다.",
          "",
          "### 접근성",
          "- role/aria-selected 등 탭 접근성을 준수합니다.",
        ].join("\n"),
      },
    },
  },
  argTypes: {
    tabs: { control: false },
    value: { control: false },
    onValueChange: { action: "onValueChange" },
    rightSlot: { control: false },
  },
} satisfies Meta<typeof TabBar>;

export default meta;
type Story = StoryObj<typeof meta>;

const TABS: readonly TabItem<Value>[] = [
  { value: "A", label: "A" },
  { value: "B", label: "B" },
  { value: "C", label: "C" },
];

export const Default: Story = {
  args: {
    tabs: TABS,
    value: "A",
    rightSlot: null,
  },
};

export const WithRightSlot: Story = {
  args: {
    tabs: TABS,
    value: "A",
    rightSlot: <button type="button">Action</button>,
  },
};

export const Interactive: Story = {
  render: (args) => {
    const [value, setValue] = useState<Value>("A");
    return <TabBar {...args} value={value} onValueChange={setValue} />;
  },
  args: {
    tabs: TABS,
    rightSlot: null,
  },
  parameters: {
    docs: {
      description: {
        story: "상태를 가진 인터랙션 예시입니다. 탭 전환 동작을 실제처럼 확인할 수 있습니다.",
      },
    },
  },
};
```

---

## 🧩 예시 2) Page 하위 컴포넌트 스토리 (페이지명/ComponentName)

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { ViewAllButton } from "./view-all-button";

const meta = {
  title: "Home/ViewAllButton",
  component: ViewAllButton,
  tags: ["autodocs"],
  parameters: {
    layout: "centered",
    docs: {
      description: {
        component: [
          "홈 화면에서 사용하는 '전체보기' 버튼입니다.",
          "",
          "### 사용 위치",
          "- Home > Graph Section",
        ].join("\n"),
      },
    },
  },
} satisfies Meta<typeof ViewAllButton>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {
  args: {
    onClick: () => {},
  },
};

export const Disabled: Story = {
  args: {
    onClick: () => {},
    disabled: true,
  },
};
```

---

## ✅ 리뷰 체크리스트 (스토리 작성자/리뷰어)

* [ ] `tags: ["autodocs"]` 적용
* [ ] `meta.title` 규칙 준수 (Shared/..., PageName/...)
* [ ] docs 설명이 `parameters.docs.description`에 존재
* [ ] 모든 props 변형 스토리로 커버 (variant/size/state/slot/edge)
* [ ] 접근성(aria/role/keyboard) 관련 설명 또는 스토리 포함
* [ ] 인터랙션 컴포넌트는 `Interactive` 스토리 제공


