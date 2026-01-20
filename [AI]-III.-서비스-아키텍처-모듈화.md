## 최종 수정일 : 2026년 1월 15일  
 
> 수정 이력  
> - 26.01.10 서버별 책임 및 기능 작성, 다이어그램 생성
> - 26.01.11 각 다이어그램 설명 작성  
> - 26.01.14 서버 아키텍처 플로우, AI 플래너 생성 서버 다이어그램 수정  
> - 26.01.15 주간 레포트 작성 서버, 챗봇 서버 다이어그램 수정

## 작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)

---

# 목차
> I. [서버별 책임 및 기능](#I-서버별-책임-및-기능)  
>
> II. [서버 아키텍처 플로우 다이어그램](#II-서버-아키텍처-플로우-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-1. [AI 플래너 생성 서버 다이어그램](#II-1-AI-플래너-생성-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-2. [개인화 AI 서버 다이어그램](#II-2-개인화-AI-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-3. [주간 레포트 작성 서버 다이어그램](#II-3-주간-레포트-작성-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-4. [챗봇 서버 다이어그램](#II-4-챗봇-서버-다이어그램)  

---

# I. 서버별 책임 및 기능
### **↑** [목차로 돌아가기](#목차)

서버 | API 경로 | 상세 기능 | 분리 근거
-- | -- | -- | -- 
AI 플래너 생성 서버 | POST <br> /ai/v1/planners | • 백엔드가 보낸 Todo list + 사용자 프로필 + 배치 기준 시간을 받아 플래너 배정 결과 생성 <br> • 결과로 배정된 Task 리스트(시간 포함) 반환 <br> • (내부) 개인화 파라미터를 AI SQL에서 참조/갱신용 스냅샷 저장 | • 핵심 기능(플래너 배정)은 요청당 계산량/로직이 독립적이라 서비스 분리가 명확 <br> • 실패/재시도/버전 고정이 중요해서 v1로 안정화하기 좋음
개인화 AI 서버 | POST <br> /ai/v1/personalizations/ingest | • 백엔드가 주기적으로 보내는 완료 플래너 + 수정이력을 수신(ACK 목적 포함) <br> • 사용자 패턴 추출 후 개인화 파라미터 업데이트(AI SQL 저장) <br> • 작업 내용 임베딩 생성 후 Vector DB 저장 | • 배치/학습 성격(오프라인)이라 실시간 챗봇/추천 SLA와 분리 필요 <br> • 데이터 파이프라인(누적/재학습/버전관리)이 별도여서 독립 서버가 운영이 쉬움
주간 레포트 작성 서버 | POST <br> /ai/v2/reports/weekly | • 백엔드 트리거(매주)로 실행 <br> • 과거 데이터 기반 레포트 생성(LLM) <br> • MCP(조회)로 필요한 데이터(과거 4주 등) 보강 조회 가능 <br> • 결과 레포트 반환(또는 저장 후 key 반환) | • LLM 호출/토큰 비용/지연이 크므로 챗봇과 분리해야 안정적 <br> • 레포트는 “정해진 주기 배치”라 v2에서 기능 확장(포맷/템플릿/LLM 교체) 용이 
챗봇 서버 | POST <br> /ai/v2/chat/respond | • 사용자 입력 수신 후 쿼리 라우터 판단(RAG 필요/불필요) <br> • RAG 필요 시: Vector DB 유사도 검색 + SQL 상세 조회로 문맥 구성 <br> • 최종 응답 반환(필요 시 action_required 타입 포함) <br> • MCP(검증) 사용: 챗봇이 생성한 작업 배치 추천안의 가능성을 검사한다.| • 사용자 대화는 저지연/고가용성이 핵심 → 무거운 배치/최적화와 분리 <br> • “대화 UX”는 계속 바뀌므로 v2로 빠른 반복/확장에 적합



---

# II. 서버 아키텍처 플로우 다이어그램
### **↑** [목차로 돌아가기](#목차)
```mermaid
flowchart TD
    %% ===== 1. 클래스 정의 (서브그래프 제목 및 노드 스타일) =====
    %% ①번 그룹 (Green)
    classDef style1 fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#00FF00,font-weight:bold,font-size:18px;
    %% ②번 그룹 (Orange)
    classDef style2 fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#FFA500,font-weight:bold,font-size:18px;
    %% ③번 그룹 (Cyan)
    classDef style3 fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#00FFFF,font-weight:bold,font-size:18px;
    %% ④번 그룹 (Pink)
    classDef style4 fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#FF69B4,font-weight:bold,font-size:18px;
    
    %% 기타 공통 스타일 (제목 강조)
    classDef backend fill:#2D2D2D,stroke:#A0A0A0,stroke-width:5px,color:#E0E0E0,font-weight:bold,font-size:22px;
    classDef mcp fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0,font-weight:bold,font-size:18px;
    classDef sql fill:#1a1a1a,stroke:#00d4ff,stroke-width:2px,color:#E0E0E0,font-weight:bold,font-size:16px;
    classDef vdb fill:#1a1a1a,stroke:#fa1b5b,stroke-width:2px,color:#E0E0E0,font-weight:bold,font-size:16px;
    
    %% 서브그래프(박스) 제목 스타일 설정 (24px, Bold)
    classDef subgraphStyle fill:#1E1E1E,stroke:#555,stroke-width:1px,color:#FFFFFF,font-weight:bold,font-size:16px;

    %% ===== 2. 계층 구조 정의 =====
    BE["**백엔드 서버**"]:::backend

    subgraph AI_SERVICES ["**AI 서버**"]
        direction LR
        A["**① AI 플래너 생성 서버**"]:::style1
        B["**② 개인화 AI 서버**"]:::style2
        C["**③ 주간 레포트 생성 서버**"]:::style3
        D["**④ 챗봇 서버**"]:::style4
    end
    class AI_SERVICES subgraphStyle

    subgraph INFERENCE_SERVER ["**추론 서버 (LLM, Runpod)**"]
        direction LR
        L1["**① Task Structure Analysis**"]:::style1
        L2["**① Arrange Chain Generator**"]:::style1
        L3["**② Personal Pattern Inferencer**"]:::style2
        L4["**③ Weekly Report Generator**"]:::style3
        L5["**④ ChatBot of Weekly Report**"]:::style4
    end
    class INFERENCE_SERVER subgraphStyle

    subgraph MCP_SERVER ["**MCP 서버 (SSE 통신)**"]
        MCP_DB[["**DB 조회 도구**"]]:::mcp
    end
    class MCP_SERVER subgraphStyle

    subgraph STORAGE_ENGINE ["**AI 데이터베이스**"]
        direction TB
        SQL[("**SQL 저장소**<br/>MySQL/PostgreSQL")]:::sql
        VDB[("**Vector DB**<br/>pgvector/Chroma/Pinecone")]:::vdb
    end
    class STORAGE_ENGINE subgraphStyle

    %% ===== 3. 계층 간 양방향 연결 =====
    BE <==> A
    BE <==> B
    BE <==> C
    BE <==> D

    A <--> L1
    A <--> L2
    B <--> L3
    C <--> L4
    D <--> L5

    L1 <--> STORAGE_ENGINE
    L2 <--> STORAGE_ENGINE
    L4 <--> STORAGE_ENGINE
    
    L3 <--> MCP_DB
    L5 <--> MCP_DB
    MCP_DB <--> STORAGE_ENGINE
```
---

## II-1. AI 플래너 생성 서버 다이어그램
### **↑** [목차로 돌아가기](#목차)
<img width="600" height="800" alt="스크린샷 2026-01-15 오후 1 09 05" src="https://github.com/user-attachments/assets/e474a7c0-f0f2-434c-b173-44ddcf24e976" />

### 1) 사용자 프로필 & Todo list 전달
플래너 생성을 위해 백엔드 서버로부터 API를 통해 필요한 정보를 받는다.

- 사용자 프로필:  
  - 사용자 id, 집중 가능 시간대, 하루 마무리 시간
- 배치하기 버튼을 누른 시간
- Todo list
  - 작업(Task) id
  - 플래너 id
  - 작업 제목(내용)
  - 고정 시간 여부
  - 고정 시간 시작/종료 시각
  - 예상 소요 시간
  - 몰입도
  - 급해요 여부

### 2) Task 구조 데이터 생성 & 저장
`Task Structure Analysis`가 각 작업별로 분석한 내용들이다.  
카테고리 분류(Enum), 그룹화, 작업 순서 등이 생성되며, 개인화 AI를 위해 데이터베이스에 저장된다.  
또한 `Arrange Chain Generator`에도 전달되며 작업 체인(Task Chain) 후보군 생성에 이용된다.

### 3) 전날 플래너 프롬프트에 반영
전날 그룹 작업 중 '제외된 작업 리스트'에 있었던 작업이 남아있을 경우  
오늘의 플래너 생성에 큰 우선순위를 받는다.  
이것을 프롬프트에 반영하여 사용자의 작업 흐름이 이어지도록 유도한다.

### 4) Task Chain 후보군 전달
'Arrange Chain Generator`가 생성한 작업 체인 후보군 4~6개를 AI 플래너 생성 서버로 전달한다.  
이곳에서 각 체인별 적합도 점수를 산정 후 최종 작업 체인 1개를 선정한다.

### 5) 생성된 Task 플래너에 전달
AI가 생성한 작업 일정을 플래너에 배치하기 위해 백엔드 서버로 API를 통해 POST 한다.

- 작업 성공 여부 및 서버 처리 시간:  
- 생성된 작업 리스트
  - 작업(Task) id
  - 플래너 id
  - 작업 제목(내용)
  - 고정 시간 여부
  - 각 작업의 시간 시작/종료 시각
  - 작업 변경 주체
  - Todo list 소속 여부

---

## II-2. 개인화 AI 서버 다이어그램
### **↑** [목차로 돌아가기](#목차)
<img width="600" height="709" alt="스크린샷 2026-01-15 오후 1 26 53" src="https://github.com/user-attachments/assets/c128dd6b-03e1-434b-96c1-ca73a9ed56d2" />

### 1) 매주 일요일 22시 완료 플래너 및 수정 사항 전달 & 저장
일주일마다 사용자의 '완료된 플래너' 데이터와, 각 작업별 수정 이력(시간 변경)을 전달받는다.  
이것은 그대로 AI 데이터베이스에 저장되어진다. (추후 주간 레포트 생성 서버에서 이용된다.)  
해당 데이터들은 AI가 생성한 플래너와 비교되어,  
사용자의 취향과 패턴을 분석하는데 사용된다.   
그 결과 AI는 강화학습을 통해 사용자를 파악할 수 있게 되어  
보다 만족도가 높은 플래너를 생성할 수 있다.

### 2) 과거 이력 조회
최근 일주일 사용자의 패턴과 과거 패턴을 비교하기 위하여 조회된다.  
이것은 AI 데이터베이스에서 호출되므로 백엔드와의 API 통신이 요구되어지지 않는다.

### 3) 패턴 추론
일주일 플래너 데이터와 과거 플래너 데이터를 통해  
`Personal Pattern Inferencer`가 사용자의 패턴을 자연어로 추론한다.  
이것은 그 자체로 데이터베이스에 저장되어  
AI 플래너 생성 서버의 `Arrange Chain Generator`에 사용되어지고,  
개인화 AI 서버에 전달되어 개인화 파라미터의 산정에 이용된다.

### 4) 자연어 검색
`Personal Pattern Inferencer`에 입력된 과거 플래너 데이터가 충분하지 않을 수 있다.  
특정 카테고리의 작업 등의 데이터가 필요할 경우  
LLM이 MCP 서버의 'DB 조회 도구' 함수를 이용하여 Vector DB에서 임베딩 유사도 검색을 진행한다.

### 5) 개인화 패턴, 파라미터 저장
이렇게 추론된 개인화 패턴과 파라미터는 AI 데이터베이스에 저장되어  
각 사용자마다의 프로필을 구성한다.

---

## II-3. 주간 레포트 작성 서버 다이어그램
### **↑** [목차로 돌아가기](#목차)
<img width="600" height="774" alt="스크린샷 2026-01-15 오전 11 42 31" src="https://github.com/user-attachments/assets/482d32c0-a1d4-4513-ad18-a558ec0578ac" />



### 1) 매주 월요일 0시 20분 레포트 아이디 전달
월요일 새벽마다 주간 레포트 아이디 작성을 위한 아이디를 전달받는다.  
해당 요청을 받는 순간 주간 레포트를 생성할 준비를 한다.

### 2) 과거 4주 데이터 조회
백엔드 서버로부터 전달받는 데이터에는 주간 레포트 아이디 뿐만 아니라  
사용자 아이디와 현재 날짜 정보도 들어있다.  
이를 통해 레포트 생성에 필요한 데이터를 데이터베이스에서 조회한다.  
최대 4주간의 데이터를 조회하여 주간 레포트에 국한되지 않도록 한다.

### 3) 주간 레포트 생성
`Weekly Report Generator`는 4주간의 데이터를 입력받는다.
상세한 주간 레포트를 생성하는 것이 기본 골자이며  
사용자의 정보 부족 또는 거시적인 분석을 위해 월간 레포트도 추가 생성한다.
하나의 레포트가 형성되며 MARKDOWN형식이다.

### 4) 주간 레포트 전달
생성된 레포트를 백엔드 서버로 API를 통해 POST한다.

---

## II-4. 챗봇 서버 다이어그램
### **↑** [목차로 돌아가기](#목차)
<img width="600" height="717" alt="스크린샷 2026-01-15 오후 1 45 56" src="https://github.com/user-attachments/assets/5c6d43f1-8f20-43fb-a8d1-8e93b7f51472" />


### 1) 사용자의 입력 전달
과거의 대화 내역(주간 레포트, 사용자의 입력, 챗봇의 출력)을 백엔드로부터 불러와 챗봇을 가동한다.
이후 사용자는 챗봇을 통해 내용을 입력한다.  
또한 userId(사용자 아이디), reportId(레포트 - 현재 챗봇 창의 아이디), messageId(스트리밍 구독 키)도 추가 전달한다.

### 1-1) 세션 stateful 유지
현재 MVP는 Redis를 백엔드 서버에서 관리하며  
UX의 관점에서는 stateful로 진행되어 빠른 답변을 받을 수 있도록 유도하였다.  
따라서 현재 챗봇은 한번 답변이 생성될때마다 사용자의 입력과 과거 대화 내역이 필요한 stateless 상태이다.
<br>
추후 챗봇 자체를 stateful로 구동하기 위하여 Redis를 챗봇 서버가 직접 조회할 수 있도록 한다.  
이러면 백엔드는 사용자의 최신 입력 자체만을 챗봇 서버로 보내면 된다.  

### 2) SSE 스트리밍 구독
백엔드는 챗봇의 답변을 SSE로 전달받기 위해  
앞서 입력한 messageId로 구독을 한다.  
챗봇 서버는 `ChatBot of Weekly Report`에서 생성한 답변을  
해당 구독 키로 전달할 준비를 한다.

### 3) 챗봇 응답 생성
`ChatBot of Weekly Report`는 과거 대화 내역과 사용자의 입력을 바탕으로 적절한 답변을 생성한다.

### 4) 자연어 검색
`ChatBot of Weekly Report`의 판단하에 현재 입력된 데이터 외에 추가적인 플래너에 관한 데이터가 필요할 경우   
MCP 서버의 DB 조회 도구를 통해 Vector DB에서 임베딩 유사도 검색을 진행한 후   
필요한 데이터만 추가 입력받는다.  
여기에는 앞서 입력된 userId가 이용된다.

### 5) SSE 스트리밍 응답
이렇게 생성된 `ChatBot of Weekly Report`의 답변을  
챗봇 서버는 messageId 구독키로 SSE 스트리밍을 통해 Respond한다.

<img width="604" height="905" alt="스크린샷 2026-01-20 오후 9 13 07" src="https://github.com/user-attachments/assets/a0c8e98f-4603-401f-aed4-0a34c00a002a" />

<img width="600" height="585" alt="스크린샷 2026-01-20 오후 9 16 24" src="https://github.com/user-attachments/assets/a24b9a07-c5b8-4a42-8b8c-098d93634bd1" />

<img width="600" height="821" alt="스크린샷 2026-01-20 오후 9 17 35" src="https://github.com/user-attachments/assets/79919390-9615-4e8b-bc8b-21c39d5e3a6f" />

<img width="600" height="438" alt="스크린샷 2026-01-20 오후 9 18 30" src="https://github.com/user-attachments/assets/ff2f644d-cb57-42a6-88db-bb5dd4aad90b" />

<img width="800" height="506" alt="스크린샷 2026-01-20 오후 9 51 51" src="https://github.com/user-attachments/assets/5f695924-fbde-4e35-9cb3-0b242b6fe0ff" />
