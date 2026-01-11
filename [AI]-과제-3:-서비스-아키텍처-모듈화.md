최종 수정일 : 2026년 1월 11일  
 
> 수정 이력  
> - 26.01.10 다이어그램 생성
> - 26.01.11 각 다이어그램 설명 작성  

작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)

---

# 목차
> I. [서버 아키텍처 플로우 다이어그램](#I-서버-아키텍처-플로우-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-1. [AI 플래서 생성 서버 다이어그램](#I-1-AI-플래서-생성-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-2. [개인화 AI 서버 다이어그램](#I-2-개인화-AI-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-3. [주간 레포트 작성 서버 다이어그램](#I-3-주간-레포트-작성-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-4. [챗봇 서버 다이어그램](#I-4-챗봇-서버-다이어그램)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-5. [작업 추천 엔진 다이어그램](#I-5-작업-추천-엔진-다이어그램)  

# I. 서버 아키텍처 플로우 다이어그램
### **↑** [목차로 돌아가기](#목차)
```mermaid
flowchart TD
    classDef backend fill:#2D2D2D,stroke:#A0A0A0,stroke-width:5px,color:#E0E0E0;
    classDef server fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;
    classDef sql fill:#1a1a1a,stroke:#00d4ff,stroke-width:2px,color:#E0E0E0;
    classDef vdb fill:#1a1a1a,stroke:#fa1b5b,stroke-width:2px,color:#E0E0E0;
    classDef opt fill:#2D2D2D,stroke:#A0A0A0,stroke-width:1px,color:#E0E0E0;

    BE["백엔드 서버"]:::backend

    subgraph AI_SERVICES ["AI 서버"]
        direction TB
        A["AI 플래너 생성 서버"]:::server
        B["개인화 AI 서버"]:::server
        C["주간 레포트 생성 서버"]:::server
        D["챗봇 서버"]:::server
        Q[["쿼리 판단 모듈"]]:::opt
        LLM[[레포트 LLM 엔진]]:::opt
        R[["작업 배치 MCP"]]:::opt
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        VDB[(Vector DB<br/>pgvector/Chroma/Pinecone)]:::vdb
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
    end
    
    %% AI 플래너
    BE <==> A
    A <--> STORAGE_ENGINE

    %% 개인화 AI
    BE ==> B
    B <--> STORAGE_ENGINE

    %% 주간 레포트 생성
    C <==> BE
    LLM <--> STORAGE_ENGINE
    C <--> LLM

    %% 챗봇
    BE <==> D
    D <-.-> Q
    Q <--> STORAGE_ENGINE

    %% 작업 추천
    D <-.-> R
    R <--> STORAGE_ENGINE

    %% ===== 스타일 적용 (linkStyle) =====
```

## I-1. AI 플래서 생성 서버 다이어그램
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
    A -->|"3) <span style='color:#ff0000'>생성된 Task</span> 플래너에 전달"| BE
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
생성된 작업을 기반으로 '개인화 AI 서버'를 구동하기 위한 데이터를 저장한다.


## I-2. 개인화 AI 서버 다이어그램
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
## I-3. 주간 레포트 작성 서버 다이어그램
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
        C["주간 레포트 생성 서버"]:::server
        LLM[[레포트 LLM 엔진]]:::opt
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
    end

    %% ===== 3. 주간 레포트 작성 =====
    BE ==>|"7) 레포트 작성 시그널
10) 생성된 레포트 전달"| C
    SQL -->|"8) 과거 플래너 데이터 조회"| C
    C <-->|"9) 레포트 생성"| LLM

    %% ===== 스타일 적용 (linkStyle) =====

    linkStyle 1 stroke:#00d4ff,stroke-width:2px;
```

## I-4. 챗봇 서버 다이어그램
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
        D["챗봇 서버"]:::server
        Q[["쿼리 판단 모듈"]]:::opt
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
        VDB[(Vector DB<br/>pgvector/Chroma/Pinecone)]:::vdb
    end

    %% ===== 4. 챗봇 =====
    BE <==>|"11) 사용자의 입력
16) 챗봇의 출력"| D
    D <-.-> |"12) 쿼리 라우터의 판단 
15) 문맥 검색 결과 데이터 전달"| Q
    Q <-->|"13) 문맥 검색"| VDB
    SQL <-->|"14) 문맥 검색 결과 조회"| Q

    %% ===== 스타일 적용 (linkStyle) =====

    linkStyle 2 stroke:#fa1b5b,stroke-width:2px;
    linkStyle 3 stroke:#00d4ff,stroke-width:2px;
```
## I-5. 작업 추천 엔진 다이어그램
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
        D["챗봇 서버"]:::server
        Q[["쿼리 판단 모듈"]]:::opt
        R[["작업 배치 MCP"]]:::opt
    end

    subgraph STORAGE_ENGINE ["AI 데이터베이스"]
        SQL[(SQL 저장소<br/>MySQL/PostgreSQL)]:::sql
        VDB[(Vector DB<br/>pgvector/Chroma/Pinecone)]:::vdb
    end

    %% ===== 5. Task 추천 엔진 =====
    BE ==>|"17) 사용자의 입력 (작업 추천 요청)
22) 미래의 Todo list 조회"| D

    D <-.-> |"18) 쿼리 라우터의 판단 
21) 문맥 검색 결과 데이터 전달"| Q
    Q <-->|"19) 문맥 검색"| VDB
    Q <-->|"20) 문맥 검색 결과 조회"| SQL
    D -->|"23) 작업 배치 추천"| R
    R ==>|"24) 배치 결과 플래너 반영"| BE
    %% ===== 스타일 적용 (linkStyle) =====

    linkStyle 2 stroke:#fa1b5b,stroke-width:2px;
    linkStyle 3 stroke:#00d4ff,stroke-width:2px;
```













|도메인 구분 | 핵심 기술 스택 | 담당 범위 및 책임 (Responsibility) | 분리 사유|
|-- | -- | -- | --|
|AI Planner Engine | LangGraph | 작업 선후 관계 추론, 동적 시간 배치, 스케줄링 가이드 생성 | 복잡한 상태 유지(Stateful) 및 다단계 추론 로직 격리|
|AI Analyst Chatbot | RAG / LLM | 과거 데이터 기반 리포트 작성, 사용자 질의응답, 행동 패턴 분석 추천 | 대량의 컨텍스트 검색 및 요약 중심 로직 특화|
|Core Service (BE) | FastAPI / DB | 사용자 계정 관리, 확정된 일정 저장, AI 모듈 간 워크플로우 오케스트레이션 | 안정적인 비즈니스 로직 및 정형 데이터 무결성 유지|


### 1. 서비스 아키텍처 다이어그램 (System Level)
전체 시스템은 클라이언트(FE)와 비즈니스 로직(BE)이 직접 AI 모델에 접근하지 않고, 독립된 AI Inference Service를 거치는 구조로 설계한다.
- Client (FE): 사용자 인터페이스 제공 및 결과 렌더링
- Core API (BE): DB 연동, 인증, AI 모듈 호출 및 결과 수신 오케스트레이션
- AI Module (Planner): LangGraph 기반의 추론 서버 (FastAPI/Docker 기반 독립 배포)
- AI Module (Chatbot): RAG 기반의 분석 및 응답 서버 (Vector DB 연동)

