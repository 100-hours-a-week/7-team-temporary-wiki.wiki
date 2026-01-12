## 최종 수정일 : 2026년 1월 12일   
> 수정 이력
> - 26.01.07 LLM 정량적 평가 지표 초안 작성  
> - 26.01.12 LLM 정성적, DB 정량적 평가 지표 초안 작성  

## 작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)

---

# 목차

> 제출. [측정 평가 비교표](#제출-성능-측정-비교표) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;1. LLM  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-1. [LLM 시스템 구성 개요](#1-1-llm-시스템-구성-개요)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-2. [LLM 정량적 성능 지표 비교](#1-2-llm-정량적-성능-지표-비교) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-3. [LLM 정성적 성능 지표 비교 - Task 체인](#1-3-llm-정성적-성능-지표-비교---task-체인) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-4. [LLM 정성적 성능 지표 비교 - 레포트 생성](#1-4-llm-정성적-성능-지표-비교---레포트-생성) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;2. DB  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2-1. [DB 시스템 구성 개요](#2-1-DB-시스템-구성-개요)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2-2. [DB 정량적 성능 지표 비교](#2-2-DB-정량적-성능-지표-비교) ※중요   
>
>   
> I. LLM의 구제적인 성능 지표 측정 설계  
> &nbsp;&nbsp;&nbsp;&nbsp;I-1. [LLM 정량적 평가](#i-1-llm-정량적-평가)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-2. [LLM 정성적 평가 - Task 사슬](#i-2-llm-정성적-평가---task-사슬)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-3. [LLM 정성적 평가 - 레포트 작성](#i-3-llm-정성적-평가---레포트-작성)   
> II. DB의 구제적인 성능 지표 측정 설계  
> &nbsp;&nbsp;&nbsp;&nbsp;II-1. [DB 정량적 평가](#ii-1-DB-정량적-평가)  



# 제출. 성능 측정 비교표
### **↑** [목차로 돌아가기](#목차)

# 1. LLM
## 1-1. LLM 시스템 구성 개요
### **↑** [목차로 돌아가기](#목차)
|구분 | Gemini API 시스템 (Managed) | RunPod 호스팅 시스템 (Self-hosted)|
|-- | -- | --|
|사용 모델 | - | - |
|인프라 | Google Managed Infrastructure | RunPod (NVIDIA L40S 48GB x 1)
|추론 엔진 | Cloud API Endpoint | vLLM (with PagedAttention & CUDA 12.x)

## 1-2. LLM 정량적 성능 지표 비교
### **↑** [목차로 돌아가기](#목차)
동일한 000 토큰 내외의 '사용자 과거 데이터 기반 리포트 생성' 요청을 50회 반복 측정  

|성능 지표 | Gemini API (Base) | RunPod (Optimized) | 비고|
|-- | -- | -- | --|
|TTFT (첫 토큰 지연 시간)| - | - | - |
|TPOT (토큰당 평균 생성 시간)| - | - | - |
|E2E Latency (총 응답 시간)| - | - | - |
|TPS (초당 토큰 생성량)| - | - | - |
|RPS (초당 최대 요청 수)| - | - | - |
|Peak VRAM Usage| - | - | - |
|GPU Utilization| - | - | - |
|Cost per Request| - | - | - |
|성공률 (Success Rate)| - | - | - |

## 1-3. LLM 정성적 성능 지표 비교 - Task 체인
### **↑** [목차로 돌아가기](#목차)

| 항목 | 모델1 | 모델2 |
| -- | -- | -- |
| 입력 Task 커버리지 | 0/1/2 | 0/1/2 |
| 새 작업 생성 금지 준수 | 0/1/2 | 0/1/2 |
| 단계 실행 가능성(행동 문장) | 0/1/2 | 0/1/2 |
| 세분화 적정성(Granularity) | 0/1/2 | 0/1/2 |
| 순서/의존관계 타당성 | 0/1/2 | 0/1/2 |
| 병렬/대체 가능성 반영 | 0/1/2 | 0/1/2 |
| 제약/속성 반영(급함·몰입도·시간) | 0/1/2 | 0/1/2 |
| 설명/근거 명확성 | 0/1/2 | 0/1/2 |
| 예외 처리(제외/불가) 품질 | 0/1/2 | 0/1/2 |
| 형식/일관성(출력 품질) | 0/1/2 | 0/1/2 |
| 총점 | /20 | /20 |
|Prevented Fail? | Y/N | Y/N |
|평가자 코멘트(핵심 1~2줄): | - | - | 


## 1-4. LLM 정성적 성능 지표 비교 - 레포트 생성
### **↑** [목차로 돌아가기](#목차)
| 항목 | 모델1 | 모델2 |
| -- | -- | -- |
| 사실 정확성(데이터 정합) | 0/1/2 | 0/1/2 |
| 근거 제시(그라운딩) | 0/1/2 | 0/1/2 |
| 요약 품질(상단 결론) | 0/1/2 | 0/1/2 |
| 인사이트 유용성 | 0/1/2 | 0/1/2 |
| 액션 제안(Next Actions) | 0/1/2 | 0/1/2 |
| 우선순위/영향도 | 0/1/2 | 0/1/2 |
| 개인화 반영 | 0/1/2 | 0/1/2 |
| 균형감(긍정/개선) | 0/1/2 | 0/1/2 |
| 가독성/구조 | 0/1/2 | 0/1/2 |
| 일관성/안정감 | 0/1/2 | 0/1/2 |
| 총점 | /20 | /20 |
|Prevented Fail? | Y/N | Y/N |
|평가자 코멘트(핵심 1~2줄): | - | - | 

# 2. DB
## 2-1. DB 시스템 구성 개요
### **↑** [목차로 돌아가기](#목차)
| 구분 | MySQL + VectorDB (Hybrid, SaaS) | PostgreSQL + pgvector (Single DB, SaaS)    |
| -- | -- | -- |
| 사용 DB (관계형) | **Managed MySQL** <br> 1. AWS RDS for MySQL <br> 2. GCP Cloud SQL for MySQL <br> 3. Azure Database for MySQL Flexible Server <br> 4. PlanetScale(MySQL-compatible, Vitess 기반)) <br> 5. Aiven for MySQL| **Managed PostgreSQL**(Supabase 중심) + pgvector 확장                                   |
| 벡터 저장/검색 | **Pinecone(Managed, serverless/fully managed)**) <br> 또는 **Chroma Cloud(Hosted)** | **pgvector(Postgres 확장, extension = `vector`)** 로 DB 내부에 임베딩 저장/유사도 검색 |
| 조회 흐름(대표 패턴) | VectorDB에서 Top-k <br> → `task_id` 등 키 반환 <br> → MySQL에서 상세 row 조회/조인 | Postgres에서 벡터 검색 <br> → 동일 DB에서 SQL 필터/조인까지 일괄 처리 |
| 운영/확장 포인트    | • 장점: 벡터 워크로드를 **별도 스케일링**, 벡터 기능 선택 폭 큼(Pinecone/Chroma 등) <br> • 주의: **이중 저장·동기화(임베딩/메타)**, 장애 지점/비용 증가 | • 장점: **단일 DB 운영**(정합성/트랜잭션/조인 단순) <br> • 주의: 벡터 트래픽이 커지면 **인덱스·리소스 튜닝**이 핵심(벡터도 같은 DB 자원을 씀)

## 2-2. DB 정량적 성능 지표 비교
### **↑** [목차로 돌아가기](#목차)
| 성능 지표 | MySQL + VectorDB (Hybrid, SaaS) | PostgreSQL + pgvector (Single-DB, SaaS) | 비고 |
| -- | -- | -- | -- |
| E2E Retrieval Latency (p50) | - | - | 전체 조회 플로우(벡터검색 + 상세조회 + 머지) |
| E2E Retrieval Latency (p95) | - | - | **권장 핵심 지표** |
| E2E Retrieval Latency (p99) | - | - | tail latency 확인 |
| Vector Search Latency (p50 | - | - | Hybrid: VectorDB / Single-DB: pgvector 검색 |
| Vector Search Latency (p95) | - | - | top_k, 필터 포함 여부 명시 |
| SQL Query Latency (p50) | - | - | Hybrid: MySQL / Single-DB: Postgres |
| SQL Query Latency (p95) | - | - | `IN(top_k ids)`/조인/집계 쿼리 구분 |
| Connection Acquire Time (p95) | - | - | 커넥션 풀 대기(앱→DB) |
| Write Latency (p95) | - | - | Task/이벤트 write 후 commit까지 |
| Write→Searchable Freshness (p95) | - | - | **Hybrid 핵심:** MySQL commit → Vector 검색 반영까지 |
| Sustained RPS (SLA 만족) | - | - | timeout<1%, error<0.5% 조건에서 최대 RPS |
| Vector QPS (SLA 만족) | - | - | 벡터 검색만 분리 측정 |
| SQL QPS (SLA 만족) | - | - | SQL 쿼리만 분리 측정 |
| Upsert Throughput | - | - | 임베딩 upsert/sec (실패율 포함) |
| Peak DB CPU Utilization | - | - | 피크 CPU(%) |
| Peak DB Memory Utilization | - | - | 피크 메모리(%) |
| Peak Disk Latency (p95) | - | - | 스토리지 I/O 지연(ms) |
| Peak IOPS | - | - | 동일 부하 조건에서 IOPS |
| Network RTT to Vector Store (p95) | - | - | **Hybrid만 주로 의미**(왕복 지연) |
| Egress Traffic | - | - | **Hybrid 비용 요인**(GB/day 또는 GB/1k req) |
| Cost per 1k Requests | - | - | DB + Vector + 네트워크 포함 총 비용 |
| Error Rate | - | - | DB/Vector 포함 전체 실패율 |
| Timeout Rate | - | - | SLA 초과 응답 비율 |
| Success Rate | - | - | 1 - (Error+Timeout) 로 정의 가능 |


# I. LLM의 구제적인 성능 지표 측정 설계
## I-1. LLM 정량적 평가
### **↑** [목차로 돌아가기](#목차)
### 1) 시간적 성능 지표 (Latency Metrics)
> 사용자가 체감하는 응답 속도와 생성 품질의 일관성을 측정한다.  

- TTFT (Time To First Token): 요청 시점부터 첫 번째 토큰이 생성될 때까지의 시간  
  - 챗봇 인터페이스에서 사용자의 대기 이탈을 방지하는 가장 중요한 UX 지표  
  - $T_{TTFT} = t_{first\_token} - t_{request}$

- TPOT (Time Per Output Token): 첫 토큰 이후 각 토큰이 생성되는 평균 간격  
  - 연산 병목으로 텍스트 출력이 끊기는지 확인  
  - $T_{TPOT} = \frac{T_{total} - T_{TTFT}}{N_{tokens} - 1}$

- E2E Latency (End-to-End Latency): 전체 작업 스케줄링 리포트가 완료되어 사용자에게 전달되는 총 시간  
  - 플래너의 복잡한 배치 작업 생성 기능의 최종 완성 속도를 측정

### 2) 처리량 및 부하 지표
> 시스템이 단위 시간당 처리할 수 있는 작업량과 확장성을 측정한다.

- TPS (Tokens Per Second): 초당 생성되는 토큰의 총량  
  - 추론 엔진(vLLM, TensorRT-LLM 등)의 최적화 효율을 직접적으로 나타낸다  
  - $\text{TPS} = \frac{\sum N_{tokens}}{\sum T_{inference}}$

- RPS (Requests Per Second): 시스템이 장애 없이 초당 수용 가능한 최대 요청 수  
  - 특정 시점(예: 아침 시간대)에 사용자가 몰릴 때 서버가 버틸 수 있는 한계치를 파악

### 3) 자원 및 효율성 지표
> 인프라 운영 비용과 하드웨어 효율성을 측정한다.

- Peak VRAM Usage: 추론 중 점유하는 최대 GPU 메모리 양  
  - 양자화(Quantization)를 통한 모델 경량화 성능을 검증하고, 단일 GPU 내 멀티 배칭 가능 여부를 결정

- GPU Utilization (Compute Intensity): 추론 중 GPU 연산 유닛의 사용률  
  - 하드웨어 가속 기법이 실제 연산 장치를 얼마나 밀도 있게 사용하는지 확인

- Cost per Request: 요청 1건당 발생하는 API 비용 또는 인프라 감가상각 비용  
  - 비즈니스 지속 가능성을 수치로 제시

### 4) 측정 방법론 및 환경 설정
> 정확한 비교를 위해 다음과 같은 통제된 환경에서 측정을 수행

- 측정 시나리오 구성
  - 단일 요청 (Single Query): 단일 사용자의 작업 배치 요청에 대한 지연 시간 측정.
  - 동시 요청 (Concurrent Load): 10, 50, 100명의 가상 사용자가 동시에 요청을 보낼 때의 처리량 및 응답 저하율 측정.
  - 가변 문맥 (Variable Context): 500자(단기 계획)부터 4,000자(월간 리포트 분석)까지 문맥 길이에 따른 성능 변화 측정.

- 성능 측정 도구 (Toolstack)
  - Load Testing: Locust 또는 k6를 사용하여 동시 접속자 시뮬레이션.
  - Profiling: NVIDIA Nsight Systems 또는 PyTorch Profiler를 통한 GPU 커널 연산 분석.
  - Monitoring: Prometheus와 Grafana를 연동하여 추론 서버의 실시간 리소스 점유율 기록.

## I-2. LLM 정성적 평가 - Task 사슬
### **↑** [목차로 돌아가기](#목차)
### 1) 목적
사용자 입력 Task를 기반으로 생성된 Task 사슬(순서/의존관계) 결과가 실행 가능하고 신뢰 가능한지를 일관된 기준으로 평가한다.

### 2) 평가 단위 / 입력·출력 정의
- 평가 단위: 사용자 요청 1건(= Task 목록 1세트) → LLM 출력 1개(사슬)
- 입력: 사용자가 입력한 Task 목록(고정시간 여부/예상소요/몰입도/급함 등 포함 가능)
- 출력: Task 사슬(단계 리스트, 단계별 설명/근거, 필요 시 제외 리스트)

### 3) 채점 규칙(공통)
- 각 항목은 0~2점
  - 2점(좋음): 수정 없이 바로 사용 가능
  - 1점(보통): 일부 수정 필요하지만 방향은 맞음
  - 0점(나쁨): 기능 목적을 달성하지 못함 / 사용 어려움
- Fail(치명 결함) 조건이 발생하면 총점과 무관하게 Fail 처리(서비스 안전성 우선)

### 4) Fail(치명 결함) 조건
아래 중 하나라도 충족 시 Fail
- 새 작업 생성 금지 위반: 사용자가 입력하지 않은 “새 작업”을 사슬에 추가
- 입력 Task 누락: 입력된 핵심 Task가 사슬/제외 리스트 어디에도 반영되지 않음

### 5) 루브릭 본표(0~2점)
| 항목                   | 2점(좋음)                            | 1점(보통)                        | 0점(나쁨)           | 점수    |
| -------------------- | --------------------------------- | ----------------------------- | ---------------- | ----- |
| 입력 Task 커버리지         | 입력 Task가 **전부** 사슬 또는 제외 리스트에 반영됨 | 대부분 반영되나 일부 누락/중복 있음          | 핵심 Task 누락 다수    | 0/1/2 |
| 새 작업 생성 금지 준수        | 입력 범위 내에서만 재구성(세분화/순서조정)          | 경계가 애매한 보조 작업 일부 제안(삭제 가능 수준) | 명백한 새 작업 다수 생성   | 0/1/2 |
| 단계 실행 가능성(행동 문장)     | 각 단계가 “바로 행동 가능한” 형태(명확한 동사/대상)   | 일부 단계가 추상적이거나 너무 큼            | 대부분 추상적/실행 불가    | 0/1/2 |
| 세분화 적정성(Granularity) | 과다/과소 없이 적절한 단위                   | 일부 과다(쪼개기) 또는 과소(뭉치기)         | 전반적으로 부적절        | 0/1/2 |
| 순서/의존관계 타당성          | 선행조건/준비→실행 흐름 자연스러움               | 전반 맞으나 일부 순서 어색               | 순서가 뒤죽박죽/의존성 오류  | 0/1/2 |
| 병렬/대체 가능성 반영         | 병렬 가능한 작업을 과도하게 직렬화하지 않음          | 병렬 고려가 약함                     | 불필요한 직렬화로 전체 비효율 | 0/1/2 |
| 제약/속성 반영(급함·몰입도·시간)  | 급함/집중도/예상소요 등 속성이 단계/순서에 반영됨      | 일부만 반영                        | 거의 반영되지 않음       | 0/1/2 |
| 설명/근거 명확성            | “왜 이렇게 나눴는지/왜 이 순서인지” 간단히 납득됨     | 설명이 부족하거나 장황                  | 근거가 없거나 모순       | 0/1/2 |
| 예외 처리(제외/불가) 품질      | 제외 시 사유·대안·다음 행동 제시               | 사유만 있고 대안 부족                  | 제외가 불명확/책임 전가    | 0/1/2 |
| 형식/일관성(출력 품질)        | 포맷 통일, 중복/비문 없음                   | 약간의 중복/형식 흔들림                 | 읽기 어렵고 구조 붕괴     | 0/1/2 |

- 총점: /20
- Prevented Fail?: Y/N
- 평가자 코멘트(핵심 1~2줄):

## I-3. LLM 정성적 평가 - 레포트 작성
### **↑** [목차로 돌아가기](#목차)
### 1) 목적
사용자의 과거 데이터 기반 레포트가 사실 기반이며, 의사결정에 도움이 되는 인사이트와 액션을 제공하는지 평가한다.

### 2) 평가 단위 / 입력·출력 정의
- 평가 단위: 레포트 생성 요청 1건 → LLM 레포트 1개
- 입력: 기간(최대 4주), 사용자 데이터 요약(작업 완료/미완료, 패턴, 수정 이력 등)
- 출력: 레포트(요약, 근거, 인사이트, 추천 액션, 필요 시 개인화 반영)

### 3) 채점 규칙(공통)
- 각 항목 0~2점
- Fail(치명 결함) 발생 시 총점과 무관하게 Fail

### 4) Fail(치명 결함) 조건
- 팩트 오류: 데이터에 없는 수치/사건/기간을 사실처럼 단정
- 근거 없는 단정: 불확실한 내용을 확정적으로 결론(“100%”, “항상”, “반드시” 등)
- 핵심 목적 실패: 요약/결론/액션이 없어 레포트로서 기능 상실

### 5) 루브릭 본표(0~2점)
| 항목                  | 2점(좋음)                  | 1점(보통)         | 0점(나쁨)       | 점수    |
| ------------------- | ----------------------- | -------------- | ------------ | ----- |
| 사실 정확성(데이터 정합)      | 핵심 수치/기간/사실이 입력 데이터와 일치 | 사소한 표현 오류/모호함  | 주요 사실이 틀림    | 0/1/2 |
| 근거 제시(그라운딩)         | 중요한 주장에 수치/기간/비교 기준이 붙음 | 일부 주장만 근거 제시   | 근거 거의 없음     | 0/1/2 |
| 요약 품질(상단 결론)        | 상단 요약만 읽어도 상황·결론·방향이 잡힘 | 요약은 있으나 애매     | 요약 부재/의미 없음  | 0/1/2 |
| 인사이트 유용성            | 단순 나열이 아니라 “왜/무엇을” 알려줌  | 일부만 인사이트       | 대부분 데이터 나열   | 0/1/2 |
| 액션 제안(Next Actions) | 실행 가능한 액션(구체적·우선순위·조건)  | 액션이 있으나 추상적    | 액션 부재        | 0/1/2 |
| 우선순위/영향도            | 무엇부터 할지 명확, 영향도 설명      | 우선순위가 약함       | 우선순위 혼란      | 0/1/2 |
| 개인화 반영              | 사용자 패턴/선호/제약이 반영된 조언    | 일부 반영          | 일반론 위주       | 0/1/2 |
| 균형감(긍정/개선)          | 강점과 개선점을 균형 있게 제시       | 한쪽으로 치우침       | 비난/근거 없는 칭찬  | 0/1/2 |
| 가독성/구조              | 섹션 구성 명확(요약→근거→제안)      | 구조는 있으나 길거나 반복 | 읽기 어렵고 산만    | 0/1/2 |
| 일관성/안정감             | 동일 데이터에서 결론이 안정적        | 결론 흔들림 약간      | 결론이 자주 바뀜/모순 | 0/1/2 |

- 총점: /20
- Prevented Fail?: Y/N
- 평가자 코멘트(핵심 1~2줄):

# II. DB의 구제적인 성능 지표 측정 설계
## II-1. DB 정량적 평가
### **↑** [목차로 돌아가기](#목차)
### 1) 시간적 성능 지표 (Latency Metrics)
> 사용자가 요청을 보냈을 때 “검색→조회→조합”까지 걸리는 시간을 구간별로 분해해서 측정한다.  
> (권장: p50/p95/p99 모두 기록)

- E2E Retrieval Latency (전체 조회 지연)  
  - RAG/추천/리포트에서 “필요 데이터 조회”가 완료될 때까지 총 시간.
  - 정의: $T_{E2E} = t_{response\_ready} - t_{request}$
  - Hybrid 분해(권장): $T_{E2E} = T_{vec} + T_{sql} + T_{merge} + T_{net}$
    - $T_{vec}$: VectorDB Top-k 검색 시간
    - $T_{sql}$: MySQL에서 id 리스트로 상세 조회/조인 시간
    - $T_{merge}$: 애플리케이션에서 결과 합치기/정렬/필터 시간
    - $T_{net}$: 왕복 네트워크/게이트웨이 오버헤드

- Vector Search Latency (벡터 검색 지연)
  - 정의: $T_{vec} = t_{vec\_done} - t_{vec\_start}$
  - 측정 변인(최소)
    - top_k(5/20/100)
    - 메타필터 유무(조건 필터)
    - 임베딩 차원(예: 768)
    - 인덱스 설정(HNSW/IVF 등, 서비스 제공 옵션 기준)

- SQL Query Latency (관계형 조회 지연)
  - 정의: $T_{sql} = t_{sql\_done} - t_{sql\_start}$
  - 측정 대상(예시)
    - IN (top_k ids)로 task 상세 조회
    - 기간/상태 필터 + 정렬 + 페이지네이션
    - edit_events 조인/집계(리포트용)

- Connection Acquisition Time (커넥션 획득 지연)
  - 커넥션 풀 고갈/DB 부하 시 UX에 바로 영향.
  - 정의: $T_{conn} = t_{conn\_acquired} - t_{conn\_requested}$

- Write Path Latency (쓰기 경로 지연)
  - Task 생성/수정 시 “DB 반영 완료”까지.
  - (1) Single-DB(Postgres+pgvector)
    - 정의: $T_{write} = t_{tx\_commit} - t_{write\_start}$
  - (2) Hybrid(MySQL + VectorDB)
    - 정합성 때문에 분해 추천.
    - 정의: $T_{write} = \max(T_{mysql\_commit}, T_{vec\_upsert}) + T_{sync\_overhead}$
  - $T_{mysql\_commit}$: MySQL 트랜잭션 커밋 지연
  - $T_{vec\_upsert}$: VectorDB upsert 지연
  - $T_{sync\_overhead}$: 재시도/큐잉/동기화 오버헤드

### 2) 처리량 및 부하 지표 (Throughput / Load)

- QPS / RPS (Queries/Requests Per Second)
  - 정의: 초당 처리 가능한 최대 요청 수(에러 없이)
  - 구분 측정 권장
    - $RPS_{E2E}$: 전체 조회 플로우 기준
    - $QPS_{sql}$: SQL 쿼리 단위
    - $QPS_{vec}$: 벡터 검색 단위
  
- Concurrency Saturation Point (동시성 한계)
  - 동시 사용자 증가에 따라 p95/p99 지연이 급증하는 구간을 찾는다.
  - 측정: 동시 요청 10 / 50 / 100 / 300 … 단계 증가
  - 기록: 각 단계별 p95 E2E, 에러율, 타임아웃율

- Batch Efficiency (배치 조회 효율)
  - Top-k ids를 SQL에서 조회할 때 배치 전략이 성능을 좌우.
  - 측정 예시
    - top_k=20/50/100에서 SQL 응답시간 증가율
    - 페이지 단위(예: 20개) vs 대량 IN 조회(예: 200개) 비교
  - 지표
    - rows/sec
    - bytes/sec
    - p95 latency

- Ingestion / Upsert Throughput (임베딩 적재 처리량)
  - 정의: 초당 upsert 가능한 임베딩 수
  - 지표: upserts/sec, upsert p95, 실패율(재시도 포함)

### 3) 자원 및 효율성 지표 (Resource / Efficiency)
> DB 성능은 “시간”만 보면 원인 파악이 안 되므로, 자원 지표를 같이 측정한다.

- CPU / Memory Utilization
  - DB 인스턴스 CPU 사용률(평균/피크)
  - 메모리(버퍼/캐시) 사용률
  - 커넥션 풀 사용률(활성/대기)

- Storage / I/O 지표
  - Disk IOPS, 평균/최대 디스크 레이턴시
  - 읽기/쓰기 처리량(bytes/sec)
  - 인덱스 크기(특히 벡터 인덱스) 및 테이블/인덱스 bloat

- Cache Hit Ratio
  - Postgres: buffer cache hit ratio
  - MySQL: InnoDB buffer pool hit ratio

- Network Overhead (Hybrid에서 특히 중요)
  - VectorDB 호출 왕복 지연(RTT)
  - egress 트래픽(비용 직결)
  - 타임아웃/재시도 횟수

- Cost per Request (요청당 비용)
  - 정의: $Cost_{req} = \frac{Cost_{DB} + Cost_{Vector} + Cost_{Network}}{N_{requests}}$
  - Hybrid는 “이중 과금(두 SaaS)” 가능성 → 반드시 수치화

### 4) 정합성/운영 안정성 지표(정량)
> “성능”이지만 서비스 운영에 치명적이므로 DB 평가에 포함한다.

- Error Rate / Timeout Rate
  - DB 쿼리 실패율, 벡터 검색 실패율
  - 타임아웃율(특히 p99에서 관측)

- Staleness / Sync Lag (Hybrid 핵심 지표)
  - MySQL과 VectorDB 간 최신 반영 지연.
  - 정의: $T_{sync\_lag} = t_{vec\_visible} - t_{mysql\_commit}$
  - 목표: p95 sync_lag < X초(서비스 기준으로 설정)

- Replication Lag / Failover Time
  - 복제 지연, 장애 전환 소요 시간(가능 범위 내 측정)

### 5) 측정 방법론 및 환경 설정

- 통제 변수(최소 세트)
  - 데이터 규모: 10만 / 100만 / 1,000만 row 단계(가능 범위)
  - 임베딩 차원: 384/768 등 실제 스펙
  - top_k: 5/20/100
  - 필터 복잡도: 없음 / 단일 / 다중(상태+기간+유저)
  - 읽기/쓰기 비율: 95:5 / 80:20

- 측정 시나리오(권장 5종)
    1. Single Query: 단일 사용자 조회 기준(p50/p95)
    2. Concurrent Load: 동시 10/50/100/300에서 E2E, 에러율
    3. Variable Top-k: top_k 증가에 따른 SQL/Vector/E2E 증가율
    4. Read-Write Mix: 조회 중 임베딩 upsert가 섞일 때 p95 영향
    5. Cold/Warm Cache: 캐시 초기(콜드) vs 워밍 상태 비교

- Toolstack(권장)
  - Load Testing: k6 또는 Locust
  - DB Benchmark:
    - Postgres: pgbench + EXPLAIN (ANALYZE, BUFFERS) + pg_stat_statements
    - MySQL: sysbench + slow query log/performance_schema
  - racing: OpenTelemetry로 구간별 $T_{vec}$, $T_{sql}$, $T_{merge}$ 스팬 기록
  - Monitoring: Prometheus + Grafana (DB exporter + 앱 메트릭)