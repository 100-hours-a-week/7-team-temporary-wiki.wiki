## 최종 수정일 : 2026년 1월 14일  
 
> 수정 이력  
> - 26.01.10 서버별 책임 및 기능 작성, 다이어그램 생성
> - 26.01.11 각 다이어그램 설명 작성  
> - 26.01.14 서버 아키텍처 플로우 다이어그램 수정

## 작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)

---

# 목차
> I. [서버별 책임 및 기능](#I-서버별-책임-및-기능)  
> II. [서버 아키텍처 플로우 다이어그램](#II-서버-아키텍처-플로우-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-1. [AI 플래서 생성 서버 다이어그램](#II-1-AI-플래너-생성-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-2. [개인화 AI 서버 다이어그램](#II-2-개인화-AI-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-3. [주간 레포트 작성 서버 다이어그램](#II-3-주간-레포트-작성-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-4. [챗봇 서버 다이어그램](#II-4-챗봇-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-5. [작업 추천 엔진 다이어그램](#II-5-작업-추천-엔진-다이어그램)  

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
        MCP_DB[["**자연어 DB 조회**"]]:::mcp
    end
    class MCP_SERVER subgraphStyle

    subgraph STORAGE_ENGINE ["**AI 데이터베이스**"]
        direction TB
        SQL[("**SQL 저장소**<br/>MySQL/PostgreSQL")]:::sql
        VDB[("**Vector DB**<br/>pgvector/Chroma/Pinecone")]:::vdb
    end
    class STORAGE_ENGINE subgraphStyle

    %% ===== 3. 계층 간 양방향 연결 =====
    BE <--> A
    BE <--> B
    BE <--> C
    BE <--> D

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
```mermaid
flowchart TD
    %% ===== 테마 및 스타일 설정 =====
    classDef backend fill:#2D2D2D,stroke:#A0A0A0,stroke-width:5px,color:#E0E0E0;
    classDef server fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;
    classDef sql fill:#1a1a1a,stroke:#00d4ff,stroke-width:2px,color:#E0E0E0;
    classDef vdb fill:#1a1a1a,stroke:#fa1b5b,stroke-width:2px,color:#E0E0E0;
    classDef opt fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;

    BE["백엔드 서버"]:::backend

    subgraph AI_SERVICES ["AI 서버"]
        direction TB
        A["AI 플래너 생성 서버"]:::server
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
    end

    %% ===== 1. AI 플래너 생성 =====
    BE ==>|"1) 사용자 프로필 & <span style='color:#51ff2e'>Todo list</span> 전달"| A
    SQL -.->|"2) 개인화 AI 파라미터 조회"| A
    A ==>|"3) <span style='color:#ff0000'>생성된 Task</span> 플래너에 전달"| BE
    A -->|"4) 개인화용 Task 데이터 저장"| SQL  

    linkStyle 1,3 stroke:#00d4ff,stroke-width:2px;
```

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

### 2) 개인화 AI 파라미터 조회
AI 플래너 생성 시 사용자의 개인 기호에 맞추기 위하여 개인화 AI 파라미터를 조회한다.
이것은 '개인화 AI 서버'로부터 생성되어진다.

### 3) 생성된 Task 플래너에 전달
AI가 생성한 작업 일정을 플래너에 배치하기 위해 백엔드 서버로 API를 통해 POST 한다.

- 작업 성공 여부 및 서버 처리 시간:  
- 생성된 작업 리스트
  - 작업(Task) id
  - 플래너 id
  - 작업 제목(내용)
  - 고정 시간 여부
  - 각 작업의 시간 시작/종료 시각
  - 작업 변경 주체
  - 제외된 작업 여부
  - Todo list 소속 여부

### 4) 개인화용 Task 데이터 저장
생성된 작업(플래너 스냅샷)을 기반으로 '개인화 AI 서버'를 구동하기 위한 데이터를 SQL 저장소에 저장한다.

---

## II-2. 개인화 AI 서버 다이어그램
### **↑** [목차로 돌아가기](#목차)
```mermaid
flowchart TD
    %% ===== 테마 및 스타일 설정 =====
    classDef backend fill:#2D2D2D,stroke:#A0A0A0,stroke-width:5px,color:#E0E0E0;
    classDef server fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;
    classDef sql fill:#1a1a1a,stroke:#00d4ff,stroke-width:2px,color:#E0E0E0;
    classDef vdb fill:#1a1a1a,stroke:#fa1b5b,stroke-width:2px,color:#E0E0E0;
    classDef opt fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;

    BE["백엔드 서버"]:::backend

    subgraph AI_SERVICES ["AI 서버"]
        direction TB
        B["개인화 AI 서버
<br>
7) 사용자 패턴 추출"]:::server
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
        VDB[(Vector DB<br/>pgvector/Chroma/Pinecone)]:::vdb
    end

    %% ===== 2. 개인화 AI (Index 3, 4, 5) =====
    BE ==>|"5) 완료된 플래너 및 
수정이력 데이터 조회"| B
    B -->|"5-1) 완료된 플래너 및
수정이력 데이터 저장
8) 개인화 AI 파라미터 업데이트"| SQL
    B -->|"5-2) 완료된 플래너 임베딩 데이터 저장"| VDB
    SQL -->|"6) 플래너 스냅샷 및
파라미터 조회"| B
    linkStyle 1,3 stroke:#00d4ff,stroke-width:2px;
    linkStyle 2 stroke:#fa1b5b,stroke-width:2px;
```

### 5) 완료된 플래너 및 수정이력 데이터 조회
사용자의 플래너 사용 이틀 뒤,  
사용자가 최종 수정한 플래너와 그 수정 이력을 백엔드로부터 API를 통해 데이터를 받는다.

### 5-1) 완료된 플래너 및 수정이력 데이터 저장
사용자가 최종 수정한 플래너와 그 수정 이력을 SQL 저장소에 저장한다.  
이것은 백엔드 서버의 플래너 관련 DB랑 동일한 정보를 저장한다.  
이 데이터는 "주간 레포트 작성 서버"와 "챗봇 서버", "작업 추천 엔진"에 사용된다. 

### 5-2) 완료된 플래너 임베딩 데이터 저장
사용자가 최종 수정한 플래너의 작업 내용을 임베딩 변환 후 Vector DB에 저장한다.
이 데이터는 "챗봇 서버", "작업 추천 엔진"에 문맥 검색을 통해 사용된다.

### 6) 플래너 스냅샷 및 파라미터 조회
플래너 스냅샷(AI가 최초로 생성한 작업 리스트)과 개인화 AI 파라미터를 SQL 저장소로부터 조회한다.

### 7) 사용자 패턴 추출
사용자가 최종 수정한 플래너와 그 수정이력, 그리고 플래너 스냅샷을 비교하여 사용자의 패턴을 추출한다.

### 8) 개인화 AI 파라미터 업데이트
이전의 개인화 AI 파라미터에 사용자의 최신 패턴을 반영 후 SQL 저장소에 업데이트 한다.

---

## II-3. 주간 레포트 작성 서버 다이어그램
### **↑** [목차로 돌아가기](#목차)
```mermaid
flowchart TD
    %% ===== 테마 및 스타일 설정 =====
    classDef backend fill:#2D2D2D,stroke:#A0A0A0,stroke-width:5px,color:#E0E0E0;
    classDef server fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;
    classDef sql fill:#1a1a1a,stroke:#00d4ff,stroke-width:2px,color:#E0E0E0;
    classDef vdb fill:#1a1a1a,stroke:#fa1b5b,stroke-width:2px,color:#E0E0E0;
    classDef opt fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;

    BE["백엔드 서버"]:::backend

    subgraph AI_SERVICES ["AI 서버"]
        direction LR
        C["주간 레포트 생성 서버"]:::server
        LLM[[레포트 LLM 엔진]]:::opt
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        direction TB
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
    end

    %% ===== 3. 주간 레포트 작성 =====
    BE ==>|"9) 레포트 작성 시그널
12) 생성된 레포트 전달"| C
    SQL -->|"10) 과거 플래너 데이터 조회"| C
    C <-->|"11) 레포트 생성"| LLM

    %% ===== 스타일 적용 (linkStyle) =====

    linkStyle 1 stroke:#00d4ff,stroke-width:2px;
```
### 9) 레포트 작성 시그널
매주 월요일 0시 20분 전후로 각 사용자마다 주간 레포트를 작성하라는 시그널을 백엔드 서버로부터 API를 통해 받는다.

### 10) 과거 플래너 데이터 조회
과거 4주간의 완료된 플래너 데이터를 조회한다.

### 11) 레포트 생성
과거 데이터를 기반으로 LLM을 통해 상세한 주간 레포트와 4주간의 개요 레포트를 생성한다.

### 12) 생성된 레포트 전달
생성된 레포트를 백엔드 서버로 API를 통해 POST한다.

---

## II-4. 챗봇 서버 다이어그램
### **↑** [목차로 돌아가기](#목차)
```mermaid
flowchart TD
    %% ===== 테마 및 스타일 설정 =====
    classDef backend fill:#2D2D2D,stroke:#A0A0A0,stroke-width:5px,color:#E0E0E0;
    classDef server fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;
    classDef sql fill:#1a1a1a,stroke:#00d4ff,stroke-width:2px,color:#E0E0E0;
    classDef vdb fill:#1a1a1a,stroke:#fa1b5b,stroke-width:2px,color:#E0E0E0;
    classDef opt fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;

    BE["백엔드 서버"]:::backend

    subgraph AI_SERVICES ["AI 서버"]
        direction LR
        D["챗봇 서버"]:::server
        Q[["쿼리 판단 모듈"]]:::opt
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        direction TB
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
        VDB[(Vector DB<br/>pgvector/Chroma/Pinecone)]:::vdb
    end

    %% ===== 4. 챗봇 =====
    BE <==>|"13) 대화 내역 로드 및 사용자의 입력
18) 챗봇의 출력"| D
    D <-.-> |"14) 쿼리 라우터의 판단 
17) 문맥 검색 결과 데이터 전달"| Q
    Q <-->|"15) 문맥 검색"| VDB
    SQL <-->|"16) 문맥 검색 결과 조회"| Q

    %% ===== 스타일 적용 (linkStyle) =====

    linkStyle 2 stroke:#fa1b5b,stroke-width:2px;
    linkStyle 3 stroke:#00d4ff,stroke-width:2px;
```

### 13) 대화 내역 로드 및 사용자의 입력
과거의 대화 내역(주간 레포트, 사용자의 입력, 챗봇의 출력)을 백엔드로부터 불러와 챗봇을 가동한다.
이후 사용자는 챗봇을 통해 내용을 입력한다.

### 14) 쿼리 라우터의 판단
사용자의 요구사항을 충족하기 위해 데이터베이스에서 관련 데이터를 조회해야할지 판단한다.  
조회할 필요가 없다면 대화내역을 기준으로 답변을 생성한다.  
조회할 필요가 있다면 아래 15 ~ 17번을 순서대로 진행한다. 

### 15) 문맥 검색
사용자의 입력 내용을 임베딩 변환한 후 벡터 DB에서 유사도 검색을 진행한다.  

### 16) 문맥 검색 결과 조회
유사도 검색 결과를 기준으로 SQL 저장소에서 과거 플래너의 작업 내역을 조회한다.

### 17) 문맥 검색 결과 데이터 전달
조회된 결과를 챗봇 서버에 전달하여 답변 생성을 위해 프롬프트에 삽입한다.

### 18) 챗봇의 출력
챗봇이 생성한 결과를 대화 내역에 추가하여 백엔드로 API를 통해 POST한다.

---

## II-5. 작업 추천 엔진 다이어그램
### **↑** [목차로 돌아가기](#목차)
```mermaid
flowchart TD
    %% ===== 테마 및 스타일 설정 =====
    classDef backend fill:#2D2D2D,stroke:#A0A0A0,stroke-width:5px,color:#E0E0E0;
    classDef server fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;
    classDef sql fill:#1a1a1a,stroke:#00d4ff,stroke-width:2px,color:#E0E0E0;
    classDef vdb fill:#1a1a1a,stroke:#fa1b5b,stroke-width:2px,color:#E0E0E0;
    classDef opt fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;

    BE["백엔드 서버"]:::backend

    subgraph AI_SERVICES ["AI 서버"]
        direction LR
        D["챗봇 서버"]:::server
        Q[["쿼리 판단 모듈"]]:::opt
        V[["작업 추천안 검증 MCP"]]:::opt
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        direction TB
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
        VDB[(Vector DB<br/>pgvector/Chroma/Pinecone)]:::vdb
    end

    %% ===== 5. Task 추천 엔진 =====
    BE <==>|"19) 사용자의 입력 (작업 추천 요청)
24) 미래의 Todo list 조회
26) 추천 결과 Todo list 반영"| D

    D <-.-> |"20) 쿼리 라우터의 판단 
23) 문맥 검색 결과 데이터 전달"| Q
    Q <-->|"21) 문맥 검색"| VDB
    Q <-->|"22) 문맥 검색 결과 조회"| SQL
    D <-->|"25) 작업 추천안 검증"| V
    %% ===== 스타일 적용 (linkStyle) =====

    linkStyle 2 stroke:#fa1b5b,stroke-width:2px;
    linkStyle 3 stroke:#00d4ff,stroke-width:2px;
```

### 19) 사용자의 입력 (작업 추천 요청)
사용자가 챗봇과의 대화 중 미래에 진행할 작업을 추천 및 배정해달라는 요청을 입력한다.

### 20) 쿼리 라우터의 판단
작업을 추천해달라는 사용자의 의도를 파악한다.

### 21) 문맥 검색
해당 추천을 위해 사용자의 요구사항을 임베딩 변환한 후 벡터 DB에서 유사도 검색을 진행한다. 

### 22) 문맥 검색 결과 조회
유사도 검색 결과를 기준으로 SQL 저장소에서 과거 플래너의 작업 내역을 조회한다.

### 23) 문맥 검색 결과 데이터 전달
조회된 결과를 챗봇 서버에 전달한다.

### 24) 미래의 Todo list 조회
작업 시간의 겹침을 피하기 위해 미래의 플래너의 Todo list를 백엔드로부터 조회한다.

### 25) 작업 추천안 검증
과거의 데이터와 미래의 Todo list를 결합하여 최종적으로 "추천 작업 배치"을 생성한다.  
이 데이터는 사전에 정의된 형태로 MCP로 전달되어 실제로 배치 가능한지 검증된다.

### 26) 추천 결과 Todo list 반영
MCP를 통해 백엔드로 추천된 작업 리스트가 API POST되어진다.  
해당 작업은 미래의 플래너의 Todo list에 배정되어진다.

