# AI 요청 개선 V1 설계서

## 1. 목적
플래너 생성 AI 요청의 1차 개선안(동기 유지)을 구현하기 전에, 정량 비교 가능한 기준과 측정 절차를 확정한다.

핵심은 단건 속도보다 다음이다.
- 동시 요청 처리 안정성
- 고부하 시 에러율
- tail latency(P95/P99)

## 2. 범위
- RestClient + VirtualThread
- Redis RateLimit (INCR + TTL)
- Redis Semaphore Bulkhead
- Resilience4j Circuit Breaker
- k6 부하 테스트 + Elastic APM 비교


## 3. 문제 정의
### 3.1 사용자 관점
- 요청 1건 체감(3~5초)은 크게 변하지 않을 수 있다.
- 실질 문제는 동시 요청 시 로딩 증가와 실패율 증가다.

### 3.2 서버 관점
- 외부 AI 동기 호출이 병목이다.
- 제어가 약하면 burst에서 지연/타임아웃/오류가 급증한다.

## 4. 기술 선택 근거
대안:
- WebFlux(WebClient) 전환
- Kafka 큐잉 + Worker 비동기 분리
- 외부 AI 호출 프로토콜/인프라 재구성

이번 1차 선택:
- `RestClient + VirtualThread` + `RateLimit/Bulkhead/CircuitBreaker`

선택 이유:
1. 변경 범위 최소화
- 현재 MVC + 동기 트랜잭션 구조를 유지한 채 병목 구간(외부 AI I/O)만 우선 개선 후 추후 비동기 도입

2. 리스크 통제
- WebFlux 전환은 호출부/에러처리/관측 포인트가 크게 바뀌어 회귀 리스크가 큼
  - 호출부: `RestClient` 동기 호출 -> `WebClient(Mono/Flux)` 체인으로 변경되며 타임아웃/재시도/fallback 위치가 바뀜
  - 에러처리: `try-catch` 중심 -> `onErrorResume/onErrorMap/retryWhen` 중심으로 바뀌어 정책 불일치 위험이 생김
  - 트랜잭션: `@Transactional` 중심 동기 경계와 리액티브 체인 경계가 달라져 기존 트랜잭션 가정이 깨질 수 있음
  - DB 접근: WebFlux에서 JPA 사용은 가능하지만 JPA는 블로킹 I/O라 DB 구간은 동기적으로 동작함
  - 리액티브 일관성: 전 구간 리액티브를 원하면 DB 접근도 `R2DBC`로 전환해야 함
  - 전환 범위: WebFlux를 즉시 도입하면 애플리케이션/DB 계층을 함께 재설계할 가능성이 높아짐
  - 관측: 로그 MDC/Trace 전파 방식이 달라져 APM 지표(트랜잭션명, 에러 태깅, 지연 구간) 일관성 검증이 필요함
  - 테스트: 단위/통합 테스트가 `StepVerifier` 등 리액티브 검증 방식으로 바뀌어 회귀 테스트 범위가 커짐
- Kafka 비동기 전환은 API 계약(동기 -> 비동기), 운영/보상/재처리 설계까지 동반 필요

3. 검증 속도
- 1차 목표는 구조 개편이 아니라 \"고부하 안정성 개선\"의 빠른 검증
- k6 + APM으로 before/after를 짧은 주기로 비교 가능

4. 단계적 진화 전략
- 1차: 동기 구조 유지 + 병목/폭주 제어
- 2차: 비동기 구조로 확장

정리:
- 1차는 \"최소 변경으로 가장 큰 위험(동시성 병목)\"을 줄이는 현실적 선택이고,
- 비동기 구조 전환은 2차 개선에서 수행한다.

## 5. 현재 구조 및 수치(기준선)
- JDK: `25`
- Tomcat `maxThreads`: 기본 `200`
- Tomcat `acceptCount`: 기본 `100`
- Tomcat `minSpareThreads`: 기본 `10`
- AI timeout: `ai.planner.timeout-ms` (기본 300000ms)

근사 처리량(평균 4초, 동시 180 가정):
- `RPS ≈ 180 / 4 = 45`

즉, AI 대기 시간이 길수록 워커 점유로 처리량 한계가 빨리 내려간다.

### 5.1 근사 처리량 계산 근거
문서의 RPS 수치는 아래 근사식으로 계산했다.

- `RPS ≈ 동시 처리 가능 요청 수 / 평균 처리시간(초)`

가정:
- 유효 동시 처리 가능 요청 수: `180` (maxThreads 200에서 운영 여유 반영)
- 평균 처리시간: `4초` (AI 호출 대기 포함)

계산:
- `RPS ≈ 180 / 4 = 45`

주의:
- Capacity Planning 용 근사치다.
- 실제값은 AI 서버 응답시간, 네트워크 상태, DB/Redis 지연, 에러율에 따라 달라진다.

## 6. 성공 기준
### 6.1 성능
- 동일 부하에서 After가 Before 대비:
  - `P95` 20% 이상 개선 또는 동일 수준 유지 + 처리량 증가
  - `P99` 20% 이상 개선

### 6.2 안정성
- `http_req_failed` 감소
- 버스트 구간 5xx 급증 억제
- Circuit open 시 빠른 실패로 전체 타임아웃 전파 억제

### 6.3 제어
- RateLimit/Bulkhead reject가 의도대로 발생

## 7. 상세 설계
### 7.1 RestClient + VirtualThread
목표:
- 단건 latency 단축이 아니라 동시 처리 안정성 개선

적용 기준:
1. 외부 I/O 경계
2. 트랜잭션 핵심 write 구간 바깥

적용 지점:
- `AiPlannerClient.requestPlanner(...)` 호출 경계

### 7.2 Redis RateLimit (INCR + TTL)
- key: `ratelimit:planner:{userId}:{windowEpoch}`
- 흐름: `INCR` -> 첫 증가 시 `EXPIRE` -> 초과 시 429

### 7.3 Redis Semaphore Bulkhead
- key 예시: `bulkhead:planner:permits`
- 멀티 인스턴스 전역 동시성 상한 제어
- 초과 시 즉시 실패(503/429 정책)

### 7.4 Circuit Breaker (Resilience4j)
- 대상: AI HTTP 호출
- 초기값:
  - slidingWindowSize=50
  - failureRateThreshold=50
  - slowCallDurationThreshold=2s
  - slowCallRateThreshold=60
  - waitDurationInOpenState=30s
  - half-open calls=5

## 8. 기대 성능(초기 목표치)
- Bulkhead 동시 실행 상한: `180`
- RateLimit: 사용자당 `5 req / 60 sec`

평균 4초 기준 목표:
- Before: `40~50 RPS`
- After: `45~60 RPS`

개선 목표:
- 처리량: `+30% ~ +50%`
- P95/P99: `20%+ 개선`
- 버스트 실패율: `30%+ 감소`

## 9. 측정/비교 절차 (k6 + APM)
### 9.1 공통 원칙
- Before/After 동일 조건
- 각 시나리오 3회 반복, 중앙값 비교

### 9.2 시나리오
1. Baseline
2. Peak Burst
3. Sustained
4. AI Failure Injection

### 9.3 최소 비교표
| 지표 | Before | After | 판정 |
|---|---:|---:|---|
| RPS |  |  |  |
| P95 (ms) |  |  |  |
| P99 (ms) |  |  |  |
| Error rate (%) |  |  |  |
| Timeout count |  |  |  |
| RateLimit reject |  |  |  |
| Bulkhead reject |  |  |  |
| Circuit open count |  |  |  |

## 10. 운영 파라미터
필요성:
1. 환경별 트래픽 차이
2. 무중단 튜닝 필요
3. 장애 시 즉시 방어 강도 조정

권장:
- `PLANNER_RATE_LIMIT_WINDOW_SEC`
- `PLANNER_RATE_LIMIT_MAX`
- `PLANNER_BULKHEAD_MAX_CONCURRENCY`
- `PLANNER_BULKHEAD_ACQUIRE_TIMEOUT_MS`
- `PLANNER_CB_SLIDING_WINDOW_SIZE`
- `PLANNER_CB_FAILURE_RATE_THRESHOLD`
- `PLANNER_CB_SLOW_CALL_DURATION_MS`
- `PLANNER_CB_WAIT_OPEN_MS`

