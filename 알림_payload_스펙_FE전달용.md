# 알림 Payload 스펙 (현재 구현 기준)

## 1. 책임 분리
- BE: 알림 생성 시 Outbox payload 기록 + dispatch 시 Outbox payload를 병합해 FCM `data` 구성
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
| `messageId` | string | 현재 구현에서는 빈 문자열 |
| `unreadCount` | string | 현재 구현에서는 빈 문자열 |

예시:
```json
{
  "type": "CHAT_MESSAGE",
  "notificationId": "12345",
  "title": "란님의 새 메시지",
  "content": "안녕하세요",
  "roomId": "57",
  "messageId": "",
  "unreadCount": "",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.2 FRIEND_REQUESTED

| 필드 | 타입 | 설명 |
|---|---|---|
| `targetUserId` | string | 현재 구현에서는 빈 문자열 |

예시:
```json
{
  "type": "FRIEND_REQUESTED",
  "notificationId": "22345",
  "title": "란님이 친구 요청을 보냈습니다.",
  "content": "목록에서 확인해주세요!",
  "targetUserId": "",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.3 FRIEND_CREATED

| 필드 | 타입 | 설명 |
|---|---|---|
| `targetUserId` | string | 현재 구현에서는 빈 문자열 |

예시:
```json
{
  "type": "FRIEND_CREATED",
  "notificationId": "32345",
  "title": "콜리님이 친구 요청을 수락했습니다.",
  "content": "친구 목록에서 확인해보세요.",
  "targetUserId": "",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.4 POST_LIKED

| 필드 | 타입 | 설명 |
|---|---|---|
| `targetUserId` | string | 현재 구현에서는 빈 문자열 |

예시:
```json
{
  "type": "POST_LIKED",
  "notificationId": "42345",
  "title": "콜리님이 회고에 좋아요를 눌렀습니다.",
  "content": "회고를 확인해보세요.",
  "targetUserId": "",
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
| `dayPlanId` | string | 현재 구현에서는 빈 문자열 |

예시:
```json
{
  "type": "SCHEDULE_CREATED",
  "notificationId": "62345",
  "title": "일정이 생성되었습니다.",
  "content": "생성된 일정을 확인해보세요.",
  "scheduleId": "11892",
  "dayPlanId": "",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.7 SCHEDULE_REMINDER

| 필드 | 타입 | 설명 |
|---|---|---|
| `scheduleId` | string | 일정 ID |
| `dayPlanId` | string | 현재 구현에서는 빈 문자열 |

예시:
```json
{
  "type": "SCHEDULE_REMINDER",
  "notificationId": "72345",
  "title": "일정 시작 5분 전입니다.",
  "content": "09:30 코딩 테스트 준비",
  "scheduleId": "11892",
  "dayPlanId": "",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

## 4.8 AI_ARRANGE_DONE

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
  "dayPlanId": "",
  "sentAt": "2026-03-23T14:05:00+09:00"
}
```

---

## 5. 생성 시점 확장 가능 여부
- 결론: **가능**
- 현재 누락 필드는 “전달 불가”가 아니라 “저장 안 함” 때문에 dispatch 시점에 잃어버리는 구조

필요 변경:
1. 이벤트 record에 필요한 필드 추가 (`messageId`, `unreadCount`, `peerUserId`, `reflectionId`, `dayPlanId` 등)
2. `Notification` 엔티티에 전용 컬럼 또는 `metadata(json)` 컬럼 추가
3. `create*Notification` 시점에 해당 값 저장
4. `NotificationDispatchFacade`에서 저장된 값으로 payload 구성

---

## 6. 알림 조회 API 정책
- 알림 목록 조회(`GET /notifications`)에서는 `CHAT_MESSAGE` 타입을 제외
- 조회 응답은 기존대로 `title`, `content` 중심으로 사용

---

## 7. FE 처리 규칙
- `type` 기준으로 화면 이동 분기
- 상세 화면 진입 시 payload ID(`roomId`, `reportId`, `scheduleId` 등)로 데이터 재조회
- unknown `type` 수신 시 기본 알림 목록 화면으로 fallback
