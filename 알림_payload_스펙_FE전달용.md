# 알림 Payload 스펙 (BE/FE 연동용)

## 1. 책임 분리
- BE: 알림 타입별 payload 데이터 구성 및 전송(FCM `data`)
- FE: payload 해석 후 실제 화면 이동/화면 갱신 처리

---

## 2. 알림 Type 목록 (코드 기준 전체)
- `SCHEDULE_CREATED`
- `SCHEDULE_REMINDER`
- `AI_ARRANGE_DONE`
- `FRIEND_REQUESTED`
- `FRIEND_CREATED`
- `POST_LIKED`
- `REPORT_CREATED`
- `CHAT_MESSAGE`

---

## 3. 공통 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `type` | string | 알림 타입 (`CHAT_MESSAGE`, `FRIEND_REQUESTED`, ...) |
| `notificationId` | string | 알림 식별자 |
| `title` | string | 알림 제목 |
| `content` | string | 알림 본문 |
| `sentAt` | string(datetime) | 발송 시각 |

---

## 4. 타입별 필드

## 4.1 CHAT_MESSAGE

| 필드 | 타입 | 설명 |
|---|---|---|
| `roomId` | string | 채팅방 ID |
| `messageId` | string | 메시지 ID |
| `senderUserId` | string | 발신자 유저 ID |
| `senderNickname` | string | 발신자 닉네임 |
| `messagePreview` | string | 메시지 미리보기 |
| `unreadCount` | string | 미확인 메시지 수 |

예시:
```json
{
  "type": "CHAT_MESSAGE",
  "notificationId": "12345",
  "title": "란님의 새 메시지",
  "content": "안녕하세요",
  "roomId": "57",
  "messageId": "98765",
  "senderUserId": "13771",
  "senderNickname": "란",
  "messagePreview": "안녕하세요",
  "unreadCount": "3",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.2 FRIEND_REQUESTED

| 필드 | 타입 | 설명 |
|---|---|---|
| `requesterUserId` | string | 요청 보낸 유저 ID |
| `requesterNickname` | string | 요청 보낸 유저 닉네임 |

예시:
```json
{
  "type": "FRIEND_REQUESTED",
  "notificationId": "22345",
  "title": "란님이 친구 요청을 보냈습니다.",
  "content": "목록에서 확인해주세요!",
  "requesterUserId": "101",
  "requesterNickname": "란",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.3 FRIEND_CREATED

| 필드 | 타입 | 설명 |
|---|---|---|
| `friendUserId` | string | 친구로 확정된 유저 ID |
| `friendNickname` | string | 친구로 확정된 유저 닉네임 |

예시:
```json
{
  "type": "FRIEND_CREATED",
  "notificationId": "32345",
  "title": "콜리님이 친구 요청을 수락했습니다.",
  "content": "친구 목록에서 확인해보세요.",
  "friendUserId": "102",
  "friendNickname": "콜리",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.4 POST_LIKED

| 필드 | 타입 | 설명 |
|---|---|---|
| `reflectionId` | string | 회고 ID |
| `likerUserId` | string | 좋아요 누른 유저 ID |
| `likerNickname` | string | 좋아요 누른 유저 닉네임 |

예시:
```json
{
  "type": "POST_LIKED",
  "notificationId": "42345",
  "title": "콜리님이 회고에 좋아요를 눌렀습니다.",
  "content": "회고를 확인해보세요.",
  "reflectionId": "301",
  "likerUserId": "103",
  "likerNickname": "콜리",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.5 REPORT_CREATED

| 필드 | 타입 | 설명 |
|---|---|---|
| `reportId` | string | 리포트 ID |

예시:
```json
{
  "type": "REPORT_CREATED",
  "notificationId": "52345",
  "title": "주간 리포트가 생성되었습니다.",
  "content": "새로운 리포트를 확인해보세요.",
  "reportId": "20",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.6 SCHEDULE_CREATED

| 필드 | 타입 | 설명 |
|---|---|---|
| `scheduleId` | string | 생성된 일정 ID |
| `dayPlanId` | string | 일자 플랜 ID |
| `titleText` | string | 일정 제목 |

예시:
```json
{
  "type": "SCHEDULE_CREATED",
  "notificationId": "62345",
  "title": "일정이 생성되었습니다.",
  "content": "생성된 일정을 확인해보세요.",
  "scheduleId": "11892",
  "dayPlanId": "12724",
  "titleText": "코딩 테스트 준비",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.7 SCHEDULE_REMINDER

| 필드 | 타입 | 설명 |
|---|---|---|
| `scheduleId` | string | 일정 ID |
| `dayPlanId` | string | 일자 플랜 ID |
| `startAt` | string(time) | 일정 시작 시각 |
| `titleText` | string | 일정 제목 |

예시:
```json
{
  "type": "SCHEDULE_REMINDER",
  "notificationId": "72345",
  "title": "일정 시작 5분 전입니다.",
  "content": "09:30 코딩 테스트 준비",
  "scheduleId": "11892",
  "dayPlanId": "12724",
  "startAt": "09:30",
  "titleText": "코딩 테스트 준비",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.8 AI_ARRANGE_DONE

| 필드 | 타입 | 설명 |
|---|---|---|
| `dayPlanId` | string | AI 배치 대상 일자 플랜 ID |
| `requestId` | string | 배치 요청 식별자 |
| `resultStatus` | string | 결과 상태 (`SUCCEEDED`/`FAILED`) |

예시:
```json
{
  "type": "AI_ARRANGE_DONE",
  "notificationId": "82345",
  "title": "AI 일정 배치가 완료되었습니다.",
  "content": "배치 결과를 확인해보세요.",
  "dayPlanId": "12724",
  "requestId": "req-9c7f",
  "resultStatus": "SUCCEEDED",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

---

## 5. FE 처리 규칙
- `type` 기준으로 화면 이동 분기
- 상세 화면 진입 시 payload ID(`roomId`, `reportId`, `scheduleId` 등)로 데이터 재조회
- unknown `type` 수신 시 기본 알림 목록 화면으로 fallback
