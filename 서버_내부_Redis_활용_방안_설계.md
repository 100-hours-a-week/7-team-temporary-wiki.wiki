# 서버 내부 Redis 활용 방안 설계

## 1. 문서 목적

이 문서는 서버 내부에서 Redis를 어떤 역할로 사용하는지, 각 데이터 구조가 어떤 기능을 위해 필요한지, 그리고 멀티 인스턴스 환경에서 실시간 채팅 이벤트를 어떻게 안정적으로 전파하는지 정리한 구현 기준 문서입니다.

이 문서를 보면 아래를 바로 판단할 수 있어야 합니다.
- 왜 Redis가 필요한가
- 어떤 Redis 키를 어디에 저장하는가
- REST/STOMP/Redis Pub/Sub가 어떤 순서로 동작하는가
- 입장/메시지/브로드캐스트 흐름이 어떻게 이어지는가
- 채팅 외에 Redis를 어디에 어떻게 활용하는가

## 2. Redis를 사용하는 이유

현재 서버는 멀티 인스턴스 환경입니다. 이 전제에서 Redis가 필요한 이유는 크게 두 가지입니다.

1. 상태 공유
- 로그인/토큰/소켓 세션 같은 상태를 인스턴스 로컬 메모리에만 두면, 다른 인스턴스가 그 상태를 알 수 없습니다.
- Redis에 저장하면 어떤 인스턴스에서도 동일한 상태를 조회할 수 있습니다.

2. 실시간 이벤트 전파
- 한 인스턴스에서 채팅방 입장 또는 메시지 저장이 발생해도, 실제 STOMP 세션은 다른 인스턴스에 붙어 있을 수 있습니다.
- Redis Pub/Sub를 통해 이벤트를 전체 인스턴스에 전파하고, 각 인스턴스가 자기 로컬 세션으로 다시 fan-out 해야 합니다.

정리:
- Redis = 공용 상태 저장소 + 인스턴스 간 실시간 이벤트 버스

## 3. Redis 활용 영역

Redis는 현재 크게 세 영역에서 사용됩니다.

1. 인증 상태 저장
- refresh token
- token version
- blacklist token
- 사용자별 device 목록

2. 소켓 세션 저장
- 어떤 사용자/기기(deviceId)가 어떤 STOMP 세션(sessionId)으로 연결되어 있는지 저장

3. 채팅 실시간 이벤트 전파
- 입장/메시지 같은 room 이벤트를 Pub/Sub로 전체 인스턴스에 전파

## 4. 인증 상태 저장 구조

### 4-1. Device Store

구현체:
- `RedisDeviceStore`

Redis 자료구조:
- `Set`

키 구조:
- `auth:devices:{userId}`

저장 값:
- `deviceId`

역할:
- 사용자가 어떤 기기들로 로그인해 있는지 추적
- 로그아웃/토큰 관리 범위를 기기 단위로 구분

### 4-2. Refresh Token Store

구현체:
- `RedisRefreshTokenStore`

Redis 자료구조:
- `String`

키 구조:
- `auth:refresh:{userId}:{deviceId}`

저장 값:
- refresh token

역할:
- 사용자/기기 단위 refresh token 저장
- 토큰 재발급 및 로그아웃 처리 기준

### 4-3. Token Version Store

구현체:
- `RedisTokenVersionStore`

Redis 자료구조:
- `String`

키 구조:
- `auth:token-version:{userId}`

저장 값:
- 정수 버전 값

역할:
- 토큰 일괄 무효화 버전 관리
- 강제 로그아웃/재로그인 정책 적용

### 4-4. Token Blacklist Store

구현체:
- `RedisTokenBlacklistStore`

Redis 자료구조:
- `String`

키 구조:
- 사용자 기준 키
- 토큰 해시 기준 키

역할:
- 로그아웃한 access token 무효화
- 만료 전까지 사용 금지 처리

참고:
- 토큰 원문은 key로 직접 쓰지 않고 해시를 사용해 노출 범위를 줄입니다.

## 5. 소켓 세션 저장 구조

구현체:
- `RedisSocketSessionStore`

Redis 자료구조:
- `String`

### 5-1. 세션 기준 키

키 구조:
- `socket:session:{sessionId}`

저장 값:
- `userId|deviceId|connectedAt`

역할:
- 특정 STOMP 세션이 어떤 사용자/기기인지 추적
- 연결 시각 메타까지 함께 저장해 세션 touch/정리 기준으로 활용

### 5-2. 사용자/기기 기준 키

키 구조:
- `socket:user-device:{userId}:{deviceId}`

저장 값:
- `sessionId`

역할:
- 기기당 1소켓 정책 검증
- 중복 세션 판단

### 5-3. 왜 auth의 device와 socket의 device를 분리하는가

둘은 같은 `deviceId`를 공유하지만, 저장 책임이 다릅니다.

1. auth device
- 로그인/토큰 상태 추적
- 상대적으로 장기 상태

2. socket device
- 현재 실시간 연결 상태 추적
- 연결 종료/재연결에 따라 자주 바뀌는 단기 상태

즉, 같은 식별자를 공유해도 저장 목적과 생명주기가 다르므로 분리하는 것이 맞습니다.

## 6. STOMP 연결과 Redis의 역할

현재 연결 방식은 다음과 같습니다.

1. FE가 `/ws` 또는 `/api/chat/ws`로 STOMP 연결
2. FE가 `/pub/handshake/connect`로 앱 레벨 인증 메시지 전송
3. 서버가 토큰/기기 검증 후 `RedisSocketSessionStore`에 세션 저장
4. 서버가 `/user/queue/handshake`로 `socket.connected` 또는 `socket.error` 응답

중요:
- WebSocket 업그레이드 시점은 인증을 강제하지 않습니다.
- 인증은 앱 레벨 `socket.connect` 이벤트에서 처리합니다.

이 구조가 필요한 이유:
- 브라우저 환경에서는 WebSocket 업그레이드 요청에 임의 커스텀 헤더를 붙이는 제약이 있습니다.
- 따라서 연결 후 첫 STOMP 메시지(payload)로 인증하는 방식이 구현 제약과 가장 잘 맞습니다.

## 7. 채팅 실시간 이벤트 전파 구조

### 7-1. 현재 채택 구조

Redis Pub/Sub 토픽:
- `chat:room-events`
- `chat:user-events`

이 토픽들은 FE용 채널이 아닙니다.
- FE는 Redis를 직접 구독하지 않습니다.
- 이 토픽들은 서버 인스턴스들끼리 내부 이벤트를 공유하기 위한 용도입니다.

역할:
- `chat:room-events`
  - 방 전체 브로드캐스트용
  - 예: `message.created`, `message.updated`, `message.deleted`, `participant.joined`, `participant.left`, `lastSeenUpdated`
- `chat:user-events`
  - 특정 사용자 세션 fan-out용
  - 예: `unreadChanged`, `room.updated`, `room.deleted`

### 7-2. 왜 계열별로 공통 토픽 1개를 쓰는가

초기 구현 기준으로는 room 계열, user 계열 각각 공통 토픽 1개가 더 단순합니다.

장점:
- 토픽 관리 단순
- subscribe/unsubscribe 관리 로직 최소화
- 인프라 코드 양이 적음

단점:
- 모든 인스턴스가 모든 room 이벤트를 받음
- 받은 뒤 `roomId`로 분기해야 함

현재 단계에서는 구현 단순성이 더 중요하므로:
- room 계열은 `chat:room-events`
- user 계열은 `chat:user-events`

처럼 역할별 공통 토픽을 채택합니다.

## 8. Pub/Sub 이벤트 포맷

Redis에 publish 하는 payload는 공통 envelope를 사용합니다.

구조:
```json
{
  "eventType": "participant.joined",
  "roomId": 10,
  "payloadJson": "{...}"
}
```

필드 설명:
- `eventType`: FE에 보낼 최종 이벤트명과 동일한 식별자
- `roomId`: 어떤 room으로 fan-out 할지 판단 기준
- `payloadJson`: 실제 STOMP payload JSON

이 구조를 쓰는 이유:
- subscriber가 `eventType`만 보고 바로 분기 가능
- `roomId`로 `/sub/room/{roomId}` destination을 결정 가능
- FE 명세에 이미 있는 이벤트명을 그대로 재사용 가능

## 9. 채팅방 입장 시나리오

### 9-1. 목적

채팅방 입장 시 아래를 모두 만족해야 합니다.

1. 참가자 레코드 생성
2. 입장 사실을 room 구독자에게 실시간 전파
3. 채팅창 이력에 시스템 메시지 저장
4. 멀티 인스턴스 환경에서도 동일 이벤트가 전파

### 9-2. 처리 순서

1. FE가 `POST /chat-rooms/{roomId}/participants` 호출
2. `ChatRoomCommandFacade.enterChatRoom(...)`
3. `ChatRoomParticipantService.createParticipant(...)`
4. participant 생성 성공 후 `ChatRoomParticipantEnteredEvent` 발행
5. `ChatRoomParticipantEnteredEventHandler`가 후행 처리
6. 시스템 메시지 저장
7. Redis Pub/Sub로 2개 이벤트 publish
   - `participant.joined`
   - `message.created`
8. 각 인스턴스의 subscriber가 수신
9. 각 인스턴스가 `/sub/room/{roomId}`로 STOMP fan-out

### 9-3. 왜 이벤트를 2개 보내는가

둘은 용도가 다릅니다.

1. `participant.joined`
- 참가자 목록/인원 갱신용
- UI에서 participantsCount 증가, 참여자 목록 추가

2. `message.created`
- 채팅창 이력 반영용
- 시스템 메시지 한 줄 표시

즉, “참가 상태 변경”과 “메시지 이력”은 성격이 달라서 둘 다 보내는 것이 맞습니다.

### 9-4. 시스템 메시지 저장 정책

입장 시스템 메시지는 일반 사용자 메시지와 구분해야 합니다.

저장 기준:
- `messageType = SYSTEM`
- `senderType = SYSTEM`
- `senderId = null`
- `content = "{nickname}님이 입장하였습니다."`

이렇게 하는 이유:
- 발신자가 실제 사용자 메시지가 아니라 시스템 생성 메시지임을 명확히 표현
- FE가 일반 메시지와 다른 렌더링 정책을 적용하기 쉬움

## 10. 채팅방 입장 시퀀스 다이어그램

```mermaid
flowchart TD
    FE1[FE] -->|REST POST chat room participants| FACADE[ChatRoomCommandFacade]
    FACADE -->|createParticipant| PARTICIPANT[ChatRoomParticipantService]
    PARTICIPANT -->|participant 생성| FACADE
    FACADE -->|publish ChatRoomParticipantEnteredEvent| HANDLER[ChatRoomParticipantEnteredEventHandler]
    HANDLER -->|createSystemMessage| MESSAGE[ChatMessageService]
    HANDLER -->|publish participant.joined| REDIS[Redis Pub/Sub\nchat:room-events]
    HANDLER -->|publish message.created| REDIS
    REDIS --> A[Instance A]
    REDIS --> B[Instance B]
    REDIS --> C[Instance C]
    A -->|STOMP room fan-out| FE2[FE]
    B -->|STOMP room fan-out| FE2
    C -->|STOMP room fan-out| FE2
```

## 11. 각 인스턴스의 subscriber 역할

구현체:
- `ChatRoomRealtimeSubscriber`

역할:
1. Redis `chat:room-events` 구독
2. message body를 `ChatRoomRealtimeEnvelope`로 역직렬화
3. `eventType` 기준으로 payload 타입 결정
4. `SimpMessagingTemplate`로 `/sub/room/{roomId}` 브로드캐스트

즉, subscriber는 “내부 Redis 이벤트 -> FE용 STOMP 이벤트” 변환기 역할입니다.

추가:
- room 이벤트는 `/sub/room/{roomId}` destination 기준 브로드캐스트이므로, 이 경로에서는 개별 `sessionId`를 Redis에서 찾지 않습니다.
- 반면 user 이벤트는 `RedisDeviceStore`와 `RedisSocketSessionStore`를 사용해 `userId -> deviceId -> sessionId`를 찾은 뒤 각 세션으로 직접 전송합니다.

구현체:
- `ChatUserRealtimeSubscriber`

역할:
1. Redis `chat:user-events` 구독
2. message body를 `ChatUserRealtimeEnvelope`로 역직렬화
3. `eventType` 기준으로 payload 타입 결정
4. `userId`를 기준으로 대상 사용자 확인
5. `RedisDeviceStore`에서 해당 사용자의 `deviceId` 목록 조회
6. `RedisSocketSessionStore`에서 각 `deviceId`의 `sessionId` 조회
7. 각 세션에 `/user/queue/user`로 STOMP 전송

즉, user subscriber는 “내부 Redis user 이벤트 -> 대상 사용자 세션 직접 fan-out” 역할입니다.

## 12. 현재 채택한 STOMP destination

### 12-1. 연결/인증
- send: `/pub/handshake/connect`
- receive: `/user/queue/handshake`

### 12-2. 개인 이벤트
- send: `/pub/user/subscribe`
- receive: `/user/queue/user`

### 12-3. 방 이벤트
- send:
  - `/pub/room/subscribe`
  - `/pub/room/unsubscribe`
  - `/pub/room/message`
- receive:
  - `/sub/room/{roomId}`

### 12-4. 입장 후 브로드캐스트
- `participant.joined` -> `/sub/room/{roomId}`
- `message.created` -> `/sub/room/{roomId}`

## 13. 운영상 주의사항

### 13-1. 이벤트 유실을 완전히 막는 구조는 아님

현재 구조는
- 빠른 fan-out
- 구현 단순성
에 초점을 둡니다.

완전한 재처리/내구성이 필요해지면 고려할 것:
- Kafka migration
- Outbox 패턴

## 14. 채팅 메시지 전송 멱등 처리 구조

### 14-1. 왜 별도 멱등 계층이 필요한가

채팅 메시지 전송은 아래 상황에서 같은 요청이 짧은 시간 안에 다시 들어올 수 있습니다.

1. 소켓 전송 후 ACK 누락
2. 소켓 재연결 직후 동일 payload 재전송
3. 소켓 실패 후 REST fallback 호출
4. FE 재시도 로직의 중복 호출

이때 같은 메시지가 두 번 저장되면 다음 문제가 바로 발생합니다.

1. 채팅 메시지 중복 생성
2. `message.created` 중복 브로드캐스트
3. `unreadChanged` 과다 전파
4. 같은 메시지가 여러 번 보이는 UI 오류

따라서 메시지 전송은 짧은 시간 동안의 중복 요청을 별도로 막아야 합니다.

### 14-2. 왜 DB가 아니라 Redis를 사용하는가

현재 멱등 처리의 목적은 "영구 중복 방지"가 아니라 "짧은 재전송 구간 보호"입니다.

이 목적에는 Redis가 더 적합합니다.

이유:

1. 단기 보호가 목적이다
- 같은 요청은 보통 수 초 ~ 1분 안에 다시 들어옵니다.
- 장기 보관이 필요하지 않습니다.

2. 원자적 선점이 필요하다
- 최초 요청만 처리하고 나머지는 중복으로 판단해야 합니다.
- Redis의 `SET NX EX` 패턴이 이 목적에 적합합니다.

3. 메시지 엔티티를 오염시키지 않는다
- `idempotencyKey`는 메시지 도메인 데이터가 아니라 요청 추적 정보입니다.
- `ChatMessage`에 직접 넣기보다 별도 Redis 계층으로 두는 편이 더 명확합니다.

4. TTL 기반 자동 정리가 가능하다
- 만료 시간이 지나면 자동 정리되므로 별도 청소 배치가 필요 없습니다.

### 14-3. TTL 정책

현재 기본 TTL은 **1분**입니다.

이 값의 의미:

1. 1분 안에 같은 `idempotencyKey`로 같은 요청이 다시 오면 중복 요청으로 본다
2. 1분이 지나면 새 요청으로 본다

1분으로 잡은 이유:

1. 소켓 ACK 누락 -> REST fallback 구간을 커버하기에 충분하다
2. 너무 길지 않아 실제 신규 요청을 오래 묶지 않는다
3. 모바일/네트워크 재시도 윈도우를 과도하지 않게 방어할 수 있다

### 14-4. Redis 키 구조

키:

```text
chat:message:idempotency:{userId}:{roomId}:{idempotencyKey}
```

예:

```text
chat:message:idempotency:1:10:550e8400-e29b-41d4-a716-446655440000
```

이 구조를 쓰는 이유:

1. 사용자 단위 요청을 분리하기 쉽다
2. 방 단위 요청을 분리하기 쉽다
3. 운영 중 key만 봐도 디버깅이 쉽다

### 14-5. 저장 상태

현재 멱등 저장 상태는 두 가지만 사용합니다.

1. `PROCESSING`
- 최초 요청이 선점된 상태
- 아직 최종 결과(`messageId`, `sentAt`)가 확정되지 않음

2. `SUCCEEDED`
- 메시지 저장이 정상 완료된 상태
- 이후 같은 요청이 오면 이 결과를 그대로 반환 가능

Redis 값 형식:

```text
{status}|{messageId}|{sentAt}
```

예:

```text
PROCESSING||
SUCCEEDED|210|2026-01-13T10:10:10+09:00
```

### 14-6. 처리 순서

#### 최초 요청

1. 서버가 `idempotencyKey`를 읽는다
2. Redis에 `PROCESSING` 상태로 선점한다
3. 선점 성공 시 실제 메시지 저장 로직을 진행한다
4. 저장 성공 후 `SUCCEEDED`와 결과값(`messageId`, `sentAt`)을 기록한다
5. 응답을 반환한다

#### 동일 요청 재진입

1. 서버가 Redis key를 조회한다
2. `SUCCEEDED`면 기존 결과를 그대로 반환한다
3. `PROCESSING`이면 이미 처리 중인 요청으로 본다

현재 권장 해석:

1. REST fallback은 `409 CONFLICT` 또는 기존 결과 반환 정책으로 수렴
2. 소켓 경로는 `message.duplicate`와 같은 기존 결과 응답으로 수렴

### 14-7. Redis 저장소 구현 기준

현재 구현 기준 클래스:

- `RedisChatMessageIdempotencyStore`

역할:

1. `reserve(...)`
- 최초 요청 선점

2. `find(...)`
- 현재 상태 조회

3. `markSucceeded(...)`
- 저장 성공 결과 기록

현재 구현에서는 저장소가 실제 메시지 전송 REST/소켓 공통 경로에 연결되어 있습니다.

즉:
- 소켓 `message.send`
- REST fallback `POST /chat-rooms/{roomId}/messages`

모두 같은 멱등 저장소를 사용해 ACK 누락/중복 재시도 시 기존 결과로 수렴합니다.

### 14-8. 시나리오 예시

#### 소켓 전송 후 ACK 누락

1. FE가 소켓으로 메시지를 전송한다
2. 서버는 메시지를 저장하고 Redis에 `SUCCEEDED`를 기록한다
3. FE는 ACK를 못 받아 실패로 오인한다
4. FE가 같은 `idempotencyKey`로 REST fallback을 호출한다
5. 서버는 Redis에서 기존 성공 결과를 읽고 중복 저장 없이 기존 결과를 반환한다

#### 같은 요청이 동시에 두 번 도착

1. 첫 요청이 `PROCESSING` 선점 성공
2. 두 번째 요청은 같은 key를 선점하지 못함
3. 서버는 새 저장을 하지 않고 기존 처리 상태 또는 최종 결과로 수렴시킨다
