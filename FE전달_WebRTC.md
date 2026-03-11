# FE 전달용 WebRTC 다이어그램 요약

## 1) 초기 입장 + 카메라 ON
```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant LK as LiveKit

    FE->>BE: POST /chat-rooms/{roomId}/participants
    BE-->>FE: participantId, cameraEnabled

    FE->>BE: POST /chat-rooms/{roomId}/webrtc/token
    BE-->>FE: accessToken, expiresAt

    FE->>LK: connect(LIVEKIT_URL, accessToken)
    LK-->>FE: connected

    FE->>LK: publish(camera track)
    LK-->>FE: publish ok

    FE->>BE: PATCH /chat-rooms/participants/{participantId} (cameraEnabled=true)
    FE->>BE: POST /chat-rooms/{roomId}/video/sessions (published=true)

    BE-->>FE: STOMP video.camera.changed (/sub/room/{roomId})
    BE-->>FE: STOMP video.publish.started (/sub/room/{roomId})
```

## 2) 카메라 OFF
```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant LK as LiveKit

    FE->>LK: unpublish(camera track)
    LK-->>FE: unpublish ok

    FE->>BE: PATCH /chat-rooms/participants/{participantId} (cameraEnabled=false)
    FE->>BE: POST /chat-rooms/{roomId}/video/sessions (published=false)

    BE-->>FE: STOMP video.camera.changed (/sub/room/{roomId})
    BE-->>FE: STOMP video.publish.stopped (/sub/room/{roomId})
```

## 3) 카메라 재연결 ON (off -> on)
```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant LK as LiveKit

    FE->>LK: create local camera track
    FE->>LK: publish(camera track)
    LK-->>FE: publish ok

    FE->>BE: PATCH /chat-rooms/participants/{participantId} (cameraEnabled=true)
    FE->>BE: POST /chat-rooms/{roomId}/video/sessions (published=true)

    BE-->>FE: STOMP video.camera.changed (/sub/room/{roomId})
    BE-->>FE: STOMP video.publish.started (/sub/room/{roomId})
```

## 4) FE 구독/수신 채널
- Room broadcast: `/sub/room/{roomId}`
  - `video.participant.joined`
  - `video.participant.left`
  - `video.camera.changed`
  - `video.publish.started`
  - `video.publish.stopped`
  - `video.room.deleted`
- User queue:
  - `/user/queue/room`: `video.camera.toggleAccepted`, `video.camera.toggleRejected`, `video.session.synced`, `video.token.issued`
  - `/user/queue/user`: `video.error`
  - `/user/queue/handshake`: `video.reconnect.required`

## 5) FE가 알아야 하는 최소 입력값
- `LIVEKIT_URL`
- BE에서 발급받은 WebRTC token (`/chat-rooms/{roomId}/webrtc/token` 응답)

---

## 6) Browser/SDK 분리 버전

### 6.1 초기 입장 + 카메라 ON (FE/App vs Browser/SDK)
```mermaid
sequenceDiagram
    autonumber
    participant FE as FE(App)
    participant BR as Browser/LiveKit SDK
    participant BE as Backend
    participant LK as LiveKit

    FE->>BE: POST /chat-rooms/{roomId}/participants
    BE-->>FE: participantId, cameraEnabled

    FE->>BE: POST /chat-rooms/{roomId}/webrtc/token
    BE-->>FE: accessToken, expiresAt

    FE->>BR: connect 요청(LIVEKIT_URL, token)
    BR->>LK: connect
    LK-->>BR: connected

    FE->>BR: 카메라 송출 시작 요청
    BR->>LK: publish(camera track)
    LK-->>BR: publish ok

    FE->>BE: PATCH /chat-rooms/participants/{participantId} (cameraEnabled=true)
    FE->>BE: POST /chat-rooms/{roomId}/video/sessions (published=true)

    BE-->>FE: STOMP video.camera.changed (/sub/room/{roomId})
    BE-->>FE: STOMP video.publish.started (/sub/room/{roomId})
```

### 6.2 카메라 OFF (FE/App vs Browser/SDK)
```mermaid
sequenceDiagram
    autonumber
    participant FE as FE(App)
    participant BR as Browser/LiveKit SDK
    participant BE as Backend
    participant LK as LiveKit

    FE->>BR: 카메라 송출 중지 요청
    BR->>LK: unpublish(camera track)
    LK-->>BR: unpublish ok

    FE->>BE: PATCH /chat-rooms/participants/{participantId} (cameraEnabled=false)
    FE->>BE: POST /chat-rooms/{roomId}/video/sessions (published=false)

    BE-->>FE: STOMP video.camera.changed (/sub/room/{roomId})
    BE-->>FE: STOMP video.publish.stopped (/sub/room/{roomId})
```

### 6.3 카메라 재연결 ON (FE/App vs Browser/SDK)
```mermaid
sequenceDiagram
    autonumber
    participant FE as FE(App)
    participant BR as Browser/LiveKit SDK
    participant BE as Backend
    participant LK as LiveKit

    FE->>BR: 카메라 재활성화 요청
    BR->>BR: create local camera track
    BR->>LK: publish(camera track)
    LK-->>BR: publish ok

    FE->>BE: PATCH /chat-rooms/participants/{participantId} (cameraEnabled=true)
    FE->>BE: POST /chat-rooms/{roomId}/video/sessions (published=true)

    BE-->>FE: STOMP video.camera.changed (/sub/room/{roomId})
    BE-->>FE: STOMP video.publish.started (/sub/room/{roomId})
```
