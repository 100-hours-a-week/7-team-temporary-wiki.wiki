# 채팅 메시지 전송 FE 가이드

## 1. 목적
- 채팅방 내부에서 메시지를 전송할 때 FE가 따라야 하는 기본 흐름을 정리한다.
- 현재 합의된 구조는 `WS 우선 전송 + REST fallback` 이다.
- 이 문서는 API/이벤트 명세 자체가 아니라, **FE 구현 가이드**를 위한 문서다.

---

## 2. 기본 원칙

1. 채팅방 내부에서는 **WebSocket 전송이 기본 경로**다.
2. WebSocket 전송 실패 시에만 **REST fallback**을 사용한다.
3. 같은 메시지의 재시도에는 **동일한 `idempotencyKey`** 를 사용해야 한다.
4. FE의 성공 기준은 **서버 저장 성공 응답**이다.
5. room fan-out 성공 여부와 재시도는 BE 책임이다.
6. STOMP 기준으로 send destination 과 subscribe channel 을 구분해야 한다.

---

## 3. FE가 알아야 하는 핵심 개념

### 3-1. `idempotencyKey`

- 메시지 전송 1건을 식별하는 FE 생성 키
- UUID 권장
- 같은 메시지를 재시도할 때는 **절대 새 키를 만들면 안 된다**

예:
- 첫 WS 전송: `idempotencyKey = abc-123`
- ACK timeout 후 REST fallback: `idempotencyKey = abc-123` 그대로 사용

### 3-2. 전송/수신 경로

- STOMP connect: `/ws` endpoint 에 `CONNECT` frame 전송
- STOMP connect header: `accessToken`, `deviceId`
- STOMP 연결 성공: `CONNECTED` frame 수신
- 앱 레벨 연결 완료 수신: `/user/queue/handshake` 의 `socket.connected`
- message send: `/pub/room/message`
- 발신자 성공 응답 수신: `/user/queue/room`
- 수신자 메시지 구독: `/sub/room/{roomId}`

### 3-3. 헤더 사용 원칙

- `accessToken`, `deviceId`는 기본적으로 **STOMP CONNECT frame 의 native header** 로 전달한다.
- 메시지 payload에는 비즈니스 데이터만 넣는다.
- 즉, 인증 정보는 header, 메시지 내용은 body로 분리한다.

### 3-4. 발신자 기준 성공 신호

현재 권장 기준:
- `message.sendAccepted`를 **발신자 기준 성공 신호**로 본다.

이유:
- `message.sendAccepted`는 “서버가 저장을 완료했고, 발신자 요청을 정상 반영했다”는 의미
- `message.created`는 수신자에게 fan-out되는 room 이벤트 성격이 더 강하다.

즉:
- `Accepted = 발신자 성공`
- `Created = 수신자 수신 이벤트`

---

## 4. 기본 전송 흐름

### 4-1. 정상 흐름

1. FE가 로컬 임시 메시지 생성
   - 상태: `SENDING`
2. FE가 `/pub/room/message` 로 `message.send` 이벤트를 전송
   - payload에 `idempotencyKey`, `roomId`, `messageType`, `content`, `imageKeys`
3. 서버가 메시지 저장에 성공하면 `/user/queue/room` 채널로 `message.sendAccepted` 반환
4. FE는 해당 응답으로 임시 메시지를 실제 `messageId` 기반 메시지로 치환
   - 상태: `SENT`
5. 이후 room fan-out은 BE가 후속 처리

---

## 5. 실패 시 흐름

### 5-1. REST fallback을 써야 하는 경우

아래 중 하나면 fallback 가능:

1. 소켓이 이미 끊겨 있음
2. `message.send` 전송 자체 실패
3. `message.sendRejected`가 아니라 **ACK timeout**
4. `message.sendFailed`에서 `retryable = true`

### 5-2. REST fallback 시 규칙

1. 같은 `idempotencyKey` 사용
2. 동일 payload 유지
3. REST 성공 응답의 `messageId` 기준으로 최종 UI 수렴

### 5-3. 재시도하면 안 되는 경우

1. `message.sendRejected`
   - 예: 권한 없음, payload 형식 오류
2. `retryable = false`
3. 사용자가 직접 전송 취소

---

## 6. FE 상태 관리 권장

메시지 UI 상태 예시:

1. `SENDING`
- 아직 최종 성공 아님
- 로컬 임시 메시지 상태

2. `SENT`
- `message.sendAccepted` 또는 REST 성공 응답 수신으로 최종 성공

3. `FAILED_RETRYABLE`
- fallback 가능

4. `FAILED_FINAL`
- 재시도 불가

### 권장 UI

- `SENDING`: 흐린 표시/스피너
- `FAILED_RETRYABLE`: 재시도 버튼
- `FAILED_FINAL`: 오류 표시 + 수정 유도

---

## 7. 중복 요청 대응

### 7-1. 왜 중복이 생기는가

아래 케이스가 가장 흔함:

1. WS 요청은 서버에 도달
2. FE는 ACK를 못 받음
3. FE가 실패로 판단
4. 같은 메시지를 REST fallback 전송

즉, 실제로는 **서버에 2번 도착할 수 있다**.

### 7-2. FE가 해야 할 일

- 이 상황을 “중복 전송 버그”로 보지 말고, **의도된 복구 흐름**으로 이해해야 한다.
- 다만 FE는 반드시:
  - 같은 `idempotencyKey`
  - 같은 논리 메시지
로 재시도해야 한다.

### 7-3. 서버가 중복으로 판정한 경우

서버는:
- 새 메시지를 만들지 않고
- 기존 `messageId`를 반환할 수 있다.

FE는:
- 이를 정상 성공으로 간주하고
- 기존 임시 메시지를 해당 `messageId`에 매핑하면 된다.

---

## 8. 이벤트별 FE 처리 기준

## 8-1. `message.send`
- FE -> Server
- 기본 전송 경로
- send destination: `/pub/room/message`

## 8-2. `message.sendAccepted`
- “서버가 저장까지 완료했다”는 의미
- 발신자는 이 응답을 받으면 성공 처리 가능
- `messageId`, `sentAt` 등 서버 확정값으로 로컬 메시지 갱신
- 수신 채널: `/user/queue/room`

## 8-3. `message.sendRejected`
- 즉시 실패
- 재시도 금지
- 사용자에게 오류 메시지 표시

## 8-4. `message.sendFailed`
- 일시 실패
- `retryable = true`면 REST fallback 가능

## 8-5. `message.duplicate`
- 같은 요청이 이미 처리됨
- 서버가 기존 결과를 재전달한 것
- FE는 이를 정상 성공으로 간주
 - 기존 `messageId` 기준으로 로컬 상태를 `SENT`로 수렴

## 8-6. `message.created`
- 수신자에게 전달되는 room fan-out 이벤트
- 발신자에게는 필수 성공 신호가 아님
- 발신자에게 도착하더라도 보통 무시하거나 보조 동기화용으로만 사용
- 수신 채널: `/sub/room/{roomId}`

---

## 9. 로컬 메시지 매핑 규칙

FE는 아래 맵핑이 필요하다.

- 임시 메시지 키: `idempotencyKey`
- 실제 서버 메시지 키: `messageId`

권장:

1. 전송 시 로컬 임시 메시지를 `idempotencyKey`로 관리
2. `message.sendAccepted`, REST 성공 응답, 또는 duplicate 결과 수신 시
   - 같은 `idempotencyKey`를 찾고
   - `messageId`로 치환

이 과정을 통해:
- WS 성공
- REST fallback 성공
- duplicate 응답
모두 같은 UI 결과로 수렴시킬 수 있다.

---

## 10. ACK timeout 권장 기준

- 초기 권장: `2초 ~ 3초`

의미:
- 이 시간 안에 `message.sendAccepted` 또는 명시적 성공 신호가 없으면
- FE는 전송 실패 가능성을 의심하고 fallback을 검토한다.

주의:
- timeout은 “실패 확정”이 아니라 “복구 경로 진입 조건”이다.
- 실제 서버에서는 이미 처리 중일 수 있다.

---

## 11. 재연결 중 전송 주의사항

1. 재연결 직후 즉시 대량 재전송 금지
2. 미완료 메시지는:
   - 이미 `SENDING` 상태인지
   - fallback이 이미 나갔는지
   - duplicate 응답이 왔는지
를 먼저 확인해야 한다.

권장:
- 전송 큐를 두고
- reconnect 후 순차적으로 상태 확인/재전송

---

## 12. 재연결 가이드

### 12-1. 재연결이 필요한 경우

1. 네트워크 일시 단절
2. 서버 재시작/배포
3. heartbeat timeout
4. 토큰 재발급 성공 직후
5. 앱/브라우저가 다시 활성화된 경우

### 12-2. 재연결이 필요 없는 경우

1. 명시적 로그아웃
2. 토큰 재발급 실패
3. 강제 로그아웃
4. 서버가 영구 종료 사유를 반환한 경우

### 12-3. 재연결 정책

- 즉시 1회 재시도
- 이후 지수 백오프:
  - `1s -> 2s -> 4s -> 8s -> 16s -> 최대 30s`
- `jitter` 권장

### 12-4. `jitter`란?

- 재연결 시도 간격에 **작은 랜덤 지연**을 추가하는 것이다.
- 목적:
  - 여러 클라이언트가 동시에 같은 시점에 재연결하지 않게 분산
  - 재시도 폭주(thundering herd) 완화

예:
- 기본 4초 재시도라면
- 실제 전송은 `3.7초`, `4.3초`처럼 약간 랜덤하게 분산

### 12-5. 종료 코드별 FE 처리

1. `TOKEN_EXPIRED`
- `/token` 재발급 후 재연결

2. `UNAUTHORIZED`
- 재로그인 필요

3. `SERVER_RESTART`
- 자동 재연결 가능

4. `DUPLICATE_SESSION`
- 정책에 맞춰 현재 세션 종료 또는 재연결 중단

5. `LOGOUT`
- 재연결 금지

### 12-6. 재연결 성공 후 FE가 할 일

1. 개인 채널 재구독
2. 필요한 room 채널 재구독
3. 미완료 메시지 상태 점검
4. 필요 시 REST 재동기화(메시지 목록 / unread)

---

## 13. 추천 구현 체크리스트

FE에서 구현해야 할 것:

1. `idempotencyKey` 생성
2. 로컬 임시 메시지 상태 관리
3. ACK timeout 타이머
4. REST fallback 분기
5. duplicate 응답 수렴 처리
6. `message.sendAccepted` 또는 REST 성공 응답 기준 최종 성공 반영
7. reconnect 시 미완료 메시지 정리

---

## 14. 한 줄 정리

- **WS가 기본 전송 경로**
- **REST는 fallback**
- **성공/실패/중복 판별의 핵심은 `idempotencyKey`**
- **FE는 `message.sendAccepted` 또는 REST 성공 응답을 기준으로 수렴하면 된다**
- **메시지 전송은 WS우선, RestFallback을 활용하고, 메시지 수정,삭제의 경우 rest요청으로 수정 및 다른 사용자에게 ws통해 fan-out 전략을 활용한다.**
- **전송의 경우 가장 빈번하게 일어나는 작업이기때문에 WS를 우선적으로 처리 후 fallback 구조를 가지도록했으며, 수정과 삭제의 경우 앞선 전송에 비해 횟수가 현저히 적다고 판단해 rest 우선 처리 후 전 사용자에게 fan-out하는 전략을 활용한다.**
