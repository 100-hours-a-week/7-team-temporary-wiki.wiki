# DB Migration Kafka 설계 초안

## 배경
- DB Migration 중 트래픽 전환 시 데이터 유실이 발생하는 문제를 해결한다.
- 기존 DB와 신규 DB를 일정 기간 병렬로 운영해야 하므로, 변경 이벤트를 안전하게 전달하는 경로가 필요하다.

## 목표
- 데이터 유실 없는 DB 전환 (write path 전환 시 손실 최소화)
- 전환 기간 동안 기존/신규 DB의 데이터 정합성 유지
- 장애 시 재처리 가능한 이벤트 전달 구조 확보

## 범위
- 전체 DB 변경 이벤트를 대상에 포함한다.
- 초기 단계는 핵심 도메인(예: users/schedules/reflections)부터 적용하고, 나머지 테이블은 단계적으로 확장한다.
  - 단일 마이그레이션 프로젝트 안에서 Phase로 나눠 진행한다.

## 결정 사항 (초안 확정)
### 1) 브로커 구성: 3대
- **결정:** 운영은 3대 브로커 구성
- **이유:** 1대 장애 시에도 서비스 유지 가능, 최소한의 내고장성 확보

### 2) 전달 보장 모델: At-least-once
- **결정:** at-least-once + 멱등성 처리
- **이유:** 정확히 한 번(EOS)은 구현 복잡도가 높고, DB까지 완전한 정확히 한 번을 보장하려면 추가 설계가 필요하다.
  전환 기간의 안정성/개발 비용 균형을 위해 at-least-once가 현실적이다.

### 3) Producer 전략: Outbox 패턴
- **결정:** Outbox 테이블 + Relay로 Kafka 전송
- **이유:** DB 변경과 이벤트 발행을 트랜잭션으로 묶어 정합성을 확보할 수 있다.
  직접 produce는 실패 시 정합성 문제가 생길 수 있다.

### 4) Consumer 전략: Upsert + eventId 기반 멱등성
- **결정:** 신규 DB는 upsert 처리, eventId 저장으로 중복 제거
- **이유:** at-least-once 환경에서 중복 이벤트를 안정적으로 흡수해야 한다.

### 5) 전환 시나리오: A (스냅샷 + 변경분 동기화)
- **결정:** 스냅샷 적재 후 Kafka 변경분 동기화
- **이유:** 전체 DB 이전에 가장 안전하고 일반적인 방식이며,
  대량 백필과 변경분 동기화를 분리해 검증이 쉽다.
  dual-write보다 코드 침투가 적고 운영 위험이 낮다.

## 운영 시나리오 (상세, Cloud/BE 공동 관점)
### 단계 0: 준비
- **Cloud**
  - 신규 DB 스키마/인덱스 구성 완료
  - Kafka 클러스터 3대 구성, 토픽 생성
  - 스냅샷/백필 경로(덤프, ETL, DMS 등) 확정
- **Backend**
  - Outbox 테이블/Relay 준비
  - 이벤트 스키마 확정 및 컨슈머 구현
  - 멱등성/재시도/DLQ 정책 코드로 반영

### 단계 1: Kafka ON (변경 이벤트 수집 시작)
- **Backend**
  - Outbox/Relay ON
  - 모든 변경 이벤트를 Kafka에 발행 시작
  - 컨슈머는 신규 DB 반영 대기
- **Cloud**
  - Kafka 토픽/컨슈머 상태 모니터링

### 단계 2: 스냅샷(백필)
- **Cloud**
  - 기존 DB 전체 스냅샷을 신규 DB로 적재
  - 백필 완료 시점의 기준 시간 `T0` 기록
- **Backend**
  - `T0` 이전 이벤트는 스킵 처리
  - `T0` 이후 이벤트만 신규 DB에 적용

### 단계 3: 정합성 검증
- **Cloud**
  - 도메인별 검증 쿼리 수행 (count, sum, checksum)
  - 주요 테이블 기준 건수/샘플 비교
- **Backend**
  - 이벤트 처리 실패율/재시도/중복 처리율 모니터링

### 단계 4: Read 전환
- **Cloud**
  - 읽기 트래픽을 신규 DB로 전환
  - 이슈 발생 시 즉시 롤백 가능하도록 유지
- **Backend**
  - 읽기 경로에서 신규 DB 조회 지원

### 단계 5: Write 전환
- **Cloud/Backend**
  - 쓰기 경로를 신규 DB로 전환
  - Outbox/Relay는 일정 기간 유지

### 단계 6: 안정화 및 정리
- **Cloud**
  - 기존 DB read-only 또는 종료
- **Backend**
  - 이벤트 발행 OFF
  - DLQ 잔여 처리 완료 후 토픽 정리

## Kafka 브로커 구성
- 프로덕션 권장: 브로커 3대 이상
  - 3대는 최소한의 내고장성(1대 장애 시 서비스 유지)을 확보하는 기본 구성
  - 복제 계수(replication.factor) 3, min.insync.replicas 2를 권장
- 개발/스테이징: 1대 또는 2대로 시작 가능하나, 운영과 동일한 장애 시나리오 검증은 어렵다.

## 전달 보장 모델
### At-least-once (최소 한 번)
- 메시지가 중복될 수 있으나 유실은 없다.
- 소비자는 멱등성을 가져야 한다.
- 운영/구현 난이도가 낮아 실무 기본값으로 많이 사용된다.

### Exactly-once (정확히 한 번)
- 중복/유실 없이 정확히 한 번 처리.
- Kafka 트랜잭션, EOS 설정, 컨슈머-프로듀서 트랜잭션 관리가 필요.
- 복잡도가 높고, DB까지 정확히 한 번을 보장하려면 추가 설계가 필요.

## 이벤트 모델
### 이벤트 유형
- Create/Update/Delete에 대한 변경 이벤트
- 예: user.created, schedule.updated, reflection.deleted

### 이벤트 공통 필드 (예시)
- eventId (UUID)
- aggregateType (USER, SCHEDULE, REFLECTION ...)
- aggregateId (PK)
- eventType (CREATED/UPDATED/DELETED)
- occurredAt (ISO-8601)
- payload (변경 내용)

## 멱등성 설계 (상세)
### 1) eventId 기반 멱등 테이블
- 신규 DB에 `event_apply_log` 테이블을 둔다.
- (eventId, aggregateType, aggregateId)로 유니크 인덱스를 둔다.
- 이벤트 처리 전에 `event_apply_log` insert 시도:
  - 성공: 처리 진행
  - 실패(중복): 이미 적용된 이벤트로 판단하고 스킵

### 2) aggregateVersion (선택)
- 도메인별 version 컬럼을 둔다.
- 컨슈머는 동일 aggregateId에 대해 더 큰 version만 처리한다.
- eventId + version을 함께 쓰면 중복/순서 문제를 완화한다.

### 3) 적용 순서 및 커밋 규칙
- 처리 순서: 멱등 로그 기록 → 데이터 upsert → consumer offset commit
- 실패 시: offset commit 금지, 재처리로 넘김

## 실패 처리 및 재시도 (상세)
### 소비 실패 재시도
- 소비 단계에서 예외 발생 시:
  - 현재는 기본 동작으로 무한 재시도 (offset 미커밋)
- 재시도 후에도 실패하면 DLQ로 보낸다.

### 재처리 전략
- DLQ 이벤트를 별도 배치로 재처리한다.
- 재처리 시에도 eventId로 멱등성을 보장한다.
- 재처리 배치는 일정 주기(예: 5~10분)로 실행한다.

## DLQ 처리 (상세)
- DLQ 토픽 규칙: `{topic}.DLQ`
- DLQ 적재 기준:
  - 재시도 초과
  - 스키마 검증 실패
  - 외부 의존성 오류 지속
- 운영 방식:
  - DLQ 적재량 모니터링
  - 재처리 배치/수동 재처리 툴 제공
  - DLQ 소비 재시도 실패 시 알람(슬랙/이메일)

## 전체 테이블 Kafka 적재 방식에 대한 의견
### 모든 테이블 변경 이벤트를 Kafka로 전달하는 방식
- 장점: 신규 DB에 변경분을 빠짐없이 전달 가능
- 단점: 이벤트 수 폭증, 토픽/스키마 관리 복잡, 불필요한 이벤트 생성

### 권장 방식
- "도메인 이벤트 중심"으로 필요한 변경만 이벤트화
- Outbox에 필요한 테이블만 기록하고 점진적으로 확장
- 전체 테이블을 한 번에 이벤트화하는 방식은 운영 복잡도가 커서 비추천

### 파티션 키
- 일반적으로 userId 또는 aggregateId 기준
- 동일 사용자에 대한 이벤트 순서 보장을 위해 userId 사용 권장

## Producer 전략
### 1) Outbox 패턴
- DB 트랜잭션에 변경 데이터와 outbox 테이블 기록을 같이 저장
- 별도 relay가 outbox -> Kafka로 전송
- 장점: DB 변경과 이벤트 발행의 정합성 확보
- 단점: outbox/relay 구성 필요

### 2) 직접 Produce
- 서비스에서 DB 저장 직후 Kafka 전송
- 장점: 구현 단순
- 단점: DB 저장 성공, Kafka 전송 실패 시 정합성 깨짐 가능

## 구현 상태 (Backend, 현재 반영됨)
### 버전 설계 (현재 반영됨)
- 모든 JPA 엔티티에 `@Version` 필드 추가
- 각 도메인 테이블에 `version BIGINT` 컬럼 추가
- Outbox 이벤트에 `event_version` 저장
- Outbox payload에 `version` 포함

### 파티셔닝 전략 (현재 반영됨)
- Kafka key는 `aggregateId` 사용
  - 동일 엔티티(PK 기준) 이벤트 순서 보장
  - 유저 단위 전역 순서가 필요한 경우에만 `userId` 파티셔닝 고려

### Outbox 이벤트 기록
- 공통 서비스: `OutboxEventService`
  - `recordCreated/Updated/Deleted` 호출 시 `outbox_event`에 event 저장
  - payload는 대상 레코드의 주요 컬럼 스냅샷으로 기록 (version 포함)
    - `OutboxPayloadMapper`를 통해 문자열 기반 Map으로 직렬화
- 적용된 도메인(전부 반영)
  - User, UserImage, Image, DayPlan, Schedule, ScheduleHistory
  - Reflection, ReflectionImage
  - Notification, UserFcmToken
  - TermsSign, Issue

### Outbox Relay (Producer)
- Outbox 조회 후 Kafka publish
  - 메시지 포맷: `OutboxMessage`
  - 토픽: `kafka.topics.domain-events`
- 스케줄러
  - `kafka.outbox.fixed-delay-ms`
  - `kafka.outbox.batch-size`
- Kafka 전송 실패 시
  - `outbox_event.status = FAILED`
  - `retry_count` 증가, `last_error` 기록

### Outbox 재시도 정책
- 실패 레코드 재큐잉 스케줄러
  - `kafka.outbox.retry.fixed-delay-ms`
  - `kafka.outbox.retry.delay-ms`
  - `kafka.outbox.retry.max-attempts`
  - `kafka.outbox.retry.batch-size`
- 조건
  - `status = FAILED`
  - `retry_count < max-attempts`
  - `updated_at <= now - retry.delay`
- 동작
  - 조건 충족 시 `status = PENDING`으로 전환 (재발행 대상)

## 환경 설정 예시 (운영/테스트 분리)
> 실제 적용은 Cloud/Backend 환경에 맞게 변수값만 교체한다.

### 운영 (application-prod.yml 예시)
```yaml
kafka:
  enabled: true
  producer:
    enabled: true
  consumer:
    enabled: false
  topics:
    domain-events: domain.events.v1
    dlq: domain.events.v1.DLQ

migration:
  enabled: false
```

### 마이그레이션 컨슈머 전용 (application-migration.yml 예시)
```yaml
kafka:
  enabled: true
  producer:
    enabled: false
  consumer:
    enabled: true
  topics:
    domain-events: domain.events.v1
    dlq: domain.events.v1.DLQ

migration:
  enabled: true
  datasource:
    url: jdbc:mysql://<migration-host>:3306/migration
    username: migration
    password: migration
```

### 로컬 테스트 (application-local.yml 예시)
```yaml
kafka:
  enabled: true
  producer:
    enabled: true
  consumer:
    enabled: true
  topics:
    domain-events: domain.events.v1
    dlq: domain.events.v1.DLQ

migration:
  enabled: true
  datasource:
    url: jdbc:mysql://localhost:3306/migration
    username: migration
    password: migration
```

## Consumer 전략
### 기본 원칙
- at-least-once 전제: 중복 이벤트를 처리해도 결과가 동일하도록 설계
- 업서트(upsert) + 버전 가드(event_version) 기반 처리
  - `event_version`이 현재 `version`보다 큰 경우에만 적용
  - 늦게 도착한 과거 이벤트는 자동 스킵

### 멱등성 설계
- eventId를 신규 DB에 기록하여 중복 처리 방지
- 또는 aggregateId + version 기반으로 처리

### 실패 처리
- 소비 실패 시 재시도
- 재시도 초과 시 DLQ로 이동 후 수동/배치 재처리

## Consumer 구현 상세 (현재 반영됨)
### 컨슈머 동작
- `MigrationEventConsumer`가 `domain-events` 토픽을 수신
- 처리 성공 시에만 수동 ACK 수행
- 실패 시 예외를 던져 error handler가 재시도/복구 처리

### 멱등성/적용 로그
- `event_apply_log`에 `event_id` 기록 후 적용
- `migration_event_log`에 성공/실패 이력 저장
  - 두 테이블 모두 `event_version` 기록

### 업서트 처리
- `MigrationUpsertService`에서 테이블별 `INSERT ... ON DUPLICATE KEY UPDATE`
- 신규 DB 기준으로 데이터 반영
  - 모든 upsert는 `values(version) > version` 조건으로 적용

### 컨슈머 재시도/DLQ
- 현재는 기본 재시도(무한)로 동작
- 추후 재시도 횟수/백오프/DLQ 전환 정책 확정 후 반영 예정

## DLQ 설계 (현재 반영됨)
### Producer DLQ
- Outbox 전송 실패 이벤트를 DLQ 토픽으로 이동
- 스케줄러 기반으로 DLQ 전송 처리

### Consumer DLQ
- 현재는 미적용
- 추후 재시도 초과 시 DLQ publish 적용 예정

---

## 다이어그램

### Outbox → Kafka → Migration Consumer 흐름
```mermaid
sequenceDiagram
  participant APP as Backend(Service)
  participant DB as Primary DB
  participant OB as Outbox Relay
  participant K as Kafka
  participant MC as Migration Consumer
  participant MDB as Migration DB

  APP->>DB: Write domain data
  APP->>DB: Insert outbox_event (same tx)
  OB->>DB: Poll outbox_event (PENDING)
  OB->>K: Publish OutboxMessage
  MC->>K: Consume
  MC->>MDB: Upsert target tables
  MC->>MDB: Insert event_apply_log
  MC-->>K: Ack commit
```

### Outbox 상태 전이
```mermaid
stateDiagram-v2
  [*] --> PENDING
  PENDING --> SENT: publish success
  PENDING --> FAILED: publish error
  FAILED --> PENDING: retry scheduler
  FAILED --> DLQ: dlq scheduler (retry_count >= max)
```

### 마이그레이션 전환 시나리오
```mermaid
sequenceDiagram
  participant BE as Backend
  participant K as Kafka
  participant C as Cloud
  participant ODB as Old DB
  participant NDB as New DB

  BE->>K: Start producing change events
  C->>ODB: Snapshot export
  C->>NDB: Snapshot import (T0 기준)
  BE->>K: Continue producing
  C->>NDB: Validate (counts/checksum)
  C->>NDB: Read traffic switch
  C->>NDB: Write traffic switch
```

---

## 스모크 테스트 시나리오 (정답지 수준, 상세)

### 공통 준비
1) Kafka 토픽 생성
   - `domain.events.v1`
   - `domain.events.v1.DLQ`
2) 신규 DB 스키마 준비
3) 환경 변수/프로파일 확인
   - Producer: `kafka.enabled=true`, `kafka.producer.enabled=true`
   - Consumer: `kafka.enabled=true`, `kafka.consumer.enabled=true`, `migration.enabled=true`

### 시나리오 1: 단건 생성 흐름 검증 (정상)
**목표:** Outbox → Kafka → Migration DB 반영까지 정상 동작 확인  
**절차:**
1) Primary DB에 사용자 1건 생성 (서비스 API 또는 직접 insert)
2) `outbox_event`에 기록 생성 여부 확인
3) Outbox Relay가 Kafka publish 했는지 확인
4) Migration DB의 `users` 테이블 upsert 확인
5) `event_apply_log`에 eventId 기록 확인  
**기대 결과:** Migration DB에 동일 PK/컬럼 값이 반영됨

### 시나리오 2: 중복 이벤트 멱등성 검증
**목표:** 동일 eventId 중복 처리 방지 확인  
**절차:**
1) 동일 eventId를 강제로 2회 publish
2) Consumer 처리 결과 확인  
**기대 결과:** `event_apply_log` 유니크 제약으로 1회만 적용

### 시나리오 3: Update Upsert 검증
**목표:** UPDATE 이벤트가 Migration DB에 정상 반영되는지 확인  
**절차:**
1) 기존 사용자 닉네임 변경
2) Kafka 이벤트 소비 후 Migration DB 확인  
**기대 결과:** `users.nickname` 업데이트

### 시나리오 4: Delete 이벤트 검증
**목표:** 삭제 이벤트가 Migration DB에 반영되는지 확인  
**절차:**
1) soft delete 처리 (deleted_at 업데이트)
2) Migration DB 반영 확인  
**기대 결과:** `deleted_at` 동일 값 반영

### 시나리오 5: FK 순서 문제 검증
**목표:** 자식 테이블 이벤트가 먼저 와도 안정적으로 처리되는지 확인  
**절차:**
1) 의도적으로 child 이벤트를 먼저 publish
2) consumer 실패 로그 확인  
**기대 결과:** 현재는 실패 후 재시도로 반복(기본 동작)
**후속:** 재시도 정책 확정 후 DLQ 전환 고려

### 시나리오 6: 소비 실패 로그 확인
**목표:** 실패 시 이벤트 로그 적재 확인  
**절차:**
1) 스키마 불일치 payload를 publish
2) consumer 오류 확인  
**기대 결과:** `migration_event_log`에 실패 이력 기록

### 시나리오 7: 생산 실패 및 DLQ 흐름 검증 (Producer)
**목표:** Producer 장애 시 DLQ 이동 확인  
**절차:**
1) Kafka 장애 상태에서 Outbox Relay 실행
2) `outbox_event` 상태/재시도 횟수 확인
3) DLQ 스케줄러 동작 확인  
**기대 결과:** DLQ 토픽에 실패 이벤트 적재

### 시나리오 8: Read/Write 전환 전후 비교
**목표:** 전환 시 데이터 정합성 유지 확인  
**절차:**
1) T0 이전 스냅샷 적재 완료
2) T0 이후 이벤트 적용 중임을 확인
3) Read 전환 후 주요 API 결과 비교  
**기대 결과:** 응답 데이터 정합성 일치

### 체크리스트 (결과 기록)
- [ ] Outbox 기록 생성
- [ ] Kafka publish 성공
- [ ] Migration DB upsert 성공
- [ ] event_apply_log 기록 확인
- [ ] 중복 이벤트 스킵 확인
- [ ] 장애/실패 로그 확인

---

## 추가 시나리오 (100 RPS, lag=0 불가 환경)
### 핵심 전제
- 지속적인 쓰기 유입으로 Kafka lag=0 조건을 충족하기 어려움
- 따라서 “catch-up 완료 후 전환” 대신 **버전 가드 기반 정합성 유지**가 핵심

### 처리 시나리오
1) 원 DB 쓰기 + Outbox 발행 유지
2) 스냅샷으로 신규 DB 적재
3) Kafka 이벤트를 신규 DB에 적용 (lag가 있어도 지속)
4) read 전환 (필요시 dual-read 검증)
5) write 전환 (direct write + Kafka 이벤트 동시 존재)
6) 과거 이벤트는 `event_version` 비교로 자동 스킵

### 꼬임 방지 예시
```text
Kafka: v1(create) -> v2(update) -> v3(update)
Write 전환 후 direct write로 v10 적용
이후 Kafka의 v1~v3이 늦게 와도:
event_version(1~3) <= row.version(10) → skip
```

### 요약
- lag=0 불가 환경에서는 **Upsert + Version Guard가 필수**
- 파티션 키는 aggregateId 기준을 유지하여 엔티티 단위 순서 보장

---

# QA 정답지 (질문/답변 요약)

## Q1. 방법이 맞는지?
**답:** 맞다. 단, write 전환 후에도 Kafka 리플레이가 남는 환경에서는 **Upsert + Version Guard** 없으면 정합성이 깨진다.

## Q2. 순서 보장은 어떻게?
**답:** Kafka는 **같은 키에 대해서만 순서 보장**한다.  
현재는 `aggregateId`를 key로 사용하므로 **엔티티 단위 순서만 보장**한다.  
`Kafka apply` vs `DB direct write`의 순서는 Kafka가 보장하지 못하므로 **버전 가드가 필수**다.

## Q3. 문제 정의(1~2줄)
**정의:**  
지속적인 쓰기 트래픽 환경에서 write 전환을 수행하면, Kafka 지연으로 인해 과거 이벤트가 늦게 적용되어 동일 엔티티의 최신 상태가 덮어써지는 정합성 문제가 발생한다.  
이를 방지하기 위해 이벤트 버전 기반 조건부 적용과 멱등 처리가 필요하다.

---

# 시나리오 (꼬임/역전/정합성)

## 시나리오 1: UPDATE가 CREATE보다 먼저 처리됨
```
정상 순서: v1 CREATE -> v2 UPDATE -> v3 UPDATE
처리 순서: v3 -> v1 -> v2

적용 규칙: event_version > row.version
결과:
v3 적용(INSERT), v1/v2는 version 낮아 스킵
```

## 시나리오 2: write 전환 이후 direct write가 먼저 반영됨
```
Kafka에 v1~v3 존재
write 전환 후 direct write로 v10 반영
이후 v1~v3 도착 -> 모두 스킵
```

## 시나리오 3: DELETE/UPDATE가 뒤엉킴
```
v10 UPDATE -> v11 DELETE -> v12 UPDATE
처리 순서: v12 -> v11 -> v10
결과: v12 적용, v11/v10 스킵
```

## 시나리오 4: Read 전환 직후 stale read
```
Migration DB는 v1 상태
원 DB는 v3 상태
read 전환 시 GET은 v1을 반환 (stale)
```

## 시나리오 5: Read-Modify-Write 꼬임
```
GET에서 v1 읽음
실제 최신은 v3
v1 기반 PUT 수행 시 최신 상태를 덮어씀 (lost update)
```

## 시나리오 6: Create 직후 Read 404
```
create 이벤트는 Kafka에 있지만 migration DB 반영 전
read 전환 상태에서 GET -> 404
```

---

# 해결 전략 (정리)

## A. Catch-up 후 전환 (이론형)
- lag=0 또는 watermark 달성 후 write 전환
- 100 RPS 지속 환경에서는 현실적으로 어려움

## B. Upsert + Version Guard (현실적 1순위)
- lag=0 불가 환경에서 가장 안정적
- `event_version > row.version` 조건 적용
- write 전환 후에도 과거 이벤트는 자동 스킵

## C. Write-through Kafka (정합성 최강, 운영 난이도 높음)
- App -> Kafka -> Consumer -> DB
- 지연 증가, 장애 시 write 중단 리스크

## D. Debezium/Connect 기반 (구현 수단)
- CDC 생성/싱크 자동화
- 버전 가드/순서 문제는 별도 설계 필요

---

# 구현 정책 (코드 반영 내용)

## 이벤트 버전 (event_version)
- `outbox_event`, `event_apply_log`, `migration_event_log`에 `event_version` 기록
- payload에 `version` 포함

## Upsert + Version Guard
- 모든 테이블 upsert에 `values(version) > version` 조건 적용
- 늦게 도착한 과거 이벤트는 적용 스킵

## Delete 처리
- soft delete + version guard 전제로 구현
- delete 이벤트에서 `deleted_at`이 없으면 `occurredAt`을 삭제 시각으로 사용

## Read 정합성 완화 (Redis 캐시)
- 목적: create/update 직후 read 404 및 stale read 완화
- TTL: 5초
- 저장 시점: create/update 성공 후 (트랜잭션 커밋 이후)
- 갱신 규칙: `incoming.version > cached.version`일 때만 덮어쓰기
- 캐시 키: `user:{id}`, `reflection:{id}`, `dayplan:{id}`
- 캐시 payload: 최소 응답 필드만 (민감정보/연관관계 제외)

---

# 다이어그램 (추가)

## write 전환 후 경쟁 구간
```mermaid
sequenceDiagram
  participant App
  participant MDB as Migration DB
  participant K as Kafka
  participant C as Consumer

  App->>MDB: Direct Write (v10)
  K-->>C: Old Events (v1~v3)
  C->>MDB: Apply if event_version > row.version
  Note over MDB: v1~v3 skipped
```

## version guard 적용 흐름
```mermaid
flowchart TD
  E[Event arrives] --> V{event_version > row.version?}
  V -- yes --> A[Apply Upsert]
  V -- no --> S[Skip]
```

---

# DB 스키마 (Kafka/Migration 테이블)
```sql
CREATE TABLE IF NOT EXISTS outbox_event (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  event_id CHAR(36) NOT NULL,
  aggregate_type VARCHAR(50) NOT NULL,
  aggregate_id VARCHAR(50) NOT NULL,
  event_type VARCHAR(20) NOT NULL,
  event_version BIGINT NOT NULL DEFAULT 0,
  occurred_at DATETIME(6) NOT NULL,
  payload LONGTEXT NOT NULL,
  status VARCHAR(20) NOT NULL,
  retry_count INT NOT NULL,
  last_error VARCHAR(1000) NULL,
  created_at DATETIME(6) NOT NULL,
  updated_at DATETIME(6) NOT NULL,
  INDEX idx_outbox_status_updated (status, updated_at),
  INDEX idx_outbox_event_id (event_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS event_apply_log (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  event_id CHAR(36) NOT NULL,
  aggregate_type VARCHAR(50) NOT NULL,
  aggregate_id VARCHAR(50) NOT NULL,
  event_type VARCHAR(20) NOT NULL,
  event_version BIGINT NOT NULL DEFAULT 0,
  applied_at DATETIME(6) NOT NULL,
  UNIQUE KEY uk_event_apply_log_event_id (event_id),
  INDEX idx_event_apply_log_aggregate (aggregate_type, aggregate_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS migration_event_log (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  event_id CHAR(36) NOT NULL,
  aggregate_type VARCHAR(50) NOT NULL,
  aggregate_id VARCHAR(50) NOT NULL,
  event_type VARCHAR(20) NOT NULL,
  event_version BIGINT NOT NULL DEFAULT 0,
  occurred_at DATETIME(6) NOT NULL,
  payload LONGTEXT NOT NULL,
  created_at DATETIME(6) NOT NULL,
  INDEX idx_migration_event_log_event_id (event_id),
  INDEX idx_migration_event_log_aggregate (aggregate_type, aggregate_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

---

# 운영 설정 정리 (정답지)

## 환경 변수 (Kafka/Migration/Redis)
- `KAFKA_BOOTSTRAP_SERVERS`
- `KAFKA_CONSUMER_GROUP_ID`
- `KAFKA_AUTO_OFFSET_RESET`
- `KAFKA_PRODUCER_ACKS`
- `KAFKA_LISTENER_ACK_MODE`
- `KAFKA_ENABLED`
- `KAFKA_PRODUCER_ENABLED`
- `KAFKA_CONSUMER_ENABLED`
- `KAFKA_OUTBOX_FIXED_DELAY_MS`
- `KAFKA_OUTBOX_BATCH_SIZE`
- `KAFKA_OUTBOX_DLQ_FIXED_DELAY_MS`
- `KAFKA_OUTBOX_DLQ_BATCH_SIZE`
- `KAFKA_OUTBOX_RETRY_FIXED_DELAY_MS`
- `KAFKA_OUTBOX_RETRY_DELAY_MS`
- `KAFKA_OUTBOX_RETRY_MAX_ATTEMPTS`
- `KAFKA_OUTBOX_RETRY_BATCH_SIZE`
- `KAFKA_DOMAIN_EVENTS_TOPIC`
- `KAFKA_DOMAIN_EVENTS_DLQ_TOPIC`
- `MIGRATION_ENABLED`
- `MIGRATION_DB_URL`
- `MIGRATION_DB_USERNAME`
- `MIGRATION_DB_PASSWORD`
- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_PASSWORD`

## 토픽 (사전 생성 권장)
- domain events: `domain.events.v1`
- DLQ: `domain.events.v1.DLQ`

## 토픽 생성 명령 (1 브로커)
```bash
kafka-topics.sh --create --topic domain.events.v1 \
  --bootstrap-server <broker>:9092 --partitions 1 --replication-factor 1

kafka-topics.sh --create --topic domain.events.v1.DLQ \
  --bootstrap-server <broker>:9092 --partitions 1 --replication-factor 1

kafka-configs.sh --bootstrap-server <broker>:9092 \
  --entity-type topics --entity-name domain.events.v1 \
  --alter --add-config retention.ms=604800000
```

## 1 브로커 운영 체크리스트
- `replication.factor=1`, `min.insync.replicas=1`
- `KAFKA_BOOTSTRAP_SERVERS`는 `advertised.listeners`와 동일하게
- client가 외부에서 접근하는 주소를 사용
### 목적
- 재시도 한도를 초과한 이벤트를 분리해 운영/분석 가능한 큐로 이동

### DLQ 전환 기준
- `retry_count >= kafka.outbox.retry.max-attempts`
- 스키마 검증 실패, 직렬화 실패 등 "재시도 무의미" 에러

### 동작 흐름
1) Outbox publish 실패
2) 재시도 스케줄러에서 일정 횟수 재큐잉
3) 재시도 한도 초과 시:
   - DLQ 토픽으로 publish
   - outbox 상태는 `FAILED` 유지 + `last_error` 업데이트
   - 운영 알람 발생

### DLQ 메시지 포맷
- 본문은 `OutboxMessage` 그대로 사용
- header로 `dlqReason`, `failedAt`, `retryCount` 추가 (예정)

### 운영 정책
- DLQ 컨슈머는 기본적으로 OFF
- 운영자가 원인 분석 후 수동 재처리 스크립트 실행
  - 재처리 시에도 eventId 멱등성 보장

## 설정 예시 (application.yml)
```yaml
kafka:
  enabled: true
  producer:
    enabled: true
  topics:
    domain-events: domain.events.v1
    dlq: domain.events.v1.DLQ
  outbox:
    fixed-delay-ms: 5000
    batch-size: 200
    retry:
      fixed-delay-ms: 10000
      delay-ms: 60000
      max-attempts: 5
      batch-size: 200
```

## 전환 시나리오
### 시나리오 A: 스냅샷 + 변경분 동기화
1) Kafka ON 후 변경 이벤트 수집 시작
2) 기존 DB 전체 스냅샷 적재 (백필)
3) `T0` 이후 이벤트만 적용
3) 일정 기간 정합성 검증
4) read/write 전환

### 시나리오 B: Dual-write + Kafka
1) 일정 기간 기존 DB + 신규 DB 모두 write
2) Kafka로도 이벤트 적재
3) 정합성 검증 후 기존 DB 차단

### 시나리오 C: Kafka only (스트림 우선)
1) write는 기존 DB, 모든 변경 이벤트 Kafka 발행
2) 신규 DB는 Kafka만 소비
3) 정합성 검증 후 read 전환
4) write 전환

## 모니터링/운영(초안)
- Kafka
  - consumer lag
  - produce 실패율
  - DLQ 발생 건수
  - 토픽별 처리량
- 신규 DB
  - 이벤트 적용 실패율
  - eventId 중복 처리율
  - 정합성 검증 쿼리 결과
- 알림 기준
  - lag 급증, DLQ 증가, 처리 실패 지속

## 스냅샷 + Kafka 동시 운영 시나리오 (Cloud 관점 요약)
- **스냅샷 역할:** 대량 백필 담당 (정적 데이터 적재)
- **Kafka 역할:** 스냅샷 이후 변경분만 적용
- **전환 포인트:** `T0`(스냅샷 완료 시각) 이후 변경 이벤트만 Kafka로 전달
- **검증 포인트:** 신규 DB가 `T0` 이후 변경분을 온전히 반영했는지 확인

## A 시나리오 운영 매핑 (application.yml 예시)
### 라우팅 개념
- read/write 분리용 라우팅 모드로 전환 단계를 명시한다.
- Kafka는 변경 이벤트를 계속 수집/전달한다.

### 환경 변수 예시
```yaml
datasource:
  primary:
    url: ${PRIMARY_DB_URL}
    username: ${PRIMARY_DB_USER}
    password: ${PRIMARY_DB_PASSWORD}
  replica:
    url: ${REPLICA_DB_URL}
    username: ${REPLICA_DB_USER}
    password: ${REPLICA_DB_PASSWORD}

routing:
  mode: ${DB_ROUTING_MODE:legacy} # legacy | read_split | cutover
  read:
    source: ${READ_DB_SOURCE:primary} # primary | replica
  write:
    source: ${WRITE_DB_SOURCE:primary} # primary | replica

kafka:
  enabled: ${KAFKA_ENABLED:true}
  producer:
    enabled: ${KAFKA_PRODUCER_ENABLED:true}
  consumer:
    enabled: ${KAFKA_CONSUMER_ENABLED:true}
```

### A 시나리오 단계별 매핑
1) Kafka ON (변경 이벤트 수집 시작)
  - DB_ROUTING_MODE=legacy
  - READ_DB_SOURCE=primary
  - WRITE_DB_SOURCE=primary

2) 스냅샷/백필 진행
  - DB_ROUTING_MODE=legacy (유지)
  - Kafka consumer는 `T0` 이후 이벤트만 적용

3) Read 전환(부분)
  - DB_ROUTING_MODE=read_split
  - READ_DB_SOURCE=replica
  - WRITE_DB_SOURCE=primary

4) Write 전환
  - DB_ROUTING_MODE=cutover
  - READ_DB_SOURCE=replica
  - WRITE_DB_SOURCE=replica

5) 안정화 후 기존 DB 종료
  - legacy 연결 제거

## 정책 상세 (개발자 가이드 수준)
### 토픽/스키마 정책
- 토픽명: `{domain}.{event}.v1` (예: user.created.v1)
- 이벤트 payload는 단일 도메인 엔티티 기준
- 스키마 변경 시 v2로 분리 (호환성 유지)

### 파티션 전략
- partition key = userId (동일 사용자 순서 보장)
- userId 없으면 aggregateId 사용

### 컨슈머 처리 규칙
- 멱등 로그 테이블 insert 성공 시만 실제 반영
- DB 반영 실패 시 offset commit 금지
- 재처리 시 동일 eventId는 무시

### DLQ 운영 규칙
- DLQ 이벤트는 원본 이벤트 + 실패 사유 포함
- 재처리 배치는 retry 횟수 제한 후 알람

## 리스크 및 대응
- 중복 이벤트 -> 멱등성 처리 필수
- 순서 보장 -> 파티션 키 전략 필요
- 장기 장애 -> DLQ 및 재처리 경로 확보

## 다이어그램
### 전체 흐름
```mermaid
flowchart LR
  A[App] --> B[(Primary DB)]
  B --> C[Outbox Relay]
  C --> D[(Kafka)]
  D --> E[Consumer]
  E --> F[(New DB)]
```

### 전환 시나리오 A (스냅샷 + 변경분)
```mermaid
sequenceDiagram
  participant P as Primary DB
  participant S as Snapshot Job
  participant K as Kafka
  participant C as Consumer
  participant N as New DB

  S->>P: snapshot read
  S->>N: bulk load
  P->>K: change events
  K->>C: consume
  C->>N: upsert
```

## 결론
- 기본 운영 모델은 at-least-once + 멱등성 기반을 권장
- Outbox 패턴이 DB 변경 정합성 확보에 가장 안정적
- 전환 시나리오는 A를 기본으로 하되, 조건이 맞는 경우에만 C를 고려한다
