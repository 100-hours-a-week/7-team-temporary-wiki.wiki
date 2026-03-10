# WebRTC 비디오 송출 설계 (V3)

## 1. 목표와 전제
- 목표: 기존 채팅방(`OPEN_CHAT`) 기반으로 최대 10명 카메라 송출 지원
- 전제:
  - 방 생성 API는 기존 재사용, `type`은 `CAM_STUDY` 사용
  - 사용자는 CAM_STUDY 방 생성 가능
  - CAM_STUDY 최대 인원은 10명
  - 참여자는 `cameraEnabled=true`인 경우에만 publish(송출)
  - 기존 STOMP(`/ws`, `/pub`, `/sub`)는 시그널링 채널로 활용
  - 백엔드(Sprint 범위): 룸/참여자 상태 관리, 시그널링 중계, 인증/권한, 관측성
  - **미디어 서버는 Self-hosted LiveKit(Private VPC)로 운영(확정)**
  - **직접 WebRTC 엔진 구현은 지양하고, 검증된 라이브러리/SDK 우선**

## 1.1 설계 원칙
- 원칙 1: 미디어 라우팅/ICE/TURN/스케일링은 **Self-hosted LiveKit SFU**에 위임
- 원칙 2: 백엔드는 토큰 발급/권한/상태 동기화에 집중

## 2. WebRTC 방식 3가지 비교

### 2.1 Mesh (Peer-to-Peer)
- 구조: 모든 참여자가 서로 직접 연결
- 장점: 서버 미디어 비용 거의 없음
- 단점: N명일 때 연결 수가 급증(`N*(N-1)/2`), 업로드 대역폭/CPU 급증
- 10명 기준: 사실상 모바일/일반 브라우저에서 비권장

### 2.2 MCU (Multipoint Control Unit)
- 구조: 서버가 디코드/믹싱/인코드 후 단일 스트림 배포
- 장점: 클라이언트 부담 최소, 레이아웃 제어 쉬움
- 단점: 서버 비용/지연/운영 복잡도 매우 큼
- 10명 기준: 초기 도입 과투자

### 2.3 SFU (Selective Forwarding Unit)
- 구조: 각 참여자가 서버(SFU)로 1회 송신, SFU가 구독자에게 전달
- 장점: 품질/확장성/운영 난이도 균형이 가장 좋음
- 단점: SFU 운영 필요(포트/ICE/TURN)

## 3. 결정안
- **SFU 기반** 구현
- 후보: LiveKit / Janus / mediasoup(자체)
- 확정: **Self-hosted LiveKit (Private VPC)**
  - 이유: 내부망 통신 경로 통제, 보안/운영 정책 정합성, 기존 private 환경과 일치

## 4. 각 파트별 역할
- BE 서버(현재 Spring):
  - 방 권한 검증
  - WebRTC 세션 토큰 발급
  - 참여/퇴장/카메라 상태 소스 오브 트루스
  - STOMP 이벤트 브로드캐스트(입장,카메라 on/off,오류)
- Self-hosted LiveKit Media Server:
  - 실제 미디어 라우팅(SFU), ICE/TURN, 세션 관리
  - 방 단위 확장/관측/장애복구를 우리 인프라에서 운영
- Redis:
  - 멀티 인스턴스 이벤트 fan-out

## 4.1 컴포넌트 책임 분리
- `ChatRoomCommandFacade`:
  - 방 입장/퇴장, camera 상태 변경, 권한 검증
- `WebRtcTokenFacade`:
  - LiveKit roomName 규칙 생성
  - LiveKit access token 발급
  - 발급 전 `participantActive && roomType==CAM_STUDY` 검증
- `WebRtcEventFacade`(신규):
  - STOMP 브로드캐스트(`video.*`)
  - 멀티 인스턴스면 Redis pub/sub 사용
- LiveKit:
  - ICE/TURN, publish/subscribe, 트랙 품질 제어
- FE:
  - BE 토큰 발급 API 호출 후 LiveKit SDK 연결
  - camera on/off 시 기존 API + SDK 트랙 enable/disable 동시 처리

## 5. 방 타입/정책
- `ChatRoomType.CAM_STUDY` 사용
- 입장 정책:
  - 기존 `chat_room_participant` 재사용
  - `camera_enabled=true`면 publish 허용
  - `false`면 시청자(join only)
- 하드 리밋:
  - `maxParticipants <= 10` (CAM_STUDY 생성 시 강제)
- 방 생명주기:
  - 활성 참여자 수가 0명이 되면 방 삭제 처리
  - 활성 참여자가 1명이고 카메라만 OFF인 경우 방은 유지

## 6. API 설계 (백엔드)

### 6.1 방 생성 (기존 확장)
- `POST /chat-rooms`
- 요청: 기존 + `type=CAM_STUDY`
- 응답: 기존 유지 + `participantId` 유지

### 6.2 WebRTC 접속 토큰 발급
- `POST /chat-rooms/{roomId}/webrtc/token`
- 요청:
```json
{
  "publish": true,
  "subscribe": true,
  "cameraEnabled": true
}
```
- 응답:
```json
{
  "roomId": 25,
  "participantId": 100,
  "webrtcRoomName": "chat-room-25",
  "accessToken": "...",
  "expiresAt": "2026-03-09T12:00:00Z"
}
```
- 처리:
  - JWT 사용자 = room participant 검증
  - `cameraEnabled` 값 업데이트
  - SFU용 access token 발급

### 6.3 카메라 상태 변경
- `PATCH /chat-rooms/participants/{participantId}`
- 요청:
```json
{ "cameraEnabled": true }
```
- 동작:
  - DB 업데이트
  - STOMP로 `camera.state.changed` 브로드캐스트

### 6.4 현재 송출자 목록 조회
- `GET /chat-rooms/{roomId}/video/publishers`
- 응답:
```json
{
  "roomId": 25,
  "publishers": [
    { "participantId": 100, "userId": 7, "nickname": "roy", "cameraEnabled": true }
  ]
}
```

### 6.5 WebRTC 연결 상태 동기화
- `POST /chat-rooms/{roomId}/video/sessions`
- 목적:
  - FE가 LiveKit 연결 성공 시 세션 상태를 BE에 알려 운영/관측 정합성 확보
- 요청:
```json
{
  "participantId": 100,
  "sessionId": "lk_sess_xxx",
  "published": true
}
```
- 동작:
  - `webrtc_joined_at`, `webrtc_session_id` 갱신
  - `video.participant.joined` 또는 `video.publish.started` 이벤트 발행

## 7. STOMP 시그널링 이벤트
- 클라이언트 구독: `/sub/chat-rooms/{roomId}/video`
- 이벤트 타입:
  - `video.participant.joined`
  - `video.participant.left`
  - `video.camera.changed`
  - `video.publish.started`
  - `video.publish.stopped`
  - `video.error`
- payload 설계:
```json
{
  "event": "video.camera.changed",
  "roomId": 25,
  "participantId": 100,
  "userId": 7,
  "cameraEnabled": true,
  "at": "2026-03-09T10:00:00Z"
}
```

## 8. DB 영향도
- 기존 `chat_room_participant.camera_enabled` 재사용
- 추가 고민중인 컬럼:
  - `webrtc_joined_at` (timestamp nullable)
  - `webrtc_left_at` (timestamp nullable)
  - `webrtc_session_id` (varchar nullable)

## 8.1 상태 모델
- Participant 상태:
  - `JOINED_VIEWER` (`cameraEnabled=false`)
  - `JOINED_PUBLISHER` (`cameraEnabled=true`)
  - `LEFT`
- 전이 규칙:
  - `JOINED_VIEWER -> JOINED_PUBLISHER`: camera on
  - `JOINED_PUBLISHER -> JOINED_VIEWER`: camera off
  - `JOINED_* -> LEFT`: leave/disconnect timeout
- 불변 조건:
  - `LEFT` 상태는 publish 금지
  - `CAM_STUDY`가 아닌 방은 WebRTC token 발급 금지

## 8.2 방 생명주기 모델
- Room 상태:
  - `ACTIVE`
  - `EMPTY_PENDING_DELETE` (삭제 처리 직전)
  - `DELETED`
- 전이 규칙:
  - `ACTIVE -> EMPTY_PENDING_DELETE`: 활성 참여자 수 0
  - `EMPTY_PENDING_DELETE -> DELETED`: 삭제 트랜잭션 완료
- 불변 조건:
  - 마지막 1명이 `cameraEnabled=false`로 변경해도 `ACTIVE` 유지
  - 삭제 조건은 카메라 상태가 아니라 활성 참여자 수 기준

## 9. 동작 시퀀스
1. 사용자 A가 `CAM_STUDY` 방 입장
2. `POST /webrtc/token` 호출(publish 여부 포함)
3. FE가 LiveKit connect
4. publish 시작 시 BE에 상태 반영(또는 webhook 수신)
5. BE가 STOMP 브로드캐스트
6. 다른 유저는 구독 후 subscribe만 수행

## 9.1 시퀀스 다이어그램 - 입장 및 송출 시작
```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Spring BE
    participant SFU as Self-hosted LiveKit
    participant STOMP as STOMP Broker

    FE->>BE: POST /chat-rooms/{roomId}/participants
    BE-->>FE: participantId
    FE->>BE: POST /chat-rooms/{roomId}/webrtc/token (publish=true,cameraEnabled=true)
    BE->>BE: participant/room 권한 검증 + cameraEnabled 저장
    BE->>SFU: AccessToken 생성(서명)
    BE-->>FE: accessToken, webrtcRoomName
    FE->>SFU: connect(accessToken)
    FE->>SFU: publish(camera track)
    FE->>BE: PATCH /chat-rooms/participants/{participantId} {cameraEnabled:true}
    BE->>STOMP: video.camera.changed / video.publish.started
    STOMP-->>FE: room 구독자에게 이벤트 브로드캐스트
```

## 9.2 시퀀스 다이어그램 - 카메라 OFF/ON
```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Spring BE
    participant SFU as Self-hosted LiveKit
    participant STOMP as STOMP Broker

    FE->>FE: 사용자 카메라 OFF 클릭
    FE->>SFU: local video track mute/disable
    FE->>BE: PATCH /chat-rooms/participants/{participantId} {cameraEnabled:false}
    BE->>STOMP: video.camera.changed (false)
    STOMP-->>FE: room 참가자에게 상태 전파

    FE->>FE: 사용자 카메라 ON 클릭
    FE->>SFU: local video track unmute/enable
    FE->>BE: PATCH /chat-rooms/participants/{participantId} {cameraEnabled:true}
    BE->>STOMP: video.camera.changed (true)
    STOMP-->>FE: room 참가자에게 상태 전파
```

## 9.3 시퀀스 다이어그램 - 비정상 종료/재연결
```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Spring BE
    participant SFU as Self-hosted LiveKit
    participant STOMP as STOMP Broker

    FE->>SFU: 네트워크 불안정/연결 단절 발생
    SFU-->>BE: webhook(participant_disconnected)
    BE->>BE: participant 상태를 viewer 또는 left로 정리
    BE->>STOMP: video.participant.left
    STOMP-->>FE: 구독자에게 퇴장 이벤트 전달

    FE->>FE: 재연결 타이머(backoff) 시작
    FE->>BE: POST /chat-rooms/{roomId}/webrtc/token (재요청)
    BE-->>FE: 신규 accessToken
    FE->>SFU: reconnect + (필요 시) republish
```

## 10. 장애/예외 설계
- 토큰 발급 실패: `503` + 재시도 가이드
- 방 권한 없음: `403`
- 인원 초과: `409`
- SFU 연결 실패:
  - FE 재시도(백오프)
  - BE 이벤트 `video.error` 발행

## 10.1 에러 코드 가이드
- `VIDEO_ROOM_REQUIRED`(400): `CAM_STUDY`가 아닌 방
- `VIDEO_PARTICIPANT_FORBIDDEN`(403): participant 권한 없음
- `VIDEO_ROOM_CAPACITY_EXCEEDED`(409): 인원 초과
- `VIDEO_TOKEN_ISSUE_FAILED`(503): LiveKit token 발급 실패
- `VIDEO_SESSION_EXPIRED`(401): 만료 토큰

## 11. 보안
- 토큰 TTL 짧게(예: 10~30분)
- room scoped claim 필수
- publish 권한은 `cameraEnabled && participantActive`일 때만
- 로그에 SDP/ICE raw 전체 저장 금지(PII/민감정보)

## 12. 관측성(필수)
- 메트릭:
  - room별 동시 접속자
  - publish 수
  - token 발급 성공/실패율
  - ICE 연결 성공률
- 로그:
  - `roomId`, `participantId`, `sessionId`, `eventType` 공통 태깅

## 13. 구현 순서 (백엔드 기준)
1. `ChatRoomType.CAM_STUDY` 정책 고정 + 생성 검증
2. WebRTC token 발급 API 추가
3. camera 상태 변경 API와 STOMP 이벤트 연결
4. publisher 목록 API 추가
5. 방 자동 삭제 로직(활성 참여자 0명 시) 추가
6. 마지막 1명 camera OFF 시 방 유지 규칙 검증
7. observability/logging 추가
8. 부하/동시성 테스트(10명 입장/송출 on/off)
9. Self-hosted LiveKit 운영값(키/시크릿/도메인/TURN/TTL) 환경변수화 및 시크릿 관리


## 14. 테스트 체크리스트
- 단위:
  - 권한 없는 유저 토큰 발급 차단
  - `cameraEnabled=false` publish 금지
- 통합:
  - 10명 동시 입장/3명만 송출
  - 송출 on/off 반복 시 상태 정합성
- 회귀:
  - 기존 `OPEN_CHAT` 영향 없음

## 14.1 부하 시나리오(10명 기준)
- 시나리오 A:
  - 10명 동시 입장, 3명 publish, 7명 subscribe
- 시나리오 B:
  - 10명이 30초 간격으로 camera on/off 반복
- 시나리오 C:
  - 3명 강제 네트워크 단절 후 재연결
- 합격 기준:
  - 상태 이벤트 유실 없음
  - participant 상태/DB 정합성 유지
  - 토큰 발급 p95 목표 시간 내(예: 100ms~300ms)

## 15. 작업 요약
- **방식: Self-hosted LiveKit SFU (확정)**
- **백엔드 전략: 기존 채팅방/참여자 모델 재사용 + 토큰 발급 API 추가 + camera 상태 기반 publish 제어 + 빈 방 자동 삭제(활성 참여자 0)**
- **작업 난이도 대비 안정성/확장성 가장 우수**
