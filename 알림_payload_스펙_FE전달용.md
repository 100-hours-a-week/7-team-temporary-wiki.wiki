# 알림 Payload 스펙 (현재 구현 기준)

## 1. 책임 분리
- BE: 알림 생성 시 Outbox payload 기록 + dispatch 시 Outbox payload를 병합해 FCM `data` 구성
- FE: payload 해석 후 실제 화면 이동/화면 갱신 처리

---

## 2. 알림 Type 목록 (코드 기준 전체)
- `SCHEDULE_REMINDER`
- `AI_ARRANGE_DONE`
- `FRIEND_REQUESTED`
- `FRIEND_CREATED`
- `POST_LIKED`
- `REPORT_CREATED`
- `CHAT_MESSAGE`

---

## 3. 공통 필드 (현재 구현)

| 필드 | 타입 | 설명 |
|---|---|---|
| `type` | string | 알림 타입 (`CHAT_MESSAGE`, `FRIEND_REQUESTED`, ...) |
| `notificationId` | string | 알림 식별자 |
| `title` | string | 알림 제목 |
| `content` | string | 알림 본문 |
| `sentAt` | string(datetime) | 발송 시각 |

---

## 4. 타입별 필드 (현재 구현)

## 4.1 CHAT_MESSAGE

| 필드 | 타입 | 설명 |
|---|---|---|
| `roomId` | string | 채팅방 ID |
| `messageId` | string | 메시지 ID |
| `unreadCount` | string | 미확인 메시지 수 |
| `senderUserId` | string | 발신자 유저 ID |
| `senderNickname` | string | 발신자 닉네임 |

예시:
```json
{
  "type": "CHAT_MESSAGE",
  "notificationId": "12345",
  "title": "새로운 메시지가 도착했습니다.",
  "content": "안녕하세요",
  "roomId": "57",
  "messageId": "98765",
  "unreadCount": "3",
  "senderUserId": "13771",
  "senderNickname": "란",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

설명:
- `title`: 고정 문구(`새로운 메시지가 도착했습니다.`)
- `content`: 푸시 알림 본문(메시지 미리보기 텍스트)

## 4.2 FRIEND_REQUESTED

예시:
```json
{
  "type": "FRIEND_REQUESTED",
  "notificationId": "22345",
  "title": "란님이 친구 요청을 보냈습니다.",
  "content": "목록에서 확인해주세요!",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.3 FRIEND_CREATED

예시:
```json
{
  "type": "FRIEND_CREATED",
  "notificationId": "32345",
  "title": "콜리님이 친구 요청을 수락했습니다.",
  "content": "친구 요청이 수락되어 친구 관계가 맺어졌습니다.",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.4 POST_LIKED

| 필드 | 타입 | 설명 |
|---|---|---|
| `reflectionId` | string | 회고 Id |

예시:
```json
{
  "type": "POST_LIKED",
  "notificationId": "42345",
  "title": "콜리님이 회고에 좋아요를 눌렀습니다.",
  "content": "회고를 확인해보세요.",
  "reflectionId" : 3,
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

## 4.6 SCHEDULE_REMINDER

| 필드 | 타입 | 설명 |
|---|---|---|
| `scheduleId` | string | 일정 ID |

예시:
```json
{
  "type": "SCHEDULE_REMINDER",
  "notificationId": "72345",
  "title": "5분 후에 일정이 시작됩니다.",
  "content": "09:30 코딩 테스트 준비",
  "scheduleId": "11892",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.7 AI_ARRANGE_DONE

| 필드 | 타입 | 설명 |
|---|---|---|
| `scheduleId` | string | 현재 구현에서는 `Notification.scheduleId`를 사용 |
| `dayPlanId` | string | 현재 구현에서는 빈 문자열 |

예시:
```json
{
  "type": "AI_ARRANGE_DONE",
  "notificationId": "82345",
  "title": "AI 일정 배치가 완료되었습니다.",
  "content": "배치 결과를 확인해보세요.",
  "scheduleId": "11892",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

---

## 7. FE 처리 규칙
- `type` 기준으로 화면 이동 분기
- 상세 화면 진입 시 payload ID(`roomId`, `reportId`, `scheduleId` 등)로 데이터 재조회
- unknown `type` 수신 시 기본 알림 목록 화면으로 fallback
