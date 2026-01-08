## ERD

<img alt="7-team-erd (2)" src="https://github.com/user-attachments/assets/0a9ea3ed-7d3b-4b46-ab50-b41aaca4e34b" />

링크 : https://www.erdcloud.com/d/uS2d7yj7WpzZF7HND

***


# 📘 ERD 테이블 정의서
---
<h1>👤 User Domain</h1>
<h2>Users — 유저</h2>
<blockquote>
<p>회원의 인증, 프로필, 개인 설정 정보를 관리하는 루트 엔티티</p>
</blockquote>
<h3>기능적 역할</h3>
<ul>
<li>인증 주체</li>
<li>개인 설정(집중 시간대, 하루 종료 시각)</li>
<li>모든 도메인의 소유자 기준</li>
</ul>
<h3>PK / FK</h3>
<ul>
<li>PK: id</li>
</ul>

컬럼 | 타입 | NULL | KEY | 설명
-- | -- | -- | -- | --
id | BIGINT | ❌ | PK | 유저 ID
email | VARCHAR(50) | ❌ | IDX | 로그인/중복검사
password | VARCHAR(60) | ❌ |   | BCrypt 해시
nickname | VARCHAR(10) | ❌ | IDX | 닉네임
gender | VARCHAR(20) | ❌ |   | ENUM 문자열
birth | DATETIME(6) | ❌ |   | 생년월일
focusTimeZone | VARCHAR(20) | ❌ |   | 집중 시간대
dayEndTime | DATETIME(6) | ❌ |   | 하루 종료 기준
createdAt | DATETIME(6) | ❌ |   | 생성
updatedAt | DATETIME(6) | ❌ |   | 수정
deletedAt | DATETIME(6) | ⭕ |   | 소프트 삭제


<!-- notionvc: b1139972-e089-4595-b032-a43263ab81b7 --># 📘 ERD 테이블 정의서

---

# 👤 User Domain

## Users — 유저

> 회원의 인증, 프로필, 개인 설정 정보를 관리하는 루트 엔티티
> 

### 기능적 역할

- 인증 주체
- 개인 설정(집중 시간대, 하루 종료 시각)
- 모든 도메인의 소유자 기준

### PK / FK

- PK: id

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 유저 ID |
| email | VARCHAR(50) | ❌ | IDX | 로그인/중복검사 |
| password | VARCHAR(60) | ❌ |  | BCrypt 해시 |
| nickname | VARCHAR(10) | ❌ | IDX | 닉네임 |
| gender | VARCHAR(20) | ❌ |  | ENUM 문자열 |
| birth | DATETIME(6) | ❌ |  | 생년월일 |
| focusTimeZone | VARCHAR(20) | ❌ |  | 집중 시간대 |
| dayEndTime | DATETIME(6) | ❌ |  | 하루 종료 기준 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 소프트 삭제 |

---

## UserImage — 프로필 이미지

> 유저와 이미지 연결 테이블
> 
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)
- FK: imageId → [[Image.id](http://image.id/)](http://image.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| userId | BIGINT | ❌ | IDX, FK | 유저 |
| imageId | BIGINT | ❌ | FK | 이미지 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

# 🖼 Image Domain

## Image — 이미지 메타

> 업로드된 이미지의 메타 정보 (실제 파일은 S3)
> 

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 이미지 ID |
| uploadKey | CHAR(36) | ❌ | IDX | S3 경로 |
| uploadStatus | VARCHAR(20) | ❌ | IDX | 업로드 상태 |
| expiresAt | DATETIME(6) | ❌ | IDX | 만료 시각 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

# 👥 Friend Domain

## FriendRequest — 친구 신청

- FK: toUserId → [[Users.id](http://users.id/)](http://users.id/)
- FK: fromUserId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 요청 ID |
| toUserId | BIGINT | ❌ | IDX, FK | 받는 유저 |
| fromUserId | BIGINT | ❌ | FK | 보낸 유저 |
| status | VARCHAR(20) | ❌ |  | PENDING/ACCEPT/REJECT |
| respondedAt | DATETIME(6) | ⭕ |  | 응답 시각 |
| createdAt | DATETIME(6) | ❌ | IDX | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## Friend — 친구 관계

- FK: userId → [[Users.id](http://users.id/)](http://users.id/)
- FK: friendId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| userId | BIGINT | ❌ | IDX, FK | 본인 |
| friendId | BIGINT | ❌ | FK | 친구 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

# 🔔 Notification Domain

## Notification — 알림

- FK: userId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 알림 ID |
| userId | BIGINT | ❌ | IDX, FK | 대상 유저 |
| type | VARCHAR(20) | ❌ |  | 알림 타입 |
| title | VARCHAR(30) | ❌ |  | 제목 |
| content | VARCHAR(100) | ❌ |  | 내용 |
| status | VARCHAR(20) | ❌ | IDX | 전송 상태 |
| scheduledAt | DATETIME(6) | ❌ |  | 예약 |
| sentAt | DATETIME(6) | ⭕ | IDX | 발송 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## UserFcmToken — FCM 토큰

> 사용자 디바이스별 푸시 토큰 관리
> 

### PK / FK

- PK: id
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 토큰 ID |
| userId | BIGINT | ❌ | IDX, FK | 유저 |
| fcmToken | VARCHAR(255) | ❌ |  | FCM 토큰 |
| platform | VARCHAR(20) | ❌ |  | iOS/Android/Web |
| isActive | TINYINT(1) | ❌ | IDX | 활성 여부 |
| lastSeenAt | DATETIME(6) | ❌ |  | 마지막 접속 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

# 📅 Schedule Domain

## DayPlan — 일자 일정 루트

- FK: userId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| userId | BIGINT | ❌ | IDX, FK | 유저 |
| planDate | DATE | ❌ | IDX | 날짜 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## Schedule — 일정

- FK: dayPlanId → [[DayPlan.id](http://dayplan.id/)](http://dayplan.id/)
- FK: parentScheduleId → [[Schedule.id](http://schedule.id/)](http://schedule.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| dayPlanId | BIGINT | ❌ | IDX, FK | 일자 |
| parentScheduleId | BIGINT | ⭕ |  | 분할 부모 |
| title | VARCHAR(25) | ❌ |  | 제목 |
| status | VARCHAR(20) | ❌ | IDX | TODO/DONE |
| type | VARCHAR(20) | ❌ | IDX | FIXED/FLEX |
| assignedBy | VARCHAR(20) | ❌ |  | USER/AI |
| startAt | DATETIME(6) | ❌ | IDX | 시작 |
| endAt | DATETIME(6) | ⭕ |  | 종료 |
| estimatedTimeRange | VARCHAR(20) | ⭕ |  | 소요시간 |
| focusLevel | INTEGER | ❌ |  | 1~10 |
| isUrgent | TINYINT(1) | ⭕ |  | 긴급 |
| completed | TINYINT(1) | ❌ |  | 완료 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## ScheduleHistory — 일정 변경 이력

- FK: scheduleId → [[Schedule.id](http://schedule.id/)](http://schedule.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| scheduleId | BIGINT | ❌ | IDX, FK | 일정 |
| eventType | VARCHAR(20) | ❌ |  | MOVE/CHANGE |
| prevStartAt | DATETIME(6) | ⭕ |  | 이전 시작 |
| prevEndAt | DATETIME(6) | ⭕ |  | 이전 종료 |
| nextStartAt | DATETIME(6) | ⭕ |  | 변경 시작 |
| nextEndAt | DATETIME(6) | ⭕ |  | 변경 종료 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## DayReflection — 일자 회고

> 하루 일정에 대한 회고 기록 (공개 가능)
> 

### PK / FK

- PK: id
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)
- FK: dayPlanId → [[DayPlan.id](http://dayplan.id/)](http://dayplan.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 회고 ID |
| userId | BIGINT | ❌ | IDX, FK | 작성자 |
| dayPlanId | BIGINT | ❌ | FK | 일정 |
| title | VARCHAR(50) | ❌ |  | 제목 |
| content | VARCHAR(3000) | ❌ |  | 내용 |
| isOpen | TINYINT(1) | ❌ | IDX | 공개 여부 |
| createdAt | DATETIME(6) | ❌ | IDX | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## DayReflectionImage — 회고 이미지

> 회고에 연결된 이미지 (일정과도 연결 가능)
> 

### PK / FK

- PK: id
- FK: dayReflectionId → [[DayReflection.id](http://dayreflection.id/)](http://dayreflection.id/)
- FK: imageId → [[Image.id](http://image.id/)](http://image.id/)
- FK: scheduleId → [[Schedule.id](http://schedule.id/)](http://schedule.id/) (nullable)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| dayReflectionId | BIGINT | ❌ | IDX, FK | 회고 |
| imageId | BIGINT | ❌ | FK | 이미지 |
| scheduleId | BIGINT | ⭕ | FK | 관련 일정 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## ReflectionLike — 회고 좋아요

> 공개 회고에 대한 사용자 반응 기록
> 

### PK / FK

- PK: id
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)
- FK: dayReflectionId → [[DayReflection.id](http://dayreflection.id/)](http://dayreflection.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| userId | BIGINT | ❌ | IDX, FK | 유저 |
| dayReflectionId | BIGINT | ❌ | IDX, FK | 회고 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

# 💬 Chat Domain

## ChatRoom — 채팅방

> 채팅이 이루어지는 공간 단위 엔티티
> 

### 기능적 역할

- 채팅 메시지의 논리적 묶음 단위
- 참여자 관리 기준

### PK / FK

- PK: id
- FK: ownerId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 채팅방 ID |
| ownerId | BIGINT | ❌ | FK | 방 생성자 |
| title | VARCHAR(50) | ❌ | IDX | 채팅방 이름 |
| description | VARCHAR(200) | ⭕ |  | 설명 |
| maxParticipants | INTEGER | ❌ |  | 최대 인원 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## ChatRoomParticipant — 채팅방 참여자

> 채팅방 참여 이력 및 퇴장 관리
> 

### PK / FK

- PK: id
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)
- FK: chatRoomId → [[ChatRoom.id](http://chatroom.id/)](http://chatroom.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| userId | BIGINT | ❌ | IDX, FK | 참여자 |
| chatRoomId | BIGINT | ❌ | IDX, FK | 채팅방 |
| leftAt | DATETIME(6) | ⭕ |  | 퇴장 시각 |
| createdAt | DATETIME(6) | ❌ |  | 입장 시각 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## Message — 메시지

> 채팅방 내 실제 메시지 데이터
> 

### 기능적 역할

- 텍스트/파일 메시지 저장
- 읽음 처리 기준 엔티티

### PK / FK

- PK: id
- FK: chatRoomId → [[ChatRoom.id](http://chatroom.id/)](http://chatroom.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 메시지 ID |
| chatRoomId | BIGINT | ❌ | IDX, FK | 채팅방 |
| messageType | VARCHAR(20) | ❌ |  | TEXT / FILE |
| content | VARCHAR(3000) | ⭕ |  | 메시지 내용 |
| isDeleted | TINYINT(1) | ❌ |  | 삭제 여부 |
| sentAt | DATETIME(6) | ❌ | IDX | 전송 시각 |
| senderType | VARCHAR(20) | ❌ |  | USER / AI |
| senderId | BIGINT | ⭕ |  | 발신자 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## MessageImage — 메시지 이미지

> 메시지에 첨부된 이미지 관리
> 

### PK / FK

- PK: id
- FK: messageId → [[Message.id](http://message.id/)](http://message.id/)
- FK: imageId → [[Image.id](http://image.id/)](http://image.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| messageId | BIGINT | ❌ | IDX, FK | 메시지 |
| imageId | BIGINT | ❌ | FK | 이미지 |
| sortOrder | INTEGER | ❌ |  | 이미지 순서 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## MessageRead — 메시지 읽음

> 사용자별 메시지 읽음 상태 관리
> 

### PK / FK

- PK: id
- FK: messageId → [[Message.id](http://message.id/)](http://message.id/)
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| messageId | BIGINT | ❌ | IDX, FK | 메시지 |
| userId | BIGINT | ❌ | FK | 유저 |
| createdAt | DATETIME(6) | ❌ |  | 읽음 시각 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

# 📄 Terms Domain

## Terms — 약관

> 약관 종류 및 활성 상태 관리
> 

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 약관 ID |
| name | VARCHAR(50) | ❌ |  | 약관명 |
| termsType | VARCHAR(30) | ❌ |  | SERVICE / PRIVACY |
| isActive | TINYINT(1) | ❌ | IDX | 사용 여부 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## Document — 약관 문서

> 약관 실제 본문 링크 및 버전 관리
> 
- FK: termsId → [[Terms.id](http://terms.id/)](http://terms.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 문서 ID |
| termsId | BIGINT | ❌ | IDX, FK | 약관 |
| link | VARCHAR(255) | ❌ |  | 문서 URL |
| version | VARCHAR(20) | ❌ |  | 버전 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## TermsSign — 약관 동의

> 사용자 약관 동의 이력 저장
> 
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)
- FK: termsId → [[Terms.id](http://terms.id/)](http://terms.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| userId | BIGINT | ❌ | IDX, FK | 유저 |
| termsId | BIGINT | ❌ | FK | 약관 |
| isAgreed | TINYINT(1) | ❌ | IDX | 동의 여부 |
| createdAt | DATETIME(6) | ❌ |  | 동의 시각 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

# 📊 Report Domain

## Report — 기간 리포트

> 주간/월간 등 기간 단위 성취 리포트
> 
- FK: userId → [[Users.id](http://users.id/)](http://users.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 리포트 ID |
| userId | BIGINT | ❌ | IDX, FK | 유저 |
| startDate | DATE | ❌ | IDX | 시작일 |
| endDate | DATE | ❌ |  | 종료일 |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |

---

## ReportDailyStat — 일자 성취 통계

> 리포트 기간 내 일자별 성취율
> 
- FK: reportId → [[Report.id](http://report.id/)](http://report.id/)

| 컬럼 | 타입 | NULL | KEY | 설명 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | ID |
| reportId | BIGINT | ❌ | IDX, FK | 리포트 |
| date | DATE | ❌ |  | 일자 |
| achievementRate | INTEGER | ❌ |  | 성취율(0~100) |
| createdAt | DATETIME(6) | ❌ |  | 생성 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 |
| deletedAt | DATETIME(6) | ⭕ |  | 삭제 |


***

## 설계 근거 및 향후 확장성

***