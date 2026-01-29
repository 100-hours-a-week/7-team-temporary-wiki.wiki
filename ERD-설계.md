# ERD

<img alt="7-team-erd" src="https://github.com/user-attachments/assets/fcd5ec2b-e44f-4894-8d4e-c1c5e4e54dbc" />


링크 : https://www.erdcloud.com/d/uS2d7yj7WpzZF7HND

***

<h1>📘 ERD 테이블 정의서</h1>

---
# 공통

- 인덱스 설정에서 단일 인덱스는 IDX로 표기한다.
- 복합 인덱스의 경우 (IDX*)로 표기한 후 테이블 아래에 명시하도록 한다.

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

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| email | VARCHAR(50) | ❌ | IDX* | 로그인 / 중복검사 |
| password | VARCHAR(60) | ❌ |  | BCrypt 해시 |
| nickname | VARCHAR(10) | ❌ | IDX* | 닉네임 |
| gender | VARCHAR(20) | ❌ |  | MALE/FEMALE |
| birth | DATE | ❌ |  | 생년월일 |
| focusTimeZone | VARCHAR(20) | ❌ |  | MORNING/AFTERNOON/EVENING/NIGHT |
| dayEndTime | TIME(6) | ❌ |  | 하루 종료 기준 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(email, deletedAt) <br />
이메일 중복 여부 판단을 위해 이메일을 활용해 유저를 조회하는 경우가 많다고 생각해 인덱스를 설정했습니다.<br /><br />
2. IDX(nickname, deletedAt) <br />
닉네임 중복 여부 판단을 위해 이메일을 활용해 유저를 조회하는 경우가 많다고 생각해 인덱스를 설정했습니다.

---

## UserImage — 프로필 이미지

> 유저와 이미지 연결 테이블
> 
- FK: userId → Users.id
- FK: imageId → Image.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 유저 |
| imageId | BIGINT | ❌ | FK | 이미지 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, deletedAt) <br />
특정 유저가 가지고있는 이미지를 조회하는 경우가 많다고 생각해 인덱스를 설정했습니다.

---

# 🖼 Image Domain

## Image — 이미지 메타

> 업로드된 이미지의 메타 정보 (실제 파일은 S3)
> 

| 컬럼           | 타입 | NULL | KEY | 역할                         |
|--------------| --- | --- |-----|----------------------------|
| id           | BIGINT | ❌ | PK  | 식별키                        |
| uploadKey    | CHAR(36) | ❌ | IDX* | S3 upload key(UUID)        |
| imageType    | VARCHAR(20) | ❌ |     | USERS/REFLECTIONS/MESSAGES |
| uploadStatus | VARCHAR(20) | ❌ | IDX* | PENDING/SUCCESS/FAILED     |
| expiresAt    | DATETIME(6) | ❌ | IDX* | 만료 시각                      |
| createdAt    | DATETIME(6) | ❌ |     | 생성 시간                      |
| updatedAt    | DATETIME(6) | ❌ |     | 수정 시간                      |
| deletedAt    | DATETIME(6) | ⭕ | IDX* | 소프트 삭제                     |

### 인덱스 설정(IDX)

1. IDX(uploadStatus, deletedAt, expiresAt) <br />
uploadStatus의 카디널리티는 낮지만 SUCCEESS 혹은 FAILED에 비해 PENDING인 칼럼의 수가
현저히 적기 때문에 전체 row수에 비해 걸러지는 row수가 작아 인덱스가 효과적으로 작용한다고 생각해
uploadStatus를 최상단에 두고 만료시간에 대해 체크할 수 있도록 인덱스를 설정했습니다. <br /><br />
2. IDX(uploadKey, deletedAt)<br />
업로드키를 활용해 이미지를 조회하는 경우가 많다고 생각해 인덱스를 설정했습니다.

---

# 👥 Friend Domain

## FriendRequest — 친구 신청

- FK: toUserId → Users.id
- FK: fromUserId → Users.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| toUserId | BIGINT | ❌ | IDX*, FK | 받는 유저 |
| fromUserId | BIGINT | ❌ |  | 보낸 유저 |
| status | VARCHAR(20) | ❌ | IDX* | PENDING/ACCEPTED/REJECTED/CANCELED |
| respondedAt | DATETIME(6) | ⭕ |  | 응답 시각 |
| createdAt | DATETIME(6) | ❌ | IDX* | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(toUserId, status, deletedAt, createdAt)<br />
특정 유저가 받은 요청 중 아직 수락하지 않은 요청들을 시간순으로 조회하는 일이 많다고 생각했고,
해당 요청 중 userId 동등 조건을 통해서 범위를 줄인 뒤 상태를 확인하는것이 효과적인 인덱스를
구현할 수 있다고 생각해 다음과 같이 순서를 배치했습니다.

---

## Friend — 친구 관계

- FK: userId → Users.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 본인 |
| friendId | BIGINT | ❌ |  | 친구 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, deletedAt) <br />
친구 조회 기능이 자주 발생하고, 친구가 추가되거나 삭제되기전에도 해당 유저아이디를 통해
친구 목록에 존재하는지 여부에 대해 판단하는 Validation 코드를 작성하므로,
동등 조건을 통해 범위를 줄여 인덱싱을 구현하는 것이 맞다고 판단했습니다.

---

# 🔔 Notification Domain

## Notification — 알림

- FK: userId → Users.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 대상 유저 |
| type | VARCHAR(20) | ❌ |  | SCHEDULE_CREATED/SCHEDULE_REMINDER/AI_ARRANGE_DONE/FRIEND_REQUESTED/FRIEND_CREATED<br/>POST_LIKED/REPORT_CREATED/CHAT_MESSAGE |
| title | VARCHAR(30) | ❌ |  | 제목 |
| content | VARCHAR(100) | ❌ |  | 내용 |
| status | VARCHAR(20) | ❌ |  | PENDING/SENT/FAILED |
| scheduledAt | DATETIME(6) | ❌ |  | 예약 시간 |
| sentAt | DATETIME(6) | ⭕ | IDX* | 발송 시간 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, deletedAt, sentAt) <br />
알림 발송 시간별로 정렬을 진행하는 일이 많다고 생각해 userId를 통해 동등 조건 비교로
범위를 먼저 줄인뒤에 시간별로 정렬 할 수 있도록 인덱스를 설정했습니다.



---

## UserFcmToken — FCM 토큰

> 사용자 디바이스별 푸시 토큰 관리
> 

### PK / FK

- PK: id
- FK: userId → Users.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 유저 |
| fcmToken | VARCHAR(255) | ❌ |  | FCM 토큰 |
| platform | VARCHAR(20) | ❌ |  | WEB/ANDROID/IOS |
| isActive | TINYINT(1) | ❌ | IDX* | 활성 여부 |
| lastSeenAt | DATETIME(6) | ❌ |  | 마지막 접속 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, isActive, deletedAt) <br />
특정 유저의 활성화된 토큰을 조회하는 일이 많다고 생각해 userId를 통해 동등 조건 비교로
범위를 먼저 줄일 수 있도록 인덱스를 설정했습니다.

---

# 📅 Schedule Domain

## DayPlan — 일자 일정 루트

- FK: userId → Users.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 유저 |
| planDate | DATE | ❌ | IDX* | 날짜 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, planDate, deletedAt) <br />
특정 사용자의 특정 일자 일정을 조회하는 일이 많다고 생각해 유저 아이디를 활용해 동등 비교를 통해
효과적으로 인덱싱을 할 수 있도록 인덱스를 설정했습니다.


---

## Schedule — 일정

- FK: dayPlanId → DayPlan.id
- FK: parentScheduleId → Schedule.id

| 컬럼                 | 타입 | NULL | KEY | 역할                                                                  |
|--------------------| --- | --- | --- |---------------------------------------------------------------------|
| id                 | BIGINT | ❌ | PK | 식별키                                                                 |
| dayPlanId          | BIGINT | ❌ | FK | 일자                                                                  |
| parentScheduleId   | BIGINT | ⭕ |  | 분할 부모                                                               |
| title              | VARCHAR(25) | ❌ |  | 제목                                                                  |
| status             | VARCHAR(20) | ❌ |  | TODO/DONE/SPLIT_PARENT                                              |
| type               | VARCHAR(20) | ❌ |  | FIXED/FLEX                                                          |
| assignedBy         | VARCHAR(20) | ❌ |  | USER/AI                                                             |
| assigneStatus      | VARCHAR(20) | ❌ |  | NOT_ASSIGNED/ASSIGNED/EXCLUDED                                      |
| startAt            | DATETIME(6) | ⭕ |  | 시작 시간                                                               |
| endAt              | DATETIME(6) | ⭕ |  | 종료 시간                                                               |
| estimatedTimeRange | VARCHAR(20) | ⭕ |  | MINUTE_UNDER_30/MINUTE_30_TO_60/HOUR_1_TO_2/HOUR_2_TO_4/HOUR_OVER_4 |
| focusLevel         | INTEGER | ⭕ |  | 1~10                                                                |
| isUrgent           | TINYINT(1) | ⭕ |  | 긴급 여부                                                               |
| createdAt          | DATETIME(6) | ❌ |  | 생성 시간                                                               |
| updatedAt          | DATETIME(6) | ❌ |  | 수정 시간                                                               |
| deletedAt          | DATETIME(6) | ⭕ |  | 소프트 삭제                                                              |

---

## ScheduleHistory — 일정 변경 이력

- FK: scheduleId → Schedule.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| scheduleId | BIGINT | ❌ | IDX*, FK | 일정 |
| eventType | VARCHAR(20) | ❌ |  | MOVE_TIME/CHANGE_DURATION/ASSIGN_TIME |
| prevStartAt | DATETIME(6) | ⭕ |  | 이전 시작 시간 |
| prevEndAt | DATETIME(6) | ⭕ |  | 이전 종료 시간 |
| nextStartAt | DATETIME(6) | ⭕ |  | 변경 시작 시간 |
| nextEndAt | DATETIME(6) | ⭕ |  | 변경 종료 시간 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(scheduleId, deletedAt) <br />
특정 일정에 대한 일정 변경이력을 조회하는 일이 많다고 생각해 인덱스를 설정했습니다.

---

## DayReflection — 일자 회고

> 하루 일정에 대한 회고 기록 (공개 가능)
> 

### PK / FK

- PK: id
- FK: userId → Users.id
- FK: dayPlanId → DayPlan.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 작성자 |
| dayPlanId | BIGINT | ❌ | FK | 일정 |
| title | CHAR(13) | ❌ |  | 제목 |
| content | VARCHAR(200) | ❌ |  | 내용 |
| isOpen | TINYINT(1) | ❌ | IDX* | 공개 여부 |
| createdAt | DATETIME(6) | ❌ | IDX* | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, deletedAt, createdAt) <br />
특정 유저의 회고를 시간순으로 조회하는 일이 많다고 생각해 유저 아이디를 통한
동등 비교를 통해 효과적으로 인덱싱을 할 수 있도록 인덱스를 설정했습니다.<br /><br />

2. IDX(userId, isOpen, deletedAt, createdAt)<br />
특정 유저의 회고중 공개된 내용만 시간순으로 조회하는 일이 많다고 생각해 유저 아이디를 통한
동등 비교를 통해 효과적으로 인덱싱을 할 수 있도록인덱스를 설정했습니다.

---

## DayReflectionImage — 회고 이미지

> 회고에 연결된 이미지 (일정과도 연결 가능)
> 

### PK / FK

- PK: id
- FK: dayReflectionId → DayReflection.id
- FK: imageId → Image.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| dayReflectionId | BIGINT | ❌ | IDX*, FK | 회고 |
| imageId | BIGINT | ❌ | FK | 이미지 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(dayReflectionId, deletedAt)<br />
특정 회고에 대한 이미지를 검색하는 일이 많다고 생각해 인덱스를 설정했습니다.

---

## ReflectionLike — 회고 좋아요

> 공개 회고에 대한 사용자 반응 기록
> 

### PK / FK

- PK: id
- FK: userId → Users.id
- FK: dayReflectionId → DayReflection.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 유저 |
| dayReflectionId | BIGINT | ❌ | IDX*, FK | 회고 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, dayReflectionId, deletedAt)<br />
특정 회고에 대해 특정 유저가 좋아요를 눌렀는지에 대한 여부를 판단하는 일이 많다고 생각해 인덱스를 설정했습니다.
dayReflectionId에 비해 userId를 통해 더 효과적으로 결과를 걸러낼 수 있다고 판단해 userId를 최상단에 배치했습니다.
생성과 삭제가 빈번히 이루어지는 작업이지만, 삭제 이전에 SELECT 쿼리를 통해 실제 있는 Entity인지 확인을 해야하며,
생성, 삭제에 비해 게시글에 대해 좋아요가 눌러졌는지 게시글별로 확인하는 작업이 훨씬 많다고 생각해 설정하게 되었습니다.
또한 존재여부를 확인할 때 커버링 인덱스가 효과적으로 작용한다고 생각해 설정하게 되었습니다.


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
- FK: ownerId → Users.id

| 컬럼   | 타입           | NULL | KEY | 역할     |
|------|--------------| --- |---|--------|
| id   | BIGINT       | ❌ | PK | 식별키    |
| ownerId | BIGINT       | ❌ |   | 방장     |
| title | VARCHAR(25)  | ❌ | IDX* | 채팅방 이름 |
| type | VARCHAR(20)  | ❌ |   | 채팅방 타입 |
| description | VARCHAR(125) | ❌ |   | 설명     |
| maxParticipants | INTEGER      | ❌ |   | 최대 인원  |
| createdAt | DATETIME(6)  | ❌ |   | 생성 시간  |
| updatedAt | DATETIME(6)  | ❌ |   | 수정 시간  |
| deletedAt | DATETIME(6)  | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(title, deletedAt)<br />
채팅방 이름으로 채팅방 검색을 하는 경우가 많다고 생각해 인덱스를 설정했습니다.

---

## ChatRoomParticipant — 채팅방 참여자

> 채팅방 참여 이력 및 퇴장 관리
> 

### PK / FK

- PK: id
- FK: userId → Users.id
- FK: chatRoomId → ChatRoom.id

| 컬럼                | 타입          | NULL | KEY | 역할            |
|-------------------|-------------| -- | --- |---------------|
| id                | BIGINT      | ❌ | PK | 식별키           |
| userId            | BIGINT      | ❌ | IDX*, FK | 참여자           |
| chatRoomId        | BIGINT      | ❌ | IDX*, FK | 채팅방           |
| lastSeenMessageId | BIGINT      | ⭕ |  | 마지막으로 확인한 메시지 |
| cameraEnabled     | TINYINT(1)  | ❌ |  | 카메라 on/off 여부 |
| leftAt            | DATETIME(6) | ⭕ |  | 퇴장 시각         |
| createdAt         | DATETIME(6) | ❌ |  | 생성 시간         |
| updatedAt         | DATETIME(6) | ❌ |  | 수정 시간         |
| deletedAt         | DATETIME(6) | ⭕ | IDX* | 소프트 삭제        |

### 인덱스 설정(IDX)

1. IDX(userId, deletedAt)<br />
내가 참여중인 채팅방을 확인하는 일이 많다고 생각해 인덱스를 설정했습니다.<br /><br />

2. IDX(chatRoomId, deletedAt)<br />
특정 채팅방에 참여중인 참여자를 확인하는 일이 많다고 생각해 인덱스를 설정했습니다.

---

## Message — 메시지

> 채팅방 내 실제 메시지 데이터
> 

### 기능적 역할

- 텍스트/파일 메시지 저장
- 읽음 처리 기준 엔티티

### PK / FK

- PK: id
- FK: chatRoomId → ChatRoom.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| chatRoomId | BIGINT | ❌ | IDX*, FK | 채팅방 |
| messageType | VARCHAR(20) | ❌ |  | TEXT / FILE |
| content | VARCHAR(3000) | ⭕ |  | 메시지 내용 |
| isDeleted | TINYINT(1) | ❌ |  | 삭제 여부 |
| sentAt | DATETIME(6) | ❌ | IDX* | 전송 시간 |
| senderType | VARCHAR(20) | ❌ |  | USER / AI |
| senderId | BIGINT | ⭕ |  | 발신자 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(chatRoomId, deletedAt, sentAt) <br />
특정 채팅방에서 발송된 메시지를 시간순으로 정렬하는 일이 많다고 생각해 인덱스를 설정했습니다.

---

## MessageImage — 메시지 이미지

> 메시지에 첨부된 이미지 관리
> 

### PK / FK

- PK: id
- FK: messageId → Message.id
- FK: imageId → Image.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| messageId | BIGINT | ❌ | IDX*, FK | 메시지 |
| imageId | BIGINT | ❌ | FK | 이미지 |
| sortOrder | INTEGER | ❌ |  | 이미지 순서 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(messageId, deletedAt) <br />
특정 메시지에 대한 이미지를 조회하는 일이 많다고 생각해 인덱스를 설정했습니다.

---

# 📄 Terms Domain

## Terms — 약관

> 약관 종류 및 활성 상태 관리
> 

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| name | VARCHAR(50) | ❌ |  | 약관명 |
| termsType | VARCHAR(20) | ❌ |  | MANDATORY / OPTIONAL |
| isActive | TINYINT(1) | ❌ |  | 활성 여부 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ |  | 소프트 삭제 |


---

## TermsSign — 약관 동의

> 사용자 약관 동의 이력 저장
> 
- FK: userId → Users.id
- FK: termsId → Terms.id

| 컬럼 | 타입 | NULL | KEY | 역할 |
| --- | --- | --- | --- | --- |
| id | BIGINT | ❌ | PK | 식별키 |
| userId | BIGINT | ❌ | IDX*, FK | 유저 |
| termsId | BIGINT | ❌ | IDX*,FK | 약관 |
| isAgreed | TINYINT(1) | ❌ | IDX* | 동의 여부 |
| createdAt | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(userId, termsId , isAgreed, deletedAt) <br />
특정 약관 내용에 대한 유저의 동의 여부에 대해  조회가 많다고 생각해 유저아이디를 활용한
동등 조건 비교를 최상단에 둬서 범위를 효과적으로 줄일 수 있도록 인덱스를 설정했습니다.

---

# 📊 Report Domain

## Report — 기간 리포트

> 주간/월간 등 기간 단위 성취 리포트
> 
- FK: userId → Users.id

| 컬럼                    | 타입          | NULL | KEY | 역할        |
|-----------------------|-------------| --- | --- |-----------|
| id                    | BIGINT      | ❌ | PK | 식별키       |
| userId                | BIGINT      | ❌ | IDX*, FK | 유저        |
| startDate             | DATE        | ❌ | IDX* | 시작일       |
| endDate               | DATE        | ❌ |  | 종료일       |
| aiReportResponseLimit | INTEGER     | ❌ |  | AI 응답 사용 제한량 |
| aiReportResponseUsed  | INTEGER     | ❌ |  | AI 응답 사용량 |
| createdAt             | DATETIME(6) | ❌ |  | 생성 시간     |
| updatedAt             | DATETIME(6) | ❌ |  | 수정 시간     |
| deletedAt             | DATETIME(6) | ⭕ | IDX* | 소프트 삭제    |

### 인덱스 설정(IDX)

1. IDX(userId, startDate, deletedAt)<br />
특정 유저의 특정 시간대 리포트를 조회하는 일이 많다고 생각해 유저 아이디를 활용해
동등 조건 비교를 통해 효과적으로 범위를 줄일 수 있도록 인덱스를 설정했습니다.

---

## ReportDailyStat — 일자 성취 통계

> 리포트 기간 내 일자별 성취율
> 
- FK: reportId → Report.id

| 컬럼              | 타입 | NULL | KEY | 역할 |
|-----------------| --- | --- | --- | --- |
| id              | BIGINT | ❌ | PK | 식별키 |
| reportId        | BIGINT | ❌ | IDX*, FK | 리포트 |
| reportDate      | DATE | ❌ |  | 일자 |
| achievementRate | INTEGER | ❌ |  | 성취율(0~100) |
| createdAt       | DATETIME(6) | ❌ |  | 생성 시간 |
| updatedAt       | DATETIME(6) | ❌ |  | 수정 시간 |
| deletedAt       | DATETIME(6) | ⭕ | IDX* | 소프트 삭제 |

### 인덱스 설정(IDX)

1. IDX(reportId, deletedAt) <br />
리포트에 대한 일자별 성취율을 조회하는 일이 많다고 생각해 유저 아이디를 활용해
동등 조건 비교를 통해 효과적으로 범위를 줄일 수 있도록인덱스를 설정했습니다.

---

## ReportChatMessage — 리포트 챗봇 대화 내역

> 리포트 내 챗봇 대화 내역
>
- FK: reportId → Report.id

| 컬럼          | 타입            | NULL | KEY | 역할           |
|-------------|---------------| -- | --- |--------------|
| id          | BIGINT        | ❌ | PK | 식별키          |
| reportId    | BIGINT        | ❌ | IDX*, FK | 리포트          |
| messageType | VARCHAR(20)   | ❌ |  | 메시지 타입       |
| content     | VARCHAR(3000) | ⭕ |  | 메시지 내용       |
| isDeleted   | TINYINT(1)    | ❌ |  | 삭제 여부        |
| sentAt      | DATETIME(6)   | ❌ | IDX* | 발송 시간        |
| senderType  | VARCHAR(20)   | ❌ |  | 메시지 발송 주체 타입 |
| createdAt   | DATETIME(6)   | ❌ |  | 생성 시간        |
| updatedAt   | DATETIME(6)   | ❌ |  | 수정 시간        |
| deletedAt   | DATETIME(6)   | ⭕ | IDX* | 소프트 삭제       |

### 인덱스 설정(IDX)

1. IDX(reportId, deletedAt, sentAt) <br />
   특정 리포트에 대해 삭제되지않은 대화 내역을 발송 시간 기준으로 정렬하는 일이 많다고 생각해 인덱스를 설정했습니다.