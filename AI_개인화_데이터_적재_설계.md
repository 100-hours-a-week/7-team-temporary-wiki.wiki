# AI 주간 적재 배치 설계서 (v1)

## 1. 배경 (Background)
- **목표:** 주간 성취도 산출과 AI 적재 작업을 안정적으로 자동화한다.
- **문제 정의:** 수동 적재/수동 검증은 반복 비용이 크고, 적재 누락/중복이 발생한다.
- **가설:** 유저 단위 배치 처리 + 명확한 실패/재시도 규칙을 두면 누락/중복을 줄이고 운영 안정성이 높아진다.

## 2. 목표가 아닌 것 (Non-goals)
- AI 모델 학습/추천 로직 설계
- AI 서버 내부 후처리 로직 변경
- 실시간(초 단위) 적재

## 3. 시스템 개요 (Architecture Summary)
- **Trigger:** 매주 일요일 22:00 실행
- **처리 단위:** 유저 단위 (Step1 → Step2 → Step3)
- **적재 대상:** AI DB (schedule, schedule_history, day_plan)
- **완료 알림:** AI API POST (/ai/v1/personalizations/ingest)
- **추적:** 유저별 적재 결과 테이블 기록

## 4. 처리 단계 (Step Design)

### Step1. 주간 성취도 산출 및 저장
**입력**
- 기간: 최근 7일
- 데이터: Schedule, DayPlan

**처리**
- 유저별 성취도 점수 계산
- 로컬 DB 저장

**출력**
- 주간 성취도 테이블 저장

**실패 처리**
- Step1 실패 시 Step2/Step3 스킵

---

### Step2. AI DB 적재
**입력**
- 유저 정보(유저 ID, 성별, 나이 등)
- 일정 데이터(schedule)
- 일정 수정 이력(schedule_history)
- day_plan 데이터

**처리**
- AI DB에 유저 단위로 적재
- AI 전용 컬럼은 null 허용(후처리 예정)

**성공 기준**
- 유저 단위 적재 완료

**실패 처리**
- Step2 실패 시 Step3 스킵
- 재시도 대상 등록

---

### Step3. 적재 완료 알림 (AI API POST)
**입력**
- userId
- periodStart
- periodEnd
- ingestedAt

**처리**
- AI API 호출
- 적재 완료 신호 전달

**성공 기준**
- HTTP 2xx 응답

**실패 처리**
- 재시도 대상 등록(최대 5회)

## 5. 유저 단위 처리 규칙
- Step1 성공 → Step2 실행
- Step2 성공 → Step3 실행
- Step1 실패 시 Step2/3 스킵
- Step2 실패 시 Step3 스킵
- Step3는 멱등성 보장 필요

## 6. 실패/재시도 정책
- **최대 재시도:** 5회
- **재시도 대상:** 네트워크 오류, 5xx, 타임아웃
- **재시도 제외:** 4xx 검증 오류, 데이터 충돌(409)
- **백오프:** 1분 → 2분 → 4분 → 8분 → 16분

## 7. 적재 추적 테이블 설계

### 목적
- 유저 단위 진행 상태 추적
- 재시도/실패 기록 근거

### 컬럼 제안
- user_id
- batch_run_date (일요일 22:00 기준)
- period_start
- period_end
- step1_status
- step2_status
- step3_status
- retry_count
- last_error
- created_at
- updated_at

### 상태 값 예시
- PENDING
- SUCCESS
- FAILED
- RETRYING

## 8. NULL 허용 정책

### Schedule
- estimated_time_range: null 허용
- focus_level: null 허용
- is_urgent: null 허용
- start_at/end_at: assignment_status가 NOT_ASSIGNED 또는 EXCLUDED이면 null 허용

### ScheduleHistory
- prev_start_at/prev_end_at: 최초 배정인 경우 null 허용
- new_start_at/new_end_at: 제외 처리 시 null 허용

### DayPlan
- AI 전용 컬럼은 null 허용

**주의:** AI 전용 컬럼 목록은 AI 팀과 합의 후 확정.

## 9. Step3 알림 API 요청 상세

### Endpoint
- POST /ai/v1/personalizations/ingest

### 요청 payload 확정안
```
{
  "userId": 123456789,
  "periodStart": "2026-01-05",
  "periodEnd": "2026-01-11",
  "ingestedAt": "2026-01-11T22:05:00+09:00"
}
```

### 응답 처리 규칙
- 200/201: 성공
- 400: 요청 구조 오류 → 재시도 제외
- 409: 데이터 충돌 → 재시도 제외
- 422: 포맷/검증 오류 → 재시도 제외
- 500/503: 재시도 대상

## 10. 실패 시나리오 예시

### 시나리오 A: Step1 실패
- Step2/3 미실행
- 추적 테이블에 Step1 FAILED 기록

### 시나리오 B: Step2 실패
- Step3 미실행
- 추적 테이블에 Step2 FAILED 기록

### 시나리오 C: Step3 5xx 실패
- 재시도 대상으로 등록
- 백오프 후 최대 5회 재시도

### 시나리오 D: Step3 4xx 실패
- 재시도 제외
- 실패 확정 기록

## 11. 관측/모니터링
- Step1/2/3 성공/실패 건수
- 재시도 횟수
- 평균 처리 시간(스텝별)
- 실패 사유 코드 집계

## 12. 다이어그램

### 12-1. 처리 흐름 (Mermaid)
```mermaid
flowchart TD
  A[Batch Trigger: Sunday 22:00] --> B[Step1: Score Calc]
  B -->|Success| C[Step2: AI DB Ingest]
  B -->|Fail| X[Mark Step1 Failed]
  C -->|Success| D[Step3: POST Notify]
  C -->|Fail| Y[Mark Step2 Failed]
  D -->|Success| E[Done]
  D -->|Fail| Z[Retry or Mark Step3 Failed]
```

### 12-2. 유저 단위 처리 (Mermaid)
```mermaid
sequenceDiagram
  participant Batch
  participant Step1
  participant Step2
  participant Step3
  Batch->>Step1: process(user)
  alt Step1 success
    Step1->>Step2: process(user)
    alt Step2 success
      Step2->>Step3: notify(user, period)
    else Step2 fail
      Step2-->>Batch: mark failed
    end
  else Step1 fail
    Step1-->>Batch: mark failed
  end
```

## 13. 구현 단계 (Phase)

### Phase 1
- Job/Step 구조 생성
- 추적 테이블 구축

### Phase 2
- Step1 계산 로직 구현
- Step2 적재 로직 구현

### Phase 3
- Step3 알림 API 구현
- 재시도/백오프 적용

### Phase 4
- 모니터링/튜닝

## 14. 확인 필요 항목
- AI 전용 컬럼 목록 확정
- Step3 응답 포맷 확정
- 재시도 제외 조건 상세 정의