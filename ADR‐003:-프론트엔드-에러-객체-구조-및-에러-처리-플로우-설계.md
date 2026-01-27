
## 상태 (Status)

* **Accepted**
* v1 기준 적용 완료
* v2에서도 확장 유지 예정

---

## 배경 (Context)

본 프로젝트에서는 인증, 회원가입, 공통 API 호출 등 다양한 도메인에서 발생하는 에러를 프론트엔드에서 일관되게 처리할 필요가 있었다.
단순히 API 에러를 그대로 throw 하거나 UI 단에서 개별적으로 처리하는 방식은, 도메인 확장 및 요구사항 증가 시 유지보수 비용이 급격히 증가할 가능성이 있다고 판단하였다.

이에 따라 에러를 단일 객체로 취급하는 방식이 아니라, **발생 위치와 의미에 따라 단계적으로 분리·정규화된 에러 흐름**을 설계하는 것을 목표로 하였다.

---

## 설계 목표 (Decision Drivers)

본 설계의 주요 목표는 다음과 같다.

* 에러를 단순히 “터뜨리고 처리하는 구조”가 아니라,
  **유형별로 명확히 분리하고 이후 유지보수와 확장이 가능한 구조**를 구성한다.
* 프론트엔드 전반에서 에러를 **일관된 방식으로 해석하고 대응**할 수 있도록 한다.
* API 계층과 UI 계층의 책임을 분리하여,
  UI에서는 “어떻게 보여줄지”에만 집중할 수 있도록 한다.

---

## 결정 내용 (Decision)

에러 처리는 다음과 같은 **다단계 구조**로 설계한다.

1. **API 계층**

   * 네트워크/HTTP/비즈니스 실패를 구분하여 `ApiError`로 정규화

```typeScript
export class ApiError<TData = unknown> extends Error {
  constructor(
    public httpStatus: number,
    public code: string,
    message: string,
    public data?: TData,
  ) {
    super(message);
    this.name = "ApiError";
  }
}
```


2. **도메인 매퍼 계층**

   * 공통 에러 또는 인증 도메인 에러로 변환
common -> CommonError
- error.mapper : mapAuthError

```TypeScript
export function mapAuthError(e: ApiError): AuthError {
  switch (e.code) {
    case "INVALID_REQUEST":
      return new AuthError(AUTH_ERROR_CODE.INVALID_PASSWORD, e.message);
    case "EMAIL_CONFLICT":
      return new AuthError(AUTH_ERROR_CODE.EMAIL_CONFLICT, e.message);
    case "NICKNAME_CONFLICT":
      return new AuthError(AUTH_ERROR_CODE.NICKNAME_CONFLICT, e.message);

    default:
      return new AuthError(AUTH_ERROR_CODE.UNKNOWN, "회원가입에 실패했습니다.", {
        expose: false,
      });
  }
}
```


3. **UI 계층**

   * 공통 토스트 처리
   * 특정 플로우(로그인/회원가입)에 한정된 폼 에러 처리

```typeScript
export interface UiError {
  readonly code: string;
  readonly expose: boolean;
  readonly userMessage: string;
}
```


---

## 결과 및 영향 (Consequences)

### 장점

* 에러 처리 흐름이 **계층별로 명확히 분리됨**
* 도메인 확장 시 새로운 에러 타입 추가가 용이
* UI는 에러의 “의미 해석”이 아닌 “표현”에 집중 가능
* 인증/비인증 영역 에러 처리 분리 가능

### 트레이드오프

* 초기 설계 및 구현 복잡도 증가
* 단순한 API 호출에 비해 코드량이 많아짐

---

## 논의 포인트 / 향후 검토 사항

* 현재 에러 객체 구조가 도메인 확장 시에도 충분히 유연한지
* 인증/비인증 영역 분리가 더 필요한 지점이 있는지
* 사용자 메시지 노출 정책(`expose`)을 더 세분화할 필요가 있는지

---

```mermaid
flowchart TD
  ApiFetch[apiFetch] -->|HTTP/비즈니스 실패| ApiError[객체 - ApiError]
  ApiFetch -->|네트워크 실패| RawError[Error/TypeError]

  ApiError --> MapCommon[mapCommonError]
  MapCommon -->|매핑됨| CommonError[객체 - CommonError]
  MapCommon -->|미매핑| ErrorMapper[errorMapper 도메인]

  RawError --> ErrorMapper
  ErrorMapper --> DomainError[객체 - AuthError 등]

  CommonError --> MutationError[mutation.error]
  DomainError --> MutationError
  RawError --> MutationError

  MutationError --> ToastEffect[useMutationErrorEffect]
  ToastEffect -->|expose !== false| Toast[ToastProvider.showToast]

```