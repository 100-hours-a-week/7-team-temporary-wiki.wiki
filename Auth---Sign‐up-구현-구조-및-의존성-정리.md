
## 문서 목적

이 문서는 **회원가입(Sign-up) 도메인 구현 과정에서의 구조 설계와 의존성 흐름**을 기록한다.
**구현 중 내려진 구조적 판단과 그 의도**를 명확히 남기는 것을 목적으로 한다.

---

## 범위

* 대상 도메인: Auth / Sign-up
* 대상 레이어:

  * app (라우팅 어댑터)
  * pages (화면 조합)
  * features (회원가입 유스케이스)
  * shared (공통 검증 규칙)

---

## 전체 구조 요약

회원가입 도메인은 **다음과 같은 단방향 의존성 흐름**을 따른다.

```
app → pages → features(ui → model) → shared
```

* 상위 레이어는 하위 레이어만 참조한다.
* 하위 레이어에서 상위 레이어로의 역참조는 허용하지 않는다.

---

## 의존성 플로우

```mermaid
flowchart LR
  APP[app/public/sign-up/page.tsx]

  subgraph PAGES[src/pages/auth/sign-up/ui]
    PAGE[SignUpPage.tsx]
  end

  subgraph UI[src/features/auth/sign-up/ui]
    UI_INDEX[index.ts]
    CONTAINER[SignUpFormContainer.tsx]
    FORM[SignUpForm.tsx]
  end

  subgraph MODEL[src/features/auth/sign-up/model]
    HOOK[useSignUpForm.ts]
    SCHEMA[schema.ts]
    TYPES[types.ts]
  end

  subgraph VALIDATION[src/shared/validation]
    VAL_INDEX[index.ts]
    EMAIL[email.ts]
    PASSWORD[password.ts]
    NICKNAME[nickname.ts]
    GENDER[gender.ts]
    BIRTH[birth.ts]
    DAYEND[dayEndTime.ts]
    PROFILE[profileImage.ts]
    RULES[inputRules.ts]
  end

  APP --> PAGE
  PAGE --> UI_INDEX
  UI_INDEX --> CONTAINER
  CONTAINER --> FORM
  CONTAINER --> HOOK

  FORM --> TYPES
  HOOK --> SCHEMA
  HOOK --> TYPES

  SCHEMA --> VAL_INDEX
  VAL_INDEX --> EMAIL
  VAL_INDEX --> PASSWORD
  VAL_INDEX --> NICKNAME
  VAL_INDEX --> GENDER
  VAL_INDEX --> BIRTH
  VAL_INDEX --> DAYEND
  VAL_INDEX --> PROFILE
  VAL_INDEX --> RULES
```

---




## 레이어별 책임

#### app : `app/public/sign-up/page.tsx`

* 라우팅 엔트리 역할만 수행한다.
* 실제 화면 로직이나 상태를 포함하지 않는다.


#### pages : `src/pages/auth/sign-up/ui/SignUpPage.tsx`

* 화면 단위 진입점 역할을 수행한다.
* 레이아웃 및 feature 조합만 담당한다.
* 폼 상태, 검증, 비즈니스 로직을 포함하지 않는다.

#### features / auth / sign-up / ui

* 회원가입 UI를 구성하는 컴포넌트들을 관리한다.
* Container / Presentational 컴포넌트를 분리한다.

- `SignUpFormContainer.tsx`
  * 폼 훅(`useSignUpForm`)을 연결
  * UI 컴포넌트에 props 전달
* `SignUpForm.tsx`

  * 입력 필드 및 에러 UI 렌더링
  * 비즈니스 로직 없음

#### features / auth / sign-up / model

* 회원가입 유스케이스의 핵심 로직을 담당한다.
* 폼 상태, 검증 흐름, submit 가능 여부 계산을 한 곳에 집중시킨다.

- `useSignUpForm.ts`
  * React Hook Form 기반 폼 상태 관리
  * 검증 트리거 및 submit 가능 여부 계산
* `schema.ts`

  * Zod 기반 스키마
  * 필드별 검증 규칙 조합
* `types.ts`

  * 회원가입 폼 모델 및 DTO 타입 정의


#### shared / validation

* 도메인에 종속되지 않는 **공통 검증 규칙**을 관리한다.
* 단일 값 → boolean 형태의 순수 검증 로직만 포함한다.
* schema에서는 이 규칙들을 조합하여 사용한다.

**구성**

* `email.ts`
* `password.ts`
* `nickname.ts`
* `gender.ts`
* `birth.ts`
* `dayEndTime.ts`
* `profileImage.ts`
* `inputRules.ts`
* `index.ts` (배럴 export)

---

## 설계 의도 요약

* pages 레이어에는 화면 조합 책임만 둔다.
* 회원가입 폼의 상태 및 검증 흐름은 feature/model로 집중시킨다.
* schema는 검증 로직을 직접 구현하지 않고, shared/validation 규칙을 조합한다.
* 공통 검증 규칙은 shared 레이어에서 재사용 가능하도록 분리한다.
* 전체 구조는 FSD 단방향 의존성 규칙을 준수한다.

---

## 참고

* 프론트엔드 개발 표준 구조 설계
* Auth 도메인 테크 스펙