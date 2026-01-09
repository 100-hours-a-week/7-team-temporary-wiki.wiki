최종 수정일 : 2026년 1월 9일
작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)
---

# 목차

> 제출. [API 명세서 문서](#제출-API-명세서)  
>
> I. [API 엔드포인트 목록](#I-API-엔드포인트-목록)  
> II. [API 입출력 명세(Pydantic Model)](#II-API-입출력-명세Pydantic-Model)  
> III. [API 역할 및 연동 관계](#III-API-역할-및-연동-관계)  
> IV. [API 호출 및 응답 예시](#IV-API-호출-및-응답-예시)  
>
> 부록. [서비스 관점의 필요성](#부록-서비스-관점의-필요성)

---

# 제출. API 명세서

- https://docs.google.com/spreadsheets/d/1A5t_iNQ0oLMcExzv5E8xVIkFPS9RHNo-5nr7BGNHFfA/edit?gid=1878554884#gid=1878554884

---

# I. API 엔드포인트 목록


HTTP Method | 엔드포인트 | 기능 설명
-- | -- | --
POST | /api/v1/planners | 사용자 기본 정보(id, focusTimeZone, dayEndTime)와 배치 기준 시간(배치하기 버튼 클릭 시각), 그리고 해당 dayPlanId의 일정 목록(Schedule: TODO/DONE 포함)을 입력받아 AI가 startAt/endAt을 포함한 배치 결과를 생성해 반환 (반환 결과는 Schedule에 저장/업데이트 용도)
POST | /api/v2/report | 
POST | /api/v2/chat |
POST | /api/v2/recommend | 




# II. API 입출력 명세(Pydantic Model)

# III. API 역할 및 연동 관계

# IV. API 호출 및 응답 예시






# 부록. 서비스 관점의 필요성

### 1. AI 모델과 백엔드 서버의 분리를 통한 독립성 확보
- 입출력 규격(API Spec)이 고정되어 있다면, AI 파트에서 모델 구조를 변경하거나 고도화하더라도 백엔드 시스템은 수정 없이 운용 가능하다.
- 백엔드 개발자는 AI 모듈 내부의 추론 로직(특히 LangGraph의 복잡한 노드 간 통신)을 알 필요 없이 표준화된 인터페이스를 통해 데이터를 전송하고 결과값만 수신하면 된다. (캡슐화)

### 2. 데이터 무결성과 정규화
- API 명세서로 정의된 데이터 스키마는 데이터가 AI 모듈로 유입되는 즉시 **Pydantic**에 기반하여 검증된다. (런타임 에러 사전 차단)
- MCP를 이용한 DB 접근 시, 명세서는 에이전트가 수행할 쿼리 파라미터의 기준이 되어 데이터 검색 및 기록의 정확도를 보장합니다.

### 3. 멀티 에이전트 상태 관리
- LabgGraph와 같은 에이전트 시스템에서는 초기 상태(initial state)의 설정이 추론의 품질을 결정한다.  
API 요청 본문(Request Body)은 LabgGraph의 State 클래스 필드와 동기화 되어, 에이전트 추론 프로세스의 시작점으로서 명확한 설계 근거를 제공한다.

- 또한 API 명세서를 통해 출력되는 응답 포멧을 고정함으로써 프론트엔드에서 안정적으로 데이터를 렌더링할 수 있게 한다.

### 4. 비즈니스 로직
- '하루 1회 제공'과 같은 비즈니스 규칙은 API 단계에서 상태코드를 통해 명확히 제공되어야 한다.
- 명세서에 명시된 추론 속도 임계치는 부하 테스트 및 모니터링 시 서비스의 정상 동작 여부를 판단하는 핵심 지표가 된다.