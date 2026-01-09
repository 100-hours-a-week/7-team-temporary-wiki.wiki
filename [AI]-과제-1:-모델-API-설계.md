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

번호 | HTTP Method | 엔드포인트 | 기능 설명
-- | -- | -- | --
1 | POST | /ai/v1/planners | AI 플래너 생성
2 | POST | /ai/v2/report | 
3 | POST | /ai/v2/chat |
4 | POST | /ai/v2/recommend | 


# II. API 입출력 명세(Pydantic Model)

## II-1. AI 플래너 생성 (POST /ai/v1/planners)
>공통 타입: API에서 시간은 항상 "HH:MM" 문자열로 주고받는다  
>(DB 저장 포맷(DATETIME 등)은 백엔드가 알아서 처리)

```python
from __future__ import annotations

from enum import Enum
from typing import Annotated, List, Optional, Literal

from pydantic import BaseModel, Field, ConfigDict, model_validator

TimeHHMM = Annotated[
    str,
    Field(
        pattern=r"^(?:[01]\d|2[0-3]):[0-5]\d$",
        description="24시간제 HH:MM 형식",
        examples=["09:30", "18:00", "23:59"],
    ),
]

def _hhmm_to_minutes(t: str) -> int:
    """'HH:MM' -> 분(minute) 단위 정수. (내부 검증용)"""
    hh, mm = t.split(":")
    return int(hh) * 60 + int(mm)

```

### 1) Enum (POST /ai/v1/planners)
```python
class FocusTimeZone(str, Enum):
    """
    사용자 몰입 가능 시간대.

    - 백엔드(Users 테이블)의 focusTimeZone 값을 그대로 전달받는다고 가정한다.
    - AI는 이 값에 맞춰 '중요/몰입이 필요한 작업'을 우선 배치하는 등 전략에 활용한다.
    """
    MORNING = "MORNING"
    AFTERNOON = "AFTERNOON"
    EVENING = "EVENING"
    NIGHT = "NIGHT"

class TaskType(str, Enum):
    """
    일정(Task)의 성격을 구분하는 타입.

    - FIXED: 이미 시간이 고정된 일정(사용자가 startAt/endAt을 확정 입력한 작업)
    - FLEX : 시간이 미정인 작업(AI가 startAt/endAt을 배치해야 하는 작업)
    """
    FIXED = "FIXED"
    FLEX = "FLEX"

class EstimatedTimeRange(str, Enum):
    """
    시간 미정(FLEX) 작업을 배치하기 위해 필요한 '예상 소요 시간' 구간.

    - 실제 분 단위 숫자가 아니라, 구간(enum)으로 전달받아 배치 로직에서 사용한다.
    """
    MINUTE_UNDER_30 = "MINUTE_UNDER_30"
    MINUTE_30_TO_60 = "MINUTE_30_TO_60"
    HOUR_1_TO_2 = "HOUR_1_TO_2"
    HOUR_2_TO_4 = "HOUR_2_TO_4"
    HOUR_OVER_4 = "HOUR_OVER_4"

class WhoChange(str, Enum):
    """
    '마지막으로 수정한 주체'를 나타내는 값.

    이 API의 출력 규칙:
    - type=FIXED -> USER
    - type=FLEX  -> AI
    """
    USER = "USER"
    AI = "AI"
```

### 2) Request Models (POST /ai/v1/planners)
```python
class PlannerTaskInput(BaseModel):
    """
    [요청] AI가 배치할 '단일 작업(Task)' 입력 모델.

    왜 이 구조인가?
    - 백엔드는 dayPlanId에 속한 작업들을 "한 번에" AI로 보낸다.
    - AI는 FIXED는 그대로 유지하고, FLEX는 시간 배치 또는 제외 처리한다.
    - 결과를 Schedule에 되돌려 저장하려면, 각 작업을 식별할 taskId가 필수다.

    시간 규칙
    - startAt/endAt은 무조건 HH:MM 문자열만 허용한다.
    - FIXED는 startAt/endAt이 필수, FLEX는 보통 null(미배치 상태)이다.
    """
    model_config = ConfigDict(populate_by_name=True)

    task_id: int = Field(..., alias="taskId", description="Schedule.Task_id (필수)", example=1)
    day_plan_id: int = Field(..., alias="dayPlanId", description="일자 플래너 구분 ID", example=101)

    title: str = Field(..., max_length=60, description="일정 제목", example="통계학 실습 과제")
    type: TaskType = Field(..., description="일정 타입(FIXED/FLEX)")

    start_at: Optional[TimeHHMM] = Field(
        None,
        alias="startAt",
        description="시작 시간(HH:MM). FIXED는 필수, FLEX는 null",
        example="09:00",
    )
    end_at: Optional[TimeHHMM] = Field(
        None,
        alias="endAt",
        description="종료 시간(HH:MM). FIXED는 필수, FLEX는 null",
        example="10:30",
    )

    estimated_time_range: Optional[EstimatedTimeRange] = Field(
        None,
        alias="estimatedTimeRange",
        description="예상 소요 시간 범위(주로 FLEX 배치에 사용)",
        example="HOUR_1_TO_2",
    )
    focus_level: Optional[int] = Field(
        None,
        alias="focusLevel",
        ge=1,
        le=10,
        description="몰입도(1~10). 주로 FLEX 배치 우선순위에 사용",
        example=8,
    )
    is_urgent: Optional[bool] = Field(
        None,
        alias="isUrgent",
        description="급해요 여부. 주로 FLEX 배치 우선순위에 사용",
        example=True,
    )

    @model_validator(mode="after")
    def _validate_input(self) -> "PlannerTaskInput":
        """
        입력 무결성 검증(요구사항 기반)

        - FIXED:
          - startAt/endAt 필수
          - endAt > startAt
        - FLEX:
          - startAt/endAt은 null이어야 함(고정시간 미입력이라는 정의)
        """
        if self.type == TaskType.FIXED:
            if self.start_at is None or self.end_at is None:
                raise ValueError("type=FIXED 인 경우 startAt/endAt(HH:MM)은 필수입니다.")
            if _hhmm_to_minutes(self.end_at) <= _hhmm_to_minutes(self.start_at):
                raise ValueError("type=FIXED 인 경우 endAt은 startAt보다 뒤여야 합니다.")
        else:  # FLEX
            if self.start_at is not None or self.end_at is not None:
                raise ValueError("type=FLEX 인 경우 startAt/endAt은 null이어야 합니다.")
        return self
```

```python
class PlannerGenerationRequest(BaseModel):
    """
    [요청] POST /ai/v1/planners Request Body.

    한 번에 받는 입력:
    - userId, focusTimeZone, dayEndTime (사용자 설정)
    - startArrange (배치하기 버튼을 누른 시각, HH:MM)
    - tasks (해당 dayPlanId의 모든 작업: FIXED + FLEX)

    이 요청 1번으로 AI가 배치 결과를 생성하고, 결과를 1번에 반환한다.
    """
    model_config = ConfigDict(populate_by_name=True)

    user_id: int = Field(..., alias="userId", description="사용자 ID", example=123456789)
    focus_time_zone: FocusTimeZone = Field(..., alias="focusTimeZone", description="몰입 시간대")
    day_end_time: TimeHHMM = Field(..., alias="dayEndTime", description="하루 마무리 시간(HH:MM)", example="23:00")
    start_arrange: TimeHHMM = Field(..., alias="startArrange", description="배치하기 버튼 누른 시간(HH:MM)", example="18:30")

    tasks: List[PlannerTaskInput] = Field(..., min_length=1, description="입력된 모든 작업 목록")

    @model_validator(mode="after")
    def _validate_single_dayplan(self) -> "PlannerGenerationRequest":
        """
        안전장치:
        - 한 요청은 '하나의 dayPlanId'에 대한 배치라는 전제가 자연스러워서,
          tasks 내 dayPlanId가 모두 동일한지 검증한다.
        """
        ids = {t.day_plan_id for t in self.tasks}
        if len(ids) != 1:
            raise ValueError(f"tasks 내 dayPlanId는 모두 동일해야 합니다. 현재: {sorted(ids)}")
        return self
```

### 3) Response Models (POST /ai/v1/planners)
```python
class PlannerTaskOutput(BaseModel):
    """
    [응답] AI가 생성한 '단일 작업 배치 결과'.

    백엔드가 Schedule 테이블에 업데이트할 수 있도록,
    요구한 결과 필드만 포함한다.

    요구사항 기반 규칙
    - whoChange:
        type=FIXED -> USER
        type=FLEX  -> AI
    - isTodolist:
        전부 false
    - startAt/endAt:
        - isExcludedTask=false(배치됨)면 HH:MM 필수
        - isExcludedTask=true(제외됨)면 null 가능
    """
    model_config = ConfigDict(populate_by_name=True)

    user_id: int = Field(..., alias="userId", description="사용자 ID", example=123456789)
    task_id: int = Field(..., alias="taskId", description="Schedule.Task_id", example=1)
    day_plan_id: int = Field(..., alias="dayPlanId", description="일자 플래너 구분 ID", example=101)

    title: str = Field(..., max_length=60, description="일정 제목", example="통계학 실습 과제")
    type: TaskType = Field(..., description="일정 타입(FIXED/FLEX)")

    who_change: WhoChange = Field(..., alias="whoChange", description="수정 주체 규칙: FIXED=USER, FLEX=AI")

    start_at: Optional[TimeHHMM] = Field(
        None,
        alias="startAt",
        description="배치된 시작 시간(HH:MM). 제외된 작업이면 null",
        example="19:00",
    )
    end_at: Optional[TimeHHMM] = Field(
        None,
        alias="endAt",
        description="배치된 종료 시간(HH:MM). 제외된 작업이면 null",
        example="20:00",
    )

    is_excluded_task: bool = Field(
        ...,
        alias="isExcludedTask",
        description="true=제외 목록, false=플래너 배치",
        example=False,
    )
    is_todolist: Literal[False] = Field(
        False,
        alias="isTodolist",
        description="요구사항: 응답에서는 모든 작업이 false",
        example=False,
    )

    @model_validator(mode="after")
    def _validate_output(self) -> "PlannerTaskOutput":
        """
        응답 무결성 검증

        1) type에 따른 whoChange 강제
        2) 배치된 작업(isExcludedTask=false)은 start/end 필수 + end > start
        """
        if self.type == TaskType.FIXED and self.who_change != WhoChange.USER:
            raise ValueError("type=FIXED 인 경우 whoChange는 USER여야 합니다.")
        if self.type == TaskType.FLEX and self.who_change != WhoChange.AI:
            raise ValueError("type=FLEX 인 경우 whoChange는 AI여야 합니다.")

        if not self.is_excluded_task:
            if self.start_at is None or self.end_at is None:
                raise ValueError("isExcludedTask=false(배치됨) 인 경우 startAt/endAt은 필수입니다.")
            if _hhmm_to_minutes(self.end_at) <= _hhmm_to_minutes(self.start_at):
                raise ValueError("배치된 작업은 endAt이 startAt보다 뒤여야 합니다.")

        return self
```
```python
class PlannerGenerationResponse(BaseModel):
    """
    [응답] POST /ai/v1/planners Response Body.

    - success: 배치 결과 생성 성공 여부
    - processTime: 처리 시간(초)
    - results: 작업별 배치 결과 리스트 (Schedule 업데이트에 사용)
    """
    model_config = ConfigDict(populate_by_name=True)

    success: bool = Field(..., description="요청 처리 성공 여부", example=True)
    process_time: float = Field(..., alias="processTime", description="서버 처리 시간(초)", example=1.42)
    results: List[PlannerTaskOutput] = Field(..., description="작업 단위 배치 결과 목록")
```
### 4) Request 예시 JSON (POST /ai/v1/planners)
```json
{
  "userId": 123456789,
  "focusTimeZone": "EVENING",
  "dayEndTime": "23:00",
  "startArrange": "18:30",
  "tasks": [
    {
      "taskId": 1,
      "dayPlanId": 101,
      "title": "팀 주간회의",
      "type": "FIXED",
      "startAt": "19:00",
      "endAt": "20:00",
      "estimatedTimeRange": null,
      "focusLevel": null,
      "isUrgent": null
    },
    {
      "taskId": 2,
      "dayPlanId": 101,
      "title": "통계학 실습 과제",
      "type": "FLEX",
      "startAt": null,
      "endAt": null,
      "estimatedTimeRange": "HOUR_1_TO_2",
      "focusLevel": 8,
      "isUrgent": true
    },
    {
      "taskId": 3,
      "dayPlanId": 101,
      "title": "운동",
      "type": "FLEX",
      "startAt": null,
      "endAt": null,
      "estimatedTimeRange": "MINUTE_30_TO_60",
      "focusLevel": 5,
      "isUrgent": false
    },
    {
      "taskId": 4,
      "dayPlanId": 101,
      "title": "저녁 식사",
      "type": "FIXED",
      "startAt": "20:30",
      "endAt": "21:10",
      "estimatedTimeRange": null,
      "focusLevel": null,
      "isUrgent": null
    }
  ]
}
```

### 5) Response 예시 JSON (배치 성공) (POST /ai/v1/planners)
- type=FIXED → whoChange=USER (고정 일정은 유지)
- type=FLEX → whoChange=AI (AI가 배치 결과 생성)
- isTodolist는 전부 false
- 제외된 작업은 isExcludedTask=true, startAt/endAt은 null 가능
```json
{
  "success": true,
  "processTime": 1.37,
  "results": [
    {
      "userId": 123456789,
      "taskId": 1,
      "dayPlanId": 101,
      "title": "팀 주간회의",
      "type": "FIXED",
      "whoChange": "USER",
      "startAt": "19:00",
      "endAt": "20:00",
      "isExcludedTask": false,
      "isTodolist": false
    },
    {
      "userId": 123456789,
      "taskId": 2,
      "dayPlanId": 101,
      "title": "통계학 실습 과제",
      "type": "FLEX",
      "whoChange": "AI",
      "startAt": "21:15",
      "endAt": "22:45",
      "isExcludedTask": false,
      "isTodolist": false
    },
    {
      "userId": 123456789,
      "taskId": 3,
      "dayPlanId": 101,
      "title": "운동",
      "type": "FLEX",
      "whoChange": "AI",
      "startAt": null,
      "endAt": null,
      "isExcludedTask": true,
      "isTodolist": false
    },
    {
      "userId": 123456789,
      "taskId": 4,
      "dayPlanId": 101,
      "title": "저녁 식사",
      "type": "FIXED",
      "whoChange": "USER",
      "startAt": "20:30",
      "endAt": "21:10",
      "isExcludedTask": false,
      "isTodolist": false
    }
  ]
}
```

USER
  ↕
Frontend 
  ↕
Backend 
  ├─→ ML API Server (FastAPI)
  │   ├─→ POST /api/v1/recommendations (식당 추천)
  │   ├─→ POST /api/v2/classify (특성 분석)
  │   └─→ POST /api/v1/validation-receipt (영수증 검증)
  ├─→ MySQL (사용자, 그룹, 회식 데이터)
  └─→ MongoDB (리뷰, 식당, 특성 데이터)
# III. API 역할 및 연동 관계

## III-1. 시스템 아키텍처
```bash
USER
  ↕
Frontend
  ↕
Backend
  ├─→ MySQL (Users, Schedule)
  │     ├─→ Users (userId, focusTimeZone, dayEndTime 조회)
  │     └─→ Schedule (dayPlanId 기준 작업 목록 조회 / 배치 결과 업데이트)
  └─→ AI API Server (FastAPI)
        ├─→ AI Planner Engine (배치/제외 결정 로직)
        └─→ POST /ai/v1/planners (플래너 자동 배치 생성)
```

## III-2. API별 역할 및 책임
### 1) Planner Auto-Scheduling API (POST /ai/v1/planners)

> 주요 기능: 사용자의 설정(몰입 시간대, 하루 마무리 시간)과 해당 dayPlanId의 전체 작업 목록을 입력받아, FLEX 작업의 시간 배치/제외 여부를 결정하고 일괄 결과를 반환한다. (결과는 Backend가 Schedule 테이블에 업데이트)

#### 핵심 역할

- 고정 일정(FIXED) 유지
  - type=FIXED 작업은 입력된 startAt/endAt(HH:MM)을 유지(원칙적으로 변경하지 않음)

- 유동 일정(FLEX) 자동 배치
    - estimatedTimeRange, focusLevel, isUrgent, focusTimeZone, startArrange, dayEndTime을 고려해 startAt/endAt(HH:MM) 산출

- 제외 작업 판정
    - 남은 시간/제약 조건으로 배치가 불가능한 FLEX 작업은 isExcludedTask=true로 반환(시간은 null 가능)

- 출력 규칙 강제
    - whoChange: FIXED → USER, FLEX → AI
    - isTodolist: 응답은 전부 false
    - 시간 입출력은 항상 HH:MM 문자열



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