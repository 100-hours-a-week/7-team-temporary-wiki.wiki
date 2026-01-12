## 최종 수정일 : 2026년 1월 9일   
> 수정 이력
> - 26.01.09 AI 플래너 생성 API 명세서 초안 작성 (`who_change`, `is_excluded_Task`, `is_Todolist` 변수명 가칭)  
> - 26.01.11 개인화 AI API 명세서 초안 작성
> - 26.01.12 AI 플래너 생성 API 변수 변경 수정 ()`who_change`, `is_excluded_Task`, `is_Todolist`)

## 작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)
---

# 목차

> 제출. [API 명세서 문서](#제출-API-명세서) ※중요  
>
> I. [API 엔드포인트 목록](#I-API-엔드포인트-목록)  
>
> II. [API 입출력 명세(Pydantic Model)](#II-API-입출력-명세Pydantic-Model)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-1. [AI 플래너 생성 (POST /ai/v1/planners)](#II-1-AI-플래너-생성-POST-aiv1planners)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) [Enum](#1-Enum-POST-aiv1planners)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) [Request Models](#2-Request-Models-POST-aiv1planners)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) [Response Models](#3-Response-Models-POST-aiv1planners)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-2. [개인화 AI (POST /ai/v1/personalizations/ingest)](#II-2-개인화-AI-POST-aiv1personalizationsingest)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) [Enum](#1-Enum-POST-aiv1personalizationsingest)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) [Request Models](#2-Request-Models-POST-aiv1personalizationsingest)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) [Response Models](#3-Response-Models-POST-aiv1personalizationsingest)  
> &nbsp;&nbsp;&nbsp;&nbsp;II-3. [주간 레포트 작성 (POST /ai/v2/reports/weekly)](#II-3-주간-레포트-작성-POST-aiv2reportsweekly)    
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) [Request Models](#1-Request-Models-POST-aiv2reportsweekly)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) [Response Models](#2-Response-Models-POST-aiv2reportsweekly)  
> 
> III. [API 역할 및 연동 관계](#III-API-역할-및-연동-관계)  
> &nbsp;&nbsp;&nbsp;&nbsp;III-1. [시스템 아키텍처](#III-1-시스템-아키텍처)  
> &nbsp;&nbsp;&nbsp;&nbsp;III-2. [API별 역할 및 책임](#III-2-API별-역할-및-책임) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) [Planner Auto-Scheduling API (POST /ai/v1/planners)](#1-Planner-Auto-Scheduling-API-POST-aiv1planners)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) [Personalization Ingest API (POST /ai/v1/personalizations/ingest)](#2-Personalization-Ingest-API-POST-aiv1personalizationsingest)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) [Weekly Report API (POST /ai/v2/reports/weekly)](#3-Weekly-Report-API-POST-aiv2reportsweekly)  
>
> IV. [API 호출 및 응답 예시](#IV-API-호출-및-응답-예시)  
> &nbsp;&nbsp;&nbsp;&nbsp;IV-1. [엔드포인트 : POST /ai/v1/planners](#IV-1-엔드포인트--POST-aiv1planners)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 ~ 2) [Planners Request Body 구조와 예시](#1-Planners-Request-Body) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 ~ 4) [Planners Response Body (200 OK) 구조와 예시](#3-Planners-Response-Body-200-OK) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5 ~ 9) [Planners Response Body (Error 모음):](#5-Planners-Response-400-Bad-Request)  
> &nbsp;&nbsp;&nbsp;&nbsp;IV-2. [엔드포인트 : POST /ai/v1/planners](#IV-2-엔드포인트--POST-aiv1personalizationsingest)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 ~ 2) [Personalizations Request Body 구조와 예시](#1-Personalizations-Request-Body) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 ~ 4) [Personalizations Response Body (200 OK) 구조와 예시](#3-Personalizations-Response-Body-200-OK) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5 ~ 9) [Personalizations Response Body (Error 모음):](#5-Personalizations-Response-400-Bad-Request)  
> &nbsp;&nbsp;&nbsp;&nbsp;IV-3. [엔드포인트 : POST /ai/v1/planners](#IV-3-엔드포인트--POST-aiv2reportsweekly)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 ~ 2) [Reports Request Body 구조와 예시](#1-Reports-Request-Body) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 ~ 4) [Reports Response Body (200 OK) 구조와 예시](#3-Reports-Response-Body-200-OK) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5 ~ 10) [Reports Response Body (Error 모음):](#5-Reports-Response-400-Bad-Request)  
> &nbsp;&nbsp;&nbsp;&nbsp;IV-5. [API별 Status Code 리스트](#IV-5-API별-Status-Code-리스트) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1) [FUNCTION_NAME 리스트](#1-FUNCTION_NAME-리스트)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2) [PLANNER_GENERATE의 Status Code](#2-PLANNER_GENERATE의-Status-Code)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3) [PLANNER_GENERATE의 Status Code](#3-PERSONALIZATION_INGEST의-Status-Code)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4) [PLANNER_GENERATE의 Status Code](#4-WEEKLY_REPORT의-Status-Code)  
> 
>
> 부록. [서비스 관점의 필요성](#부록-서비스-관점의-필요성)  

---

# 제출. API 명세서
### **↑** [목차로 돌아가기](#목차)

- https://docs.google.com/spreadsheets/d/1A5t_iNQ0oLMcExzv5E8xVIkFPS9RHNo-5nr7BGNHFfA/edit?gid=1878554884#gid=1878554884

---

# I. API 엔드포인트 목록
### **↑** [목차로 돌아가기](#목차)

번호 | HTTP Method | 엔드포인트 | 기능 설명
-- | -- | -- | --
1 | POST | /ai/v1/planners | AI 플래너 생성
2 | POST | /ai/v1/personalizations/ingest | 개인화 AI
3 | POST | /ai/v2/reports/weekly | 주간 레포트 작성
4 | POST | /ai/v2/chat/respond | 챗봇 서버

## I-1. AI 플래너 생성
- 백엔드가 보낸 Todo list + 사용자 프로필 + 배치 기준 시간을 받아 플래너 배정 결과 생성
- 결과로 배정된 Task 리스트(시간 포함) 반환

## I-2. 개인화 AI
- 백엔드가 주기적으로 보내는 완료 플래너 + 수정이력을 수신
- 매주 일요일 밤 10시에 이전주 일요일부터 어제자 토요일까지의 모든 플래너 데이터를 AI 서버로 전송
- 이것을 AI DB에 저장 후 완료 메세지 송출

## I-3. 주간 레포트 작성
- 백엔드 트리거(매주 월요일 0시 20분)로 실행
- 과거 데이터 기반 레포트 생성(LLM)
- 결과 레포트 반환(챗봇 대화내역에 삽입해야함)

## I-4. 챗봇 서버
- 사용자의 응답 수신 후 결과 반환 (대화 내역에 저장해야함)
- 요청에 따라 배치할 작업 리스트도 반환



# II. API 입출력 명세(Pydantic Model)

## II-1. AI 플래너 생성 (POST /ai/v1/planners)
### **↑** [목차로 돌아가기](#목차)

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
### **↑** [목차로 돌아가기](#목차)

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

class AssignmentStatus(str, Enum):
    """
    작업의 배치 상태(기존 is_excluded_Task / is_Todolist를 대체하는 단일 상태값).

    - NOT_ASSIGNED: 배치되지 않음 + Todo list에 존재함
      (즉, 아직 플래너에 배치도/제외도 되지 않은 상태)
    - ASSIGNED: 플래너에 배치됨
    - EXCLUDED: 제외된 리스트에 배치됨
    """
    NOT_ASSIGNED = "NOT_ASSIGNED"
    ASSIGNED = "ASSIGNED"
    EXCLUDED = "EXCLUDED"


class AssignedBy(str, Enum):
    """
    배치/할당/수정 주체.

    이 API의 출력 규칙(요구사항):
    - type=FIXED -> USER
    - type=FLEX  -> AI
    """
    USER = "USER"
    AI = "AI"
```

### 2) Request Models (POST /ai/v1/planners)
### **↑** [목차로 돌아가기](#목차)

```python
class PlannerTaskInput(BaseModel):
    """
    [요청] AI에게 전달되는 단일 작업(Task) 입력 모델.

    목적
    - 백엔드는 특정 dayPlanId에 속한 '모든 작업(FIXED+FLEX)'을 AI로 전달한다.
    - AI는 FIXED는 시간 유지, FLEX는 시간 배치(또는 제외/미배치) 결정을 한다.

    포함 필드 설명
    - taskId/dayPlanId: 결과를 Schedule에 정확히 업데이트하기 위한 식별자
    - title: AI가 작업 의미를 파악(우선순위/배치 판단)하는 데 사용 가능(응답에는 반환하지 않음)
    - type: FIXED/FLEX 구분
    - startAt/endAt: FIXED는 반드시 HH:MM 제공, FLEX는 null (미정)
    - estimatedTimeRange/focusLevel/isUrgent: 주로 FLEX 배치 우선순위/길이 결정에 사용
    """
    model_config = ConfigDict(populate_by_name=True)

    task_id: int = Field(..., alias="taskId", description="Schedule.Task_id", example=1)
    day_plan_id: int = Field(..., alias="dayPlanId", description="일자 플래너 묶음 ID", example=101)

    title: str = Field(..., max_length=60, description="작업 제목(응답에는 반환하지 않음)", example="통계학 실습 과제")
    type: TaskType = Field(..., description="작업 타입(FIXED/FLEX)")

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
        description="예상 소요 시간 범위(주로 FLEX에 사용)",
        example="HOUR_1_TO_2",
    )
    focus_level: Optional[int] = Field(
        None,
        alias="focusLevel",
        ge=1,
        le=10,
        description="몰입도(1~10, 주로 FLEX에 사용)",
        example=8,
    )
    is_urgent: Optional[bool] = Field(
        None,
        alias="isUrgent",
        description="급해요 여부(주로 FLEX에 사용)",
        example=True,
    )

    @model_validator(mode="after")
    def _validate_by_type(self) -> "PlannerTaskInput":
        # FIXED: start/end 필수 + end > start
        if self.type == TaskType.FIXED:
            if self.start_at is None or self.end_at is None:
                raise ValueError("type=FIXED 인 경우 startAt/endAt(HH:MM)은 필수입니다.")
            if _hhmm_to_minutes(self.end_at) <= _hhmm_to_minutes(self.start_at):
                raise ValueError("type=FIXED 인 경우 endAt은 startAt보다 뒤여야 합니다.")
        # FLEX: start/end는 null
        else:
            if self.start_at is not None or self.end_at is not None:
                raise ValueError("type=FLEX 인 경우 startAt/endAt은 null이어야 합니다.")
        return self

```

```python
class PlannerGenerationRequest(BaseModel):
    """
    [요청] POST /ai/v1/planners Request Body.

    목적
    - 사용자 설정 + 작업 목록을 한 번에 전달하고,
      AI가 배치 결과를 한 번에 반환하도록 하는 배치형 계약.

    포함 데이터
    - userId: 사용자 식별자
    - focusTimeZone: 몰입 시간대
    - dayEndTime: 하루 마무리 시간(HH:MM)
    - startArrange: 배치 버튼 클릭 시각(HH:MM)
    - tasks: 해당 dayPlanId의 모든 작업(FIXED+FLEX)
    """
    model_config = ConfigDict(populate_by_name=True)

    user_id: int = Field(..., alias="userId", description="Users.User_id", example=123456789)
    focus_time_zone: FocusTimeZone = Field(..., alias="focusTimeZone", description="사용자 몰입 시간대")
    day_end_time: TimeHHMM = Field(..., alias="dayEndTime", description="하루 마무리 시간(HH:MM)", example="23:00")
    start_arrange: TimeHHMM = Field(..., alias="startArrange", description="배치 버튼 클릭 시각(HH:MM)", example="18:30")

    tasks: List[PlannerTaskInput] = Field(..., min_length=1, description="입력된 모든 작업 목록")
```

### 3) Response Models (POST /ai/v1/planners)
### **↑** [목차로 돌아가기](#목차)

```python
class PlannerTaskResult(BaseModel):
    """
    [응답] AI가 결정한 단일 작업 결과.

    변경사항 반영
    - title: 응답에서 제거됨
    - isExcludedTask / isTodolist: 제거됨 -> assignmentStatus로 통합
    - whoChange: 변수명 변경 -> assignedBy

    필드 의미
    - assignedBy: FIXED는 USER, FLEX는 AI (요구사항 규칙)
    - assignmentStatus:
        * ASSIGNED  -> 플래너에 배치됨(startAt/endAt 필수)
        * EXCLUDED  -> 제외 리스트로 보냄(startAt/endAt null 가능)
        * NOT_ASSIGNED -> 배치되지 않음 + Todo list에 존재(startAt/endAt null)
    """
    model_config = ConfigDict(populate_by_name=True)

    user_id: int = Field(..., alias="userId", description="Users.User_id", example=123456789)
    task_id: int = Field(..., alias="taskId", description="Schedule.Task_id", example=1)
    day_plan_id: int = Field(..., alias="dayPlanId", description="일자 플래너 묶음 ID", example=101)

    type: TaskType = Field(..., description="작업 타입(FIXED/FLEX)")
    assigned_by: AssignedBy = Field(..., alias="assignedBy", description="FIXED=USER, FLEX=AI")
    assignment_status: AssignmentStatus = Field(..., alias="assignmentStatus", description="배치 상태(통합 상태값)")

    start_at: Optional[TimeHHMM] = Field(
        None,
        alias="startAt",
        description="배치된 시작 시간(HH:MM). ASSIGNED면 필수, 그 외는 null",
        example="21:15",
    )
    end_at: Optional[TimeHHMM] = Field(
        None,
        alias="endAt",
        description="배치된 종료 시간(HH:MM). ASSIGNED면 필수, 그 외는 null",
        example="22:45",
    )

    @model_validator(mode="after")
    def _validate_output_rules(self) -> "PlannerTaskResult":
        # 1) type에 따른 assignedBy 강제
        if self.type == TaskType.FIXED and self.assigned_by != AssignedBy.USER:
            raise ValueError("type=FIXED 인 경우 assignedBy는 USER여야 합니다.")
        if self.type == TaskType.FLEX and self.assigned_by != AssignedBy.AI:
            raise ValueError("type=FLEX 인 경우 assignedBy는 AI여야 합니다.")

        # 2) assignmentStatus에 따른 시간 필드 규칙
        if self.assignment_status == AssignmentStatus.ASSIGNED:
            if self.start_at is None or self.end_at is None:
                raise ValueError("assignmentStatus=ASSIGNED 인 경우 startAt/endAt은 필수입니다.")
            if _hhmm_to_minutes(self.end_at) <= _hhmm_to_minutes(self.start_at):
                raise ValueError("assignmentStatus=ASSIGNED 인 경우 endAt은 startAt보다 뒤여야 합니다.")
        else:
            # NOT_ASSIGNED / EXCLUDED는 배치 시간이 없으므로 null 권장(강제)
            if self.start_at is not None or self.end_at is not None:
                raise ValueError("assignmentStatus가 ASSIGNED가 아닌 경우 startAt/endAt은 null이어야 합니다.")

        return self

```
```python
class PlannerGenerationResponse(BaseModel):
    """
    [응답] POST /ai/v1/planners Response Body.

    - success: 결과 생성 성공 여부
    - processTime: 처리 시간(초)
    - results: 작업별 결과 리스트 (백엔드가 Schedule 업데이트에 사용)
    """
    model_config = ConfigDict(populate_by_name=True)

    success: bool = Field(..., description="요청 처리 성공 여부", example=True)
    process_time: float = Field(..., alias="processTime", description="서버 처리 시간(초)", example=1.42)
    results: List[PlannerTaskResult] = Field(..., description="작업 단위 배치 결과 목록")
```
## II-2. 개인화 AI (POST /ai/v1/personalizations/ingest)
### **↑** [목차로 돌아가기](#목차)

>공통 타입: API에서 시간은 항상 "HH:MM" 문자열로 주고받는다  
>(DB 저장 포맷(DATETIME 등)은 백엔드가 알아서 처리)
```python
from __future__ import annotations

from datetime import datetime
from enum import Enum
from typing import Annotated, List, Optional

from pydantic import BaseModel, ConfigDict, Field, model_validator

TimeHHMM = Annotated[
    str,
    Field(
        pattern=r"^(?:[01]\d|2[0-3]):[0-5]\d$",
        description="24시간제 HH:MM 형식",
        examples=["09:30", "18:00", "23:59"],
    ),
]


def _hhmm_to_minutes(t: str) -> int:
    hh, mm = t.split(":")
    return int(hh) * 60 + int(mm)
```

### 1) Enum (POST /ai/v1/personalizations/ingest)
### **↑** [목차로 돌아가기](#목차)

```python
class Gender(str, Enum):
    """
    Users.gender를 API 계약으로 제한하기 위한 Enum.

    - DB는 VARCHAR일 수 있으나, 모델 학습/개인화 파라미터 생성 시 일관성을 위해 제한.
    - 서비스 정책에 따라 OTHER 등을 확장 가능.
    """
    MALE = "MALE"
    FEMALE = "FEMALE"
    OTHER = "OTHER"


class FocusTimeZone(str, Enum):
    """
    Users.focusTimeZone(사용자 몰입 가능 시간대).

    개인화에서의 활용 예:
    - 몰입 시간대에 배치된 작업의 완료율/연장 빈도 기반 선호 가중치 업데이트
    """
    MORNING = "MORNING"
    AFTERNOON = "AFTERNOON"
    EVENING = "EVENING"
    NIGHT = "NIGHT"


class ScheduleStatus(str, Enum):
    """
    Schedule.status(일정 완료 상태).
    - TODO: 미완료
    - DONE: 완료 처리됨
    """
    TODO = "TODO"
    DONE = "DONE"


class TaskType(str, Enum):
    """
    Schedule.type(일정 타입).
    - FIXED: 사용자 고정 시간
    - FLEX : AI 배치 대상
    """
    FIXED = "FIXED"
    FLEX = "FLEX"


class AssignedBy(str, Enum):
    """
    Schedule.assignedBy(배치/할당 주체).

    기본 규칙(플래너 생성 API와 동일):
    - type=FIXED -> USER
    - type=FLEX  -> AI
    """
    USER = "USER"
    AI = "AI"


class AssignmentStatus(str, Enum):
    """
    Schedule.assignmentStatus(배치 상태 통합 값).

    - NOT_ASSIGNED: 배치되지 않음(= Todo에 존재)
    - ASSIGNED: 플래너에 배치됨
    - EXCLUDED: 제외 리스트로 이동
    """
    NOT_ASSIGNED = "NOT_ASSIGNED"
    ASSIGNED = "ASSIGNED"
    EXCLUDED = "EXCLUDED"


class EstimatedTimeRange(str, Enum):
    """
    Schedule.estimatedTimeRange(예상 소요 시간 구간).

    개인화에서의 활용 예:
    - 사용자 실제 수정(CHANGE_DURATION) 패턴과 결합해 '예상시간 보정' 파라미터 생성
    """
    MINUTE_UNDER_30 = "MINUTE_UNDER_30"
    MINUTE_30_TO_60 = "MINUTE_30_TO_60"
    HOUR_1_TO_2 = "HOUR_1_TO_2"
    HOUR_2_TO_4 = "HOUR_2_TO_4"
    HOUR_OVER_4 = "HOUR_OVER_4"


class ScheduleHistoryEventType(str, Enum):
    """
    ScheduleHistory.eventType(사용자 편집 이벤트 타입).

    - ASSIGN_TIME: 시간 배치 확정(예: null -> 13:00~14:00)
    - MOVE_TIME: 시간대 이동(예: 13:00~14:00 -> 14:00~15:00)
    - CHANGE_DURATION: 길이 변경(예: 13:00~14:00 -> 13:00~15:00)
    """
    ASSIGN_TIME = "ASSIGN_TIME"
    MOVE_TIME = "MOVE_TIME"
    CHANGE_DURATION = "CHANGE_DURATION"
```


### 2) Request Models (POST /ai/v1/personalizations/ingest)
### **↑** [목차로 돌아가기](#목차)
```python
class PersonalizationUserInput(BaseModel):
    """
    [요청] Users 테이블 기반 사용자 정보.

    목적
    - 개인화 파라미터 생성의 '기본 사용자 컨텍스트' 입력.

    필드 설명
    - userId: Users.User_id
    - gender: Users.gender
    - age: 백엔드가 birth 등을 가공하여 정수로 제공
    - focusTimeZone: Users.focusTimeZone
    - dayEndTime: Users.dayEndTime을 백엔드가 HH:MM으로 변환하여 제공
    """
    model_config = ConfigDict(populate_by_name=True)

    user_id: int = Field(..., alias="userId", description="Users.User_id", example=123456789)
    gender: Gender = Field(..., description="Users.gender", example="MALE")
    age: int = Field(..., ge=0, le=130, description="나이(정수, 백엔드 가공)", example=26)
    focus_time_zone: FocusTimeZone = Field(..., alias="focusTimeZone", description="몰입 시간대", example="EVENING")
    day_end_time: TimeHHMM = Field(..., alias="dayEndTime", description="하루 마무리 시간(HH:MM)", example="23:00")

```
```python
class ScheduleIngestItem(BaseModel):
    """
    [요청] Schedule 테이블 기반 작업(일정) 데이터.

    목적
    - 해당 날짜 플래너에서 각 작업이 어떤 상태로 종료되었는지(DONE/TODO)
    - 배치 상태가 어땠는지(ASSIGNED/EXCLUDED/NOT_ASSIGNED)
    - 작업 특성(예상시간/몰입도/급함)을 포함하여 개인화 파라미터를 갱신한다.

    시간 규칙
    - assignmentStatus=ASSIGNED -> startAt/endAt(HH:MM) 필수
    - NOT_ASSIGNED/EXCLUDED -> startAt/endAt은 null
    """
    model_config = ConfigDict(populate_by_name=True)

    task_id: int = Field(..., alias="taskId", description="Schedule.Task_id", example=1)
    day_plan_id: int = Field(..., alias="dayPlanId", description="Schedule.dayPlanId", example=101)

    title: str = Field(..., max_length=60, description="작업 제목(개인화 학습에 사용)", example="통계학 실습 과제")
    status: ScheduleStatus = Field(..., description="완료 상태", example="DONE")
    type: TaskType = Field(..., description="작업 타입", example="FLEX")

    assigned_by: AssignedBy = Field(..., alias="assignedBy", description="배치 주체", example="AI")
    assignment_status: AssignmentStatus = Field(..., alias="assignmentStatus", description="배치 상태", example="ASSIGNED")

    start_at: Optional[TimeHHMM] = Field(
        None, alias="startAt", description="시작 시간(HH:MM). ASSIGNED면 필수", example="21:15"
    )
    end_at: Optional[TimeHHMM] = Field(
        None, alias="endAt", description="종료 시간(HH:MM). ASSIGNED면 필수", example="22:45"
    )

    estimated_time_range: Optional[EstimatedTimeRange] = Field(
        None, alias="estimatedTimeRange", description="예상 소요 시간 구간", example="HOUR_1_TO_2"
    )
    focus_level: Optional[int] = Field(
        None, alias="focusLevel", ge=1, le=10, description="몰입도(1~10)", example=8
    )
    is_urgent: Optional[bool] = Field(None, alias="isUrgent", description="급해요 여부", example=True)

    @model_validator(mode="after")
    def _validate_rules(self) -> "ScheduleIngestItem":
        # type 기반 assignedBy 기본 규칙
        if self.type == TaskType.FIXED and self.assigned_by != AssignedBy.USER:
            raise ValueError("type=FIXED 인 경우 assignedBy는 USER여야 합니다.")
        if self.type == TaskType.FLEX and self.assigned_by != AssignedBy.AI:
            raise ValueError("type=FLEX 인 경우 assignedBy는 AI여야 합니다.")

        # assignmentStatus 기반 시간 규칙
        if self.assignment_status == AssignmentStatus.ASSIGNED:
            if self.start_at is None or self.end_at is None:
                raise ValueError("assignmentStatus=ASSIGNED 인 경우 startAt/endAt은 필수입니다.")
            if _hhmm_to_minutes(self.end_at) <= _hhmm_to_minutes(self.start_at):
                raise ValueError("endAt은 startAt보다 뒤여야 합니다.")
        else:
            if self.start_at is not None or self.end_at is not None:
                raise ValueError("assignmentStatus가 ASSIGNED가 아닌 경우 startAt/endAt은 null이어야 합니다.")

        return self
```
```python
class ScheduleHistoryIngestItem(BaseModel):
    """
    [요청] ScheduleHistory 테이블 기반 변경 이력 데이터.

    핵심 포인트
    - createdAt(DATETIME(6))를 포함한다.
    - 하나의 작업(taskId)에 대해 수정이 여러 번 발생한 경우,
      AI는 createdAt을 기준으로 정렬하여 '수정 시퀀스'를 재구성한다.

    필드 설명
    - scheduleId: ScheduleHistory.scheduleId (= Schedule.taskId)
    - eventType: ASSIGN_TIME / MOVE_TIME / CHANGE_DURATION
    - prevStartAt/prevEndAt/newStartAt/newEndAt: HH:MM (단, ASSIGN_TIME의 prev는 null 가능)
    - createdAt: DATETIME(6) (예: "2026-01-10T21:40:15.123456")
      * 백엔드가 DB의 DATETIME(6)을 ISO 8601로 변환하여 전달
    """
    model_config = ConfigDict(populate_by_name=True)

    schedule_id: int = Field(..., alias="scheduleId", description="ScheduleHistory.scheduleId (= taskId)", example=2)
    event_type: ScheduleHistoryEventType = Field(..., alias="eventType", description="이벤트 타입", example="MOVE_TIME")

    prev_start_at: Optional[TimeHHMM] = Field(None, alias="prevStartAt", description="변경 전 시작(HH:MM)", example="20:30")
    prev_end_at: Optional[TimeHHMM] = Field(None, alias="prevEndAt", description="변경 전 종료(HH:MM)", example="22:00")

    new_start_at: Optional[TimeHHMM] = Field(None, alias="newStartAt", description="변경 후 시작(HH:MM)", example="21:15")
    new_end_at: Optional[TimeHHMM] = Field(None, alias="newEndAt", description="변경 후 종료(HH:MM)", example="22:45")

    created_at: datetime = Field(
        ...,
        alias="createdAt",
        description="이벤트 발생 시각(DATETIME(6) -> ISO 8601). 수정 시퀀스 정렬에 사용",
        examples=["2026-01-10T21:40:15.123456"],
    )

    @model_validator(mode="after")
    def _validate_history(self) -> "ScheduleHistoryIngestItem":
        # new 값은 원칙적으로 필수(변경 결과)
        if self.new_start_at is None or self.new_end_at is None:
            raise ValueError("newStartAt/newEndAt은 필수입니다.")
        if _hhmm_to_minutes(self.new_end_at) <= _hhmm_to_minutes(self.new_start_at):
            raise ValueError("newEndAt은 newStartAt보다 뒤여야 합니다.")

        # MOVE_TIME / CHANGE_DURATION은 prev도 필수
        if self.event_type in (ScheduleHistoryEventType.MOVE_TIME, ScheduleHistoryEventType.CHANGE_DURATION):
            if self.prev_start_at is None or self.prev_end_at is None:
                raise ValueError("MOVE_TIME/CHANGE_DURATION 인 경우 prevStartAt/prevEndAt이 필요합니다.")
            if _hhmm_to_minutes(self.prev_end_at) <= _hhmm_to_minutes(self.prev_start_at):
                raise ValueError("prevEndAt은 prevStartAt보다 뒤여야 합니다.")

        # ASSIGN_TIME은 prev가 null일 수 있음(최초 배치)
        return self
```
```python
class PersonalizationIngestRequest(BaseModel):
    """
    [요청] POST /ai/v1/personalizations/ingest Request Body.

    목적
    - 플래너 종료 48시간 후, Backend가 수집 데이터를 한 번에 전달한다.
    - AI 서버는 이를 기반으로 개인화 파라미터를 생성해 AI DB에 저장한다.

    구성
    - user: Users 기반 사용자 정보(가공 포함: age)
    - schedules: Schedule 기반 해당 날짜 작업 목록
    - scheduleHistories: ScheduleHistory 기반 변경 이력(정렬 키: createdAt)
    """
    model_config = ConfigDict(populate_by_name=True)

    user: PersonalizationUserInput = Field(..., description="Users 기반 사용자 정보")
    schedules: List[ScheduleIngestItem] = Field(default_factory=list, description="Schedule 기반 작업 목록")
    schedule_histories: List[ScheduleHistoryIngestItem] = Field(
        default_factory=list,
        alias="scheduleHistories",
        description="ScheduleHistory 기반 변경 이력 목록(createdAt으로 정렬 가능)",
    )
```

### 3) Response Models (POST /ai/v1/personalizations/ingest)
### **↑** [목차로 돌아가기](#목차)
```python
class PersonalizationIngestResponse(BaseModel):
    """
    [응답] 저장 결과만 반환(요구사항).

    - success: AI DB 저장 성공 여부
    - processTime: 처리 시간(초)
    - message: 결과 메시지(예: '저장 성공')
    """
    model_config = ConfigDict(populate_by_name=True)

    success: bool = Field(..., description="저장 성공 여부", example=True)
    process_time: float = Field(..., alias="processTime", description="서버 처리 시간(초)", example=0.84)
    message: str = Field(..., description="결과 메시지", example="저장 성공")
```

## II-3. 주간 레포트 작성 (POST /ai/v2/reports/weekly)
### **↑** [목차로 돌아가기](#목차)
> 공통 타입: ISO 8601 datetime
```python
from __future__ import annotations

from datetime import datetime
from typing import Annotated

from pydantic import BaseModel, ConfigDict, Field, model_validator

ISO8601DateTime = Annotated[
    datetime,
    Field(
        description="ISO 8601 datetime (timezone 포함 권장). 예: 2026-01-12T00:20:00+09:00",
        examples=["2026-01-12T00:20:00+09:00", "2026-01-12T00:20:00.123456+09:00"],
    ),
]

BigInt64 = Annotated[
    int,
    Field(
        ge=1,
        le=9_223_372_036_854_775_807,  # signed BIGINT max
        description="BIGINT(64-bit) 범위 정수",
        examples=[1000000000001],
    ),
]
```

### 1) Request Models (POST /ai/v2/reports/weekly)
### **↑** [목차로 돌아가기](#목차)
```python
class WeeklyReportGenerateRequest(BaseModel):
    """
    [요청] POST /ai/v2/reports/weekly

    입력
    - baseTime(ISO 8601): 기준 시간(월요일이라고 가정). AI는 이 값을 기준으로 과거 1주 데이터를 조회.
    - reportId(BIGINT): 레포트 식별자(백엔드 발급)
    - userId(BIGINT): 대상 사용자 식별자

    처리
    - AI 서버는 /ai/v1/personalizations/ingest로 누적된 내부 데이터를 사용해 레포트를 생성한다.
    """
    model_config = ConfigDict(populate_by_name=True)

    report_id: BigInt64 = Field(..., alias="reportId", description="레포트 ID(BIGINT)")
    user_id: BigInt64 = Field(..., alias="userId", description="Users.User_id(BIGINT)")

    base_time: ISO8601DateTime = Field(..., alias="baseTime", description="기준 시각(월요일 가정)")

    @model_validator(mode="after")
    def _validate_base_time_is_monday(self) -> "WeeklyReportGenerateRequest":
        # 월요일(Monday=0). '가정'을 계약으로 강제하고 싶으면 유지, 아니면 삭제 가능.
        if self.base_time.weekday() != 0:
            raise ValueError("baseTime은 월요일이어야 합니다(주간 레포트 기준 시각).")
        return self
```

### 2) Response Models (POST /ai/v2/reports/weekly)
### **↑** [목차로 돌아가기](#목차)
```python
class WeeklyReportGenerateResponse(BaseModel):
    """
    [응답] POST /ai/v2/reports/weekly

    출력
    - reportId(BIGINT): 요청과 동일한 레포트 ID
    - content(VARCHAR(3000)): 생성된 레포트 본문(최대 3000자)
      - 형태는 MARKDOWN 고정
    - sendAt(ISO 8601): 백엔드로 전달(발송) 시각
    """
    model_config = ConfigDict(populate_by_name=True)

    success: bool = Field(..., description="레포트 생성 및 전달 성공 여부", example=True)
    process_time: float = Field(..., alias="processTime", description="서버 처리 시간(초)", example=2.41)

    report_id: BigInt64 = Field(..., alias="reportId", description="레포트 ID(BIGINT)")
    content: str = Field(
        ...,
        max_length=3000,
        description="주간 레포트 본문(VARCHAR(3000))",
        examples=["# 1월 2주차 주간 레포트\n\n- 완료율: 72%\n- ..."],
    )
    send_at: ISO8601DateTime = Field(..., alias="sendAt", description="발송 시각(ISO 8601)")
```

## II-4. 챗봇 (POST /ai/v2/chat/respond)
### **↑** [목차로 돌아가기](#목차)
```python
```

### 1) Enum (POST /ai/v2/chat/respond)
### **↑** [목차로 돌아가기](#목차)
```python
```

### 2) Request Models (POST /ai/v2/chat/respond)
### **↑** [목차로 돌아가기](#목차)
```python
```

### 3) Response Models (POST /ai/v2/chat/respond)
### **↑** [목차로 돌아가기](#목차)
```python
```



# III. API 역할 및 연동 관계

## III-1. 시스템 아키텍처
### **↑** [목차로 돌아가기](#목차)

```bash
USER
  ↕
Frontend
  ↕
Backend
  ├─→ MySQL (Users, Schedule, ScheduleHistory)
  │     ├─→ Users (userId, gender, age(가공), focusTimeZone, dayEndTime 조회)
  │     ├─→ Schedule (dayPlanId 기준 작업 목록 조회 / 배치 결과 업데이트)
  │     └─→ ScheduleHistory (scheduleId=taskId 기준 변경 이력 조회)
  └─→ AI API Server (FastAPI)
        ├─→ AI Planner Engine
        │     ├─→ POST /ai/v1/planners (플래너 자동 배치 생성)
        │     └─→ AI DB (개인화 파라미터 저장소)
        ├─→ Personalization Engine
        │     ├─→ POST /ai/v1/personalizations/ingest (매주 일요일 22:00 트리거,  개인화 파라미터 생성/저장)
        │     └─→ AI DB (개인화 파라미터 저장소)
        └─→ Weekly Report Engine
              ├─→ (매주 월요일 00:20 트리거) Backend → AI Server
              │     └─→ POST /ai/v2/reports/weekly (주간 레포트 생성 요청: baseTime, reportId, userId)
              ├─→ AI DB (개인화/히스토리 기반 레포트 생성에 필요한 누적 데이터 조회)
              └─→ Backend (레포트 반환: reportId, content(VARCHAR(3000)), sendAt(ISO 8601))
                    └─→ Chat DB/Conversation Store
                          └─→ 주간 레포트를 '챗봇 대화 시작점(seed)'으로 저장(사용자 질문 진입점)


```

## III-2. API별 역할 및 책임

### 1) Planner Auto-Scheduling API (POST /ai/v1/planners)
### **↑** [목차로 돌아가기](#목차)

#### 주요 기능
사용자의 설정(몰입 시간대, 하루 마무리 시간)과 해당 dayPlanId의 전체 작업 목록을 입력받아,     
FLEX 작업의 시간 배치/제외 여부를 결정하고 일괄 결과를 반환한다.  
(결과는 Backend가 Schedule 테이블에 업데이트)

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

#### 입력 데이터 (Backend → AI API)

- 사용자 설정(Users 기반)
  - userId
  - focusTimeZone
  - dayEndTime (HH:MM)

- 배치 트리거 정보
  - startArrange (HH:MM) : “배치하기” 버튼을 누른 시각

- 작업 목록(Schedule 기반: 해당 dayPlanId의 전체 작업)
  - taskId, dayPlanId, title, type
  - startAt, endAt (HH:MM, FIXED는 필수 / FLEX는 null)
  - estimatedTimeRange, focusLevel, isUrgent (주로 FLEX 배치에 사용)
>참고: AI API는 DB에 직접 접근하지 않는 구조를 전제로 한다(필요 데이터는 Backend가 모두 제공).

#### 출력 데이터 (AI API → Backend)

- 공통
  - success: 작업 성공 여부
  - processTime: 서버 처리 시간

- 작업별 결과(results[])
- userId, taskId, dayPlanId
- title, type
- whoChange (FIXED=USER / FLEX=AI)
- startAt, endAt (HH:MM, 제외 시 null 가능)
- isExcludedTask (true/false)
- isTodolist (전부 false)

#### 데이터 흐름

1. Frontend → Backend: 사용자가 특정 날짜 플래너에서 “배치하기” 클릭(→ startArrange 생성)

2. Backend → MySQL
    - Users에서 userId, focusTimeZone, dayEndTime 조회
    - Schedule에서 해당 dayPlanId의 전체 작업 목록 조회(FIXED+FLEX)
    - 시간 관련 값은 Backend가 HH:MM으로 변환/정규화

3. Backend → AI API Server: POST /ai/v1/planners로 배치 요청 전송(사용자 설정 + 전체 작업)

4. AI API 내부 처리
   - FIXED 유지
   - FLEX 배치(시간 산출) 또는 제외 판정
   - 출력 규칙 적용(whoChange, isTodolist=false, HH:MM 포맷)

5. AI API → Backend: 배치 결과(results) 반환

6. Backend → MySQL(Schedule): 반환된 결과를 기준으로 startAt/endAt, isExcludedTask, who_change 등 업데이트/저장

7. Backend → Frontend: 최종 플래너(배치된 작업 + 제외 목록) 응답/표시

### 2) Personalization Ingest API (POST /ai/v1/personalizations/ingest)
### **↑** [목차로 돌아가기](#목차)
#### 주요 기능
매주 일요일 밤 10시에,  
Backend가 Users/Schedule/ScheduleHistory 일주일치 데이터(저번주 일요일 ~ 어제자 토요일)를 모아 AI 서버로 전달하면,   
AI 서버가 이를 기반으로 개인화 파라미터를 생성하여 AI DB에 저장하고,  
Backend에 “저장 성공/실패” 응답만 반환한다.

#### 핵심 역할

- 사용자 기본 컨텍스트 수집
  - gender, age(정수), focusTimeZone, dayEndTime 등 개인화의 기준이 되는 “사용자 설정” 입력

- 해당 날짜 플래너 결과 수집(Schedule)
  - 작업별 status(DONE/TODO), type(FIXED/FLEX), assignedBy, assignmentStatus, estimatedTimeRange, focusLevel, isUrgent
  - 실제 배치된 작업은 startAt/endAt(HH:MM) 포함

- 사용자 수정 패턴 수집(ScheduleHistory)
  - eventType(ASSIGN_TIME / MOVE_TIME / CHANGE_DURATION) + 변경 전/후 시간(HH:MM)
  - “시간대를 자주 옮기는지”, “길이를 늘리는지/줄이는지” 같은 행동 특성 학습 근거 확보

- 개인화 파라미터 생성 및 저장
  - AI 서버 내부에서 개인화 파라미터(예: 시간대 선호 가중치, 과소/과대 추정 보정, 수정 빈도 기반 신뢰도 등) 산출
  - 결과를 AI DB에 저장(Backend DB에 저장하지 않음)

- 응답은 저장 결과만 반환
  - 민감/복잡한 개인화 파라미터 자체를 Backend로 되돌려 보내지 않고 “저장 성공/실패”만 반환하여 책임 경계를 명확화

#### 입력 데이터 (Backend → AI API)

- Users 기반
  - userId, gender, age(정수, 백엔드 가공), focusTimeZone, dayEndTime(HH:MM)
- Schedule 기반(해당 날짜/플랜의 전체 작업)
  - taskId, dayPlanId, title, status, type
  - assignedBy, assignmentStatus
  - startAt, endAt (HH:MM, 배치된 경우)
  - estimatedTimeRange, focusLevel, isUrgent

- ScheduleHistory 기반(변경 이력)
  - scheduleId(=taskId), eventType
  - prevStartAt, prevEndAt, newStartAt, newEndAt (모두 HH:MM)
>참고: 이 API는 “플래너 종료 48시간 후”에 호출되도록 Backend 스케줄러/배치 잡이 트리거하는 것을 전제로 한다.

#### 출력 데이터 (AI API → Backend)

- success: 저장 성공 여부
- processTime: 서버 처리 시간
- message: 결과 메시지(예: "저장 성공")

#### 데이터 흐름
1. 매주 일요일 밤 10시

2. Backend → MySQL
    - Users에서 개인화 입력(gender, age, focusTimeZone, dayEndTime) 조회(나이는 Backend가 정수로 가공)
    - Schedule에서 해당 dayPlanId의 작업 결과 조회(배치 상태/완료 여부 포함)
    - ScheduleHistory에서 해당 날짜 플랜의 변경 이력 조회(scheduleId=taskId 기준)
    - 시간 관련 값은 Backend가 HH:MM으로 변환/정규화

3. Backend → AI API Server: POST /ai/v1/personalizations/ingest로 수집 데이터 전송

4. AI API 내부 처리
    - 입력 데이터를 기반으로 개인화 파라미터 생성
    - AI DB에 개인화 파라미터 저장(업서트/버전 관리 등은 AI DB 정책에 따름)

5. AI API → Backend: 저장 결과(success, message) 반환

6. Backend(선택): 성공/실패 로그 기록, 재시도 큐 적재, 모니터링 지표 수집 등 운영 처리

### 3) Weekly Report API (POST /ai/v2/reports/weekly)
### **↑** [목차로 돌아가기](#목차)

#### 주요 기능
매주 월요일 00:20에 Backend가 트리거를 보내면,  
AI 서버는 baseTime(월요일 기준)을 기반으로 직전 1주 데이터를 내부(AI DB)에서 조회하여 **주간 레포트(content)**를 생성하고,  
reportId, content(VARCHAR(3000)), sendAt(ISO 8601)를 Backend로 반환한다.  
Backend는 이 레포트를 챗봇 대화 시작점(seed) 으로 저장하여 사용자가 추후 질문할 수 있게 한다.

#### 핵심 역할

- 주간 범위 결정(기준 시간 기반)

입력 baseTime을 “월요일”로 가정하고, AI 서버가 내부적으로 직전 7일(1주) 데이터를 조회 범위로 산정

예: baseTime=2026-01-12T00:20:00+09:00 → 2026-01-05~2026-01-11 데이터 기반 생성

- 내부 누적 데이터 활용

레포트 원천 데이터는 별도 입력으로 받지 않음

AI 서버는 과거에 수집된 /ai/v1/personalizations/ingest 기반 데이터를 포함해
개인화 파라미터/플래너 결과/수정 패턴 등 내부 저장소(AI DB)의 누적 데이터를 조회하여 레포트 생성

- 레포트 생성(LLM 기반 요약/해석)
  - 주간 성과/패턴/개선 포인트를 자연어로 정리
  - Backend가 챗봇 UI에서 바로 보여줄 수 있도록 MARKDOWN에 맞춘 텍스트 생성
  - content는 DB 제약에 맞춰 최대 3000자(VARCHAR(3000)) 이내로 생성

- 식별자 및 전달 시각 보장
  - reportId(BIGINT)를 그대로 반환해 Backend 저장 키로 사용 가능
  - sendAt(ISO 8601)를 포함하여 “언제 생성/발송된 레포트인지”를 Backend가 기록할 수 있게 함

- 챗봇 대화 시작점(seed) 생성 지원
  - 응답 content는 Backend가 그대로 챗봇 대화의 첫 메시지로 저장하기 적합한 형태
  - 사용자는 이후 챗봇 화면에서 해당 레포트를 읽고 후속 질문 가능

#### 입력 데이터 (Backend → AI API) 

- reportId (BIGINT): 레포트 식별자(백엔드 발급)
- userId (BIGINT): 대상 사용자 ID
- baseTime (ISO 8601): 기준 시각(월요일 가정, 직전 1주 조회 기준)

#### 출력 데이터 (AI API → Backend)

- 공통
  - success: 작업 성공 여부
  - processTime: 서버 처리 시간(초)
- 레포트 결과
  - reportId (BIGINT)
  - content (VARCHAR(3000))
  - sendAt (ISO 8601)

#### 데이터 흐름

1. (정기 트리거) 매주 월요일 00:20, Backend 스케줄러가 주간 레포트 생성을 트리거

2. Backend → AI API Server: POST /ai/v2/reports/weekly 호출 (baseTime, reportId, userId)

3. AI API 내부 처리
  - baseTime 기준으로 직전 1주 범위 산정
  - AI DB에서 해당 사용자의 누적 데이터(개인화/이력/성과)를 조회
  - LLM 기반으로 주간 레포트 content 생성(3000자 제한 준수) (형태는 MARKDOWN 고정)
  - sendAt 생성

4. AI API → Backend: reportId, content, sendAt 반환

5. Backend 저장
  - 레포트를 챗봇 대화 시작점(seed) 으로 Conversation Store에 저장
  - 추후 사용자가 챗봇 화면에서 레포트를 열람하며 질문 가능

6. Frontend
  - 사용자는 챗봇 화면에서 “이번 주 레포트”를 첫 메시지로 확인하고, 후속 대화 진행



### 4) 
### **↑** [목차로 돌아가기](#목차)





# IV. API 호출 및 응답 예시

## IV-1. 엔드포인트 : POST /ai/v1/planners

### 1) Planners Request Body:
### **↑** [목차로 돌아가기](#목차)

```json
{
  "userId": "integer",            // Users.User_id
  "focusTimeZone": "string",      // "MORNING" | "AFTERNOON" | "EVENING" | "NIGHT"
  "dayEndTime": "string",         // "HH:MM" (예: "23:00")
  "startArrange": "string",       // "HH:MM" (배치하기 버튼 누른 시간, 예: "18:30")

  "tasks": [
    {
      "taskId": "integer",        // Schedule.Task_id
      "dayPlanId": "integer",     // Schedule.dayPlanId

      "title": "string",          // 작업 제목 (응답에는 반환하지 않음)
      "type": "string",           // "FIXED" | "FLEX"

      "startAt": "string",        // "HH:MM" | null
                                  // FIXED면 필수, FLEX면 null
      "endAt": "string",          // "HH:MM" | null
                                  // FIXED면 필수, FLEX면 null

      "estimatedTimeRange": "string", // (주로 FLEX에서 사용) 아래 Enum 중 1개 또는 null
                                      // "MINUTE_UNDER_30" | "MINUTE_30_TO_60" |
                                      // "HOUR_1_TO_2" | "HOUR_2_TO_4" | "HOUR_OVER_4"
      "focusLevel": "integer",        // (주로 FLEX에서 사용) 1~10 또는 null
      "isUrgent": "boolean"           // (주로 FLEX에서 사용) true/false 또는 null
    }
  ]
}
```

### 2) Planners Request 예시: 
### **↑** [목차로 돌아가기](#목차)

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

### 3) Planners Response Body (200 OK):
### **↑** [목차로 돌아가기](#목차)

```json
{
  "success": "boolean",        // 작업 성공 여부
  "processTime": "number",     // 서버 처리 시간(초)

  "results": [
    {
      "userId": "integer",           // Users.User_id
      "taskId": "integer",           // Schedule.Task_id
      "dayPlanId": "integer",        // Schedule.dayPlanId

      "type": "string",              // "FIXED" | "FLEX"
      "assignedBy": "string",        // FIXED면 "USER", FLEX면 "AI"

      "assignmentStatus": "string",  // "NOT_ASSIGNED" | "ASSIGNED" | "EXCLUDED"

      "startAt": "string",           // "HH:MM" | null
                                     // assignmentStatus=ASSIGNED면 필수
      "endAt": "string"              // "HH:MM" | null
                                     // assignmentStatus=ASSIGNED면 필수
    }
  ]
}

```

### 4) Planners Response (200 OK) 예시: 
### **↑** [목차로 돌아가기](#목차)

- type=FIXED → assignedBy=USER + assignmentStatus=ASSIGNED(고정시간 유지)
- type=FLEX → AI가 시간 배치 → ASSIGNED
- type=FLEX → 남은 시간/제약으로 제외 → EXCLUDED (시간 null)
```json
{
  "success": true,
  "processTime": 1.37,
  "results": [
    {
      "userId": 123456789,
      "taskId": 1,
      "dayPlanId": 101,
      "type": "FIXED",
      "assignedBy": "USER",
      "assignmentStatus": "ASSIGNED",
      "startAt": "19:00",
      "endAt": "20:00"
    },
    {
      "userId": 123456789,
      "taskId": 2,
      "dayPlanId": 101,
      "type": "FLEX",
      "assignedBy": "AI",
      "assignmentStatus": "ASSIGNED",
      "startAt": "21:15",
      "endAt": "22:45"
    },
    {
      "userId": 123456789,
      "taskId": 3,
      "dayPlanId": 101,
      "type": "FLEX",
      "assignedBy": "AI",
      "assignmentStatus": "EXCLUDED",
      "startAt": null,
      "endAt": null
    },
    {
      "userId": 123456789,
      "taskId": 4,
      "dayPlanId": 101,
      "type": "FIXED",
      "assignedBy": "USER",
      "assignmentStatus": "ASSIGNED",
      "startAt": "20:30",
      "endAt": "21:10"
    }
  ]
}

```

### 5) Planners Response (400 Bad Request): 
### **↑** [목차로 돌아가기](#목차)

- 요청 형식 오류, 필수값 누락 등
```json
{
  "success": false,
  "processTime": 0.02,
  "errorCode": "PLANNER_BAD_REQUEST",
  "message": "요청 형식이 올바르지 않습니다.",
  "details": [
    {
      "field": "tasks",
      "reason": "작업 목록이 비어있습니다."
    }
  ],
  "traceId": "3f2a9c8d-7a8d-4b6a-9c3e-2e6a8a0d9c10"
}
```
### 6) Planners Response (422 Unprocessable Entity)
### **↑** [목차로 돌아가기](#목차)

- 스키마 검증 실패: HH:MM 포맷 등
```json
{
  "success": false,
  "processTime": 0.01,
  "errorCode": "PLANNER_VALIDATION_ERROR",
  "message": "입력 값 검증에 실패했습니다.",
  "details": [
    {
      "field": "dayEndTime",
      "reason": "시간 형식은 HH:MM 이어야 합니다.",
      "received": "23-00"
    },
    {
      "field": "tasks[0].type",
      "reason": "허용 값은 FIXED 또는 FLEX 입니다.",
      "received": "FLOAT"
    }
  ],
  "traceId": "c1b6d2d0-9b0f-4d0f-8a2d-8b99e56c0a2e"
}
```

### 7) Planners Response (409 Conflict) 
### **↑** [목차로 돌아가기](#목차)

- 요청 자체는 맞지만 상태가 충돌: dayPlanId 혼합 등
```json
{
  "success": false,
  "processTime": 0.02,
  "errorCode": "PLANNER_CONFLICT",
  "message": "요청 데이터가 서로 충돌합니다.",
  "details": [
    {
      "field": "tasks[].dayPlanId",
      "reason": "요청 내 dayPlanId는 모두 동일해야 합니다.",
      "received": [101, 102]
    }
  ],
  "traceId": "f9b0b2e1-0c6c-47c5-9f7a-35f1f9b0a94b"
}
```

### 8) Planners Response (500 Internal Server Error) 
### **↑** [목차로 돌아가기](#목차)

- 서버 내부 오류
```json
{
  "success": false,
  "processTime": 0.15,
  "errorCode": "PLANNER_INTERNAL_SERVER_ERROR",
  "message": "서버 처리 중 오류가 발생했습니다.",
  "details": [],
  "traceId": "b0c0b7a0-22a3-4f01-9f86-2ef35c2f6f0a"
}
```

### 9) Planners Response (503 Service Unavailable) 
### **↑** [목차로 돌아가기](#목차)

- AI 엔진 장애/타임아웃
```json
{
  "success": false,
  "processTime": 3.00,
  "errorCode": "PLANNER_SERVICE_UNAVAILABLE",
  "message": "현재 배치 서비스를 사용할 수 없습니다. 잠시 후 다시 시도해주세요.",
  "details": [
    {
      "reason": "AI engine timeout"
    }
  ],
  "traceId": "7c62b0c6-6f4d-4b1e-b5b8-1c3f2d6e7a10"
}
```

## IV-2. 엔드포인트 : POST /ai/v1/personalizations/ingest

### 1) Personalizations Request Body:
### **↑** [목차로 돌아가기](#목차)
```python
{
  "user": {
    "userId": "integer",           // Users.User_id
    "gender": "string",            // "MALE" | "FEMALE" | "OTHER"
    "age": "integer",              // 백엔드 가공 정수 (예: 26)
    "focusTimeZone": "string",     // "MORNING" | "AFTERNOON" | "EVENING" | "NIGHT"
    "dayEndTime": "string"         // "HH:MM" (예: "23:00")
  },

  "schedules": [
    {
      "taskId": "integer",              // Schedule.Task_id
      "dayPlanId": "integer",           // Schedule.dayPlanId

      "title": "string",                // 작업 제목(개인화 학습에 사용)
      "status": "string",               // "TODO" | "DONE"
      "type": "string",                 // "FIXED" | "FLEX"

      "assignedBy": "string",           // "USER" | "AI"
      "assignmentStatus": "string",     // "NOT_ASSIGNED" | "ASSIGNED" | "EXCLUDED"

      "startAt": "string",              // "HH:MM" | null (ASSIGNED면 필수)
      "endAt": "string",                // "HH:MM" | null (ASSIGNED면 필수)

      "estimatedTimeRange": "string",   // Enum 또는 null
                                       // "MINUTE_UNDER_30" | "MINUTE_30_TO_60" |
                                       // "HOUR_1_TO_2" | "HOUR_2_TO_4" | "HOUR_OVER_4"
      "focusLevel": "integer",          // 1~10 또는 null
      "isUrgent": "boolean"             // true/false 또는 null
    }
  ],

  "scheduleHistories": [
    {
      "scheduleId": "integer",          // ScheduleHistory.scheduleId (= Schedule.taskId)
      "eventType": "string",            // "ASSIGN_TIME" | "MOVE_TIME" | "CHANGE_DURATION"

      "prevStartAt": "string",          // "HH:MM" | null (ASSIGN_TIME은 null 가능)
      "prevEndAt": "string",            // "HH:MM" | null (ASSIGN_TIME은 null 가능)

      "newStartAt": "string",           // "HH:MM" (필수)
      "newEndAt": "string",             // "HH:MM" (필수)

      "createdAt": "string"             // DATETIME(6) (예: "2026-01-10T21:40:15.123456")
                                       // 한 작업에서 여러 이벤트 발생 시, 정렬 기준으로 사용
    }
  ]
}

```

### 2) Personalizations Request 예시: 
### **↑** [목차로 돌아가기](#목차)
```python
{
  "user": {
    "userId": 123456789,
    "gender": "MALE",
    "age": 26,
    "focusTimeZone": "EVENING",
    "dayEndTime": "23:00"
  },
  "schedules": [
    {
      "taskId": 1,
      "dayPlanId": 101,
      "title": "팀 주간회의",
      "status": "DONE",
      "type": "FIXED",
      "assignedBy": "USER",
      "assignmentStatus": "ASSIGNED",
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
      "status": "DONE",
      "type": "FLEX",
      "assignedBy": "AI",
      "assignmentStatus": "ASSIGNED",
      "startAt": "21:15",
      "endAt": "22:45",
      "estimatedTimeRange": "HOUR_1_TO_2",
      "focusLevel": 8,
      "isUrgent": true
    },
    {
      "taskId": 3,
      "dayPlanId": 101,
      "title": "운동",
      "status": "TODO",
      "type": "FLEX",
      "assignedBy": "AI",
      "assignmentStatus": "EXCLUDED",
      "startAt": null,
      "endAt": null,
      "estimatedTimeRange": "MINUTE_30_TO_60",
      "focusLevel": 5,
      "isUrgent": false
    },
    {
      "taskId": 4,
      "dayPlanId": 101,
      "title": "독서",
      "status": "TODO",
      "type": "FLEX",
      "assignedBy": "AI",
      "assignmentStatus": "NOT_ASSIGNED",
      "startAt": null,
      "endAt": null,
      "estimatedTimeRange": "HOUR_1_TO_2",
      "focusLevel": 6,
      "isUrgent": false
    }
  ],
  "scheduleHistories": [
    {
      "scheduleId": 2,
      "eventType": "ASSIGN_TIME",
      "prevStartAt": null,
      "prevEndAt": null,
      "newStartAt": "21:15",
      "newEndAt": "22:45",
      "createdAt": "2026-01-10T19:05:10.123456"
    },
    {
      "scheduleId": 2,
      "eventType": "MOVE_TIME",
      "prevStartAt": "20:30",
      "prevEndAt": "22:00",
      "newStartAt": "21:15",
      "newEndAt": "22:45",
      "createdAt": "2026-01-10T19:10:40.456789"
    },
    {
      "scheduleId": 2,
      "eventType": "CHANGE_DURATION",
      "prevStartAt": "21:15",
      "prevEndAt": "22:15",
      "newStartAt": "21:15",
      "newEndAt": "22:45",
      "createdAt": "2026-01-10T19:18:05.987654"
    }
  ]
}

```

### 3) Personalizations Response Body (200 OK):
### **↑** [목차로 돌아가기](#목차)
```python
{
  "success": "boolean",      // 저장 성공 여부
  "processTime": "number",   // 서버 처리 시간(초)
  "message": "string"        // 결과 메시지(예: "저장 성공")
}

```

### 4) Personalizations Response (200 OK) 예시: 
### **↑** [목차로 돌아가기](#목차)
```python
{
  "success": true,
  "processTime": 0.84,
  "message": "저장 성공"
}

```

### 5) Personalizations Response (400 Bad Request): 
### **↑** [목차로 돌아가기](#목차)
- 필수 필드 누락/구조 오류
```python
{
  "success": false,
  "processTime": 0.02,
  "errorCode": "PERSONALIZATION_INGEST_BAD_REQUEST",
  "message": "요청 형식이 올바르지 않습니다.",
  "details": [
    {
      "field": "user",
      "reason": "필수 객체가 누락되었습니다.",
      "received": null
    }
  ],
  "traceId": "2b1e0f2a-6c2a-4a9b-8d5a-6d4b2c1a9f10"
}

```

### 6) Personalizations Response (409 Conflict)
### **↑** [목차로 돌아가기](#목차)
- 데이터 충돌/정책 위반: scheduleId 매핑 불일치 등
```python
{
  "success": false,
  "processTime": 0.03,
  "errorCode": "PERSONALIZATION_INGEST_CONFLICT",
  "message": "요청 데이터가 서로 충돌합니다.",
  "details": [
    {
      "field": "scheduleHistories[2].scheduleId",
      "reason": "scheduleId는 schedules[].taskId 중 하나와 일치해야 합니다.",
      "received": 999
    }
  ],
  "traceId": "b83a3f2c-2d1e-4a1c-9db1-1b2c3d4e5f60"
}


```

### 7) Personalizations Response (422 Unprocessable Entity) 
### **↑** [목차로 돌아가기](#목차)
- 값 검증 실패: HH:MM / createdAt 포맷 등
```python
{
  "success": false,
  "processTime": 0.01,
  "errorCode": "PERSONALIZATION_INGEST_VALIDATION_ERROR",
  "message": "입력 값 검증에 실패했습니다.",
  "details": [
    {
      "field": "schedules[1].startAt",
      "reason": "시간 형식은 HH:MM 이어야 합니다.",
      "received": "9:3"
    },
    {
      "field": "scheduleHistories[0].createdAt",
      "reason": "DATETIME(6) 형식(ISO 8601, 마이크로초 포함)이어야 합니다.",
      "received": "2026/01/10 19:05:10"
    }
  ],
  "traceId": "7d0c4d1a-9b55-4df8-9a2c-6a4f8f5d9c31"
}

```

### 8) Personalizations Response (500 Internal Server Error) 
### **↑** [목차로 돌아가기](#목차)
- 개인화 파라미터 생성/저장 중 내부 오류
```python
{
  "success": false,
  "processTime": 0.20,
  "errorCode": "PERSONALIZATION_INGEST_INTERNAL_SERVER_ERROR",
  "message": "서버 처리 중 오류가 발생했습니다.",
  "details": [],
  "traceId": "0c1a2b3c-4d5e-6f70-8a9b-1c2d3e4f5a6b"
}

```

### 9) Personalizations Response (503 Service Unavailable) 
### **↑** [목차로 돌아가기](#목차)
- AI DB/개인화 엔진 장애, 타임아웃 등
```python
{
  "success": false,
  "processTime": 3.00,
  "errorCode": "PERSONALIZATION_INGEST_SERVICE_UNAVAILABLE",
  "message": "현재 개인화 저장 서비스를 사용할 수 없습니다. 잠시 후 다시 시도해주세요.",
  "details": [
    {
      "field": "dependency",
      "reason": "AI DB timeout"
    }
  ],
  "traceId": "9f7a6b5c-4d3e-2c1b-0a9b-8c7d6e5f4a32"
}

```

## IV-3. 엔드포인트 : POST /ai/v2/reports/weekly

### 1) Reports Request Body:
### **↑** [목차로 돌아가기](#목차)
```python
{
  "reportId": "integer",          // BIGINT
  "userId": "integer",            // BIGINT
  "baseTime": "string",           // ISO 8601 (월요일 기준 시각)
}
```

### 2) Reports Request 예시: 
### **↑** [목차로 돌아가기](#목차)
```python
{
  "reportId": 9000000000001234,
  "userId": 123456789,
  "baseTime": "2026-01-12T00:20:00+09:00",
}
```

### 3) Reports Response Body (200 OK):
### **↑** [목차로 돌아가기](#목차)
```python
{
  "success": "boolean",
  "processTime": "number",      // 서버 처리 시간(초)

  "reportId": "integer",        // BIGINT
  "content": "string",          // VARCHAR(3000)
  "sendAt": "string",           // ISO 8601
}

```

### 4) Reports Response (200 OK) 예시: 
### **↑** [목차로 돌아가기](#목차)
```python
{
  "success": true,
  "processTime": 2.41,
  "reportId": 9000000000001234,
  "content": "# 1월 1주차 주간 리포트\n\n## 이번 주 요약\n- 완료한 작업: 12개 / 미완료: 5개\n- 가장 몰입이 잘 된 시간대: 저녁(19:00~22:00)\n- 시간 이동(MOVE_TIME): 3회, 길이 변경(CHANGE_DURATION): 2회\n\n## 패턴/인사이트\n- 'FLEX 과제/공부'류는 21시 이후에 배치했을 때 완료율이 높았습니다.\n- 반대로 '운동'은 EXCLUDED가 자주 발생했으니, 주중엔 30~60분으로 줄이거나 주말로 이동하는 편이 안정적입니다.\n\n## 다음 주 제안\n- 평일 저녁 21:00~23:00 구간을 ‘집중 블록’으로 고정해 FLEX 작업을 우선 배치해보세요.\n- 운동은 2회만 목표로 두고, 남는 날에 보너스로 추가하는 방식이 지속 가능해요.",
  "sendAt": "2026-01-12T00:20:02.351000+09:00",
}

```

### 5) Reports Response (400 Bad Request): 
### **↑** [목차로 돌아가기](#목차)
- 필수 필드 누락 / JSON 구조 오류

```python
{
  "success": false,
  "processTime": 0.01,
  "errorCode": "WEEKLY_REPORT_BAD_REQUEST",
  "message": "요청 형식이 올바르지 않습니다.",
  "details": [
    {
      "field": "reportId",
      "reason": "필수 필드가 누락되었습니다.",
      "received": null
    }
  ],
  "traceId": "7c1d0a7e-6ef8-4c4c-9df7-6b1fce8b1f42"
}

```
### 6) Reports Response (404 Not Found) 
### **↑** [목차로 돌아가기](#목차)
- 내부 조회 데이터 없음: 해당 주간/사용자 데이터 미존재

```python
{
  "success": false,
  "processTime": 0.08,
  "errorCode": "WEEKLY_REPORT_DATA_NOT_FOUND",
  "message": "주간 레포트 생성을 위한 데이터가 존재하지 않습니다.",
  "details": [
    {
      "field": "userId",
      "reason": "해당 userId의 직전 1주 데이터가 AI DB에 없습니다.",
      "received": 123456789
    }
  ],
  "traceId": "f3a1a4b2-0b2e-4b6f-9e1c-8b9f2e4c1a10"
}

```

### 7) Reports Response (409 Conflict)
### **↑** [목차로 돌아가기](#목차)
- 중복 생성/아이템포턴시 충돌: 동일 reportId가 이미 생성됨
- 
```python
{
  "success": false,
  "processTime": 0.03,
  "errorCode": "WEEKLY_REPORT_CONFLICT",
  "message": "동일한 reportId로 이미 레포트가 생성되어 있습니다.",
  "details": [
    {
      "field": "reportId",
      "reason": "reportId가 이미 존재합니다(재시도는 기존 결과를 조회하도록 처리하거나, 새 reportId를 발급하세요).",
      "received": 9000000000001234
    }
  ],
  "traceId": "3d7c7c3a-2f2b-4a57-9e08-4a0d9a2d3c9f"
}

```

### 8) Reports Response (422 Unprocessable Entity)
### **↑** [목차로 돌아가기](#목차)
- 값 검증 실패: baseTime 포맷/월요일 조건, BIGINT 범위 등

```python
{
  "success": false,
  "processTime": 0.02,
  "errorCode": "WEEKLY_REPORT_VALIDATION_ERROR",
  "message": "입력 값 검증에 실패했습니다.",
  "details": [
    {
      "field": "baseTime",
      "reason": "ISO 8601 datetime 형식이어야 합니다.",
      "received": "2026/01/12 00:20"
    },
    {
      "field": "baseTime",
      "reason": "baseTime은 월요일이어야 합니다.",
      "received": "2026-01-13T00:20:00+09:00"
    },
    {
      "field": "reportId",
      "reason": "BIGINT 범위를 벗어났습니다.",
      "received": 99999999999999999999
    }
  ],
  "traceId": "1f6de3b6-3b2e-4cc3-80bf-5c39ce6e24b1"
}

```

### 9) Reports Response (500 Internal Server Error) 
### **↑** [목차로 돌아가기](#목차)
- LLM/생성 로직 오류

```python
{
  "success": false,
  "processTime": 0.25,
  "errorCode": "WEEKLY_REPORT_INTERNAL_SERVER_ERROR",
  "message": "서버 처리 중 오류가 발생했습니다.",
  "details": [],
  "traceId": "b9b4d0d1-2b3a-4e19-9d1f-4b7b0d1a9c2e"
}

```

### 10) Reports Response (503 Service Unavailable) 
### **↑** [목차로 돌아가기](#목차)
- AI DB/LLM 의존성 장애 또는 타임아웃

```python
{
  "success": false,
  "processTime": 3.00,
  "errorCode": "WEEKLY_REPORT_SERVICE_UNAVAILABLE",
  "message": "현재 주간 레포트 생성 서비스를 사용할 수 없습니다. 잠시 후 다시 시도해주세요.",
  "details": [
    {
      "field": "dependency",
      "reason": "AI DB timeout"
    }
  ],
  "traceId": "8a7f6e5d-4c3b-2a19-0f8e-7d6c5b4a3f21"
}

```

## IV-4. 엔드포인트 : 

### 1) Request Body:
### **↑** [목차로 돌아가기](#목차)
```python
```

### 2) Request 예시: 
### **↑** [목차로 돌아가기](#목차)
```python
```

### 3) Response Body (200 OK):
### **↑** [목차로 돌아가기](#목차)
```python
```

### 4) Response (200 OK) 예시: 
### **↑** [목차로 돌아가기](#목차)
```python
```

### 5) Response (400 Bad Request): 
### **↑** [목차로 돌아가기](#목차)
```python
```
### 6) Response (409 Conflict) 
### **↑** [목차로 돌아가기](#목차)
```python
```

### 7) Response (422 Unprocessable Entity)
### **↑** [목차로 돌아가기](#목차)
```python
```

### 8) Response (500 Internal Server Error) 
### **↑** [목차로 돌아가기](#목차)
```python
```

### 9) Response (503 Service Unavailable) 
### **↑** [목차로 돌아가기](#목차)
```python
```





## IV-5. API별 Status Code 리스트

### 1) FUNCTION_NAME 리스트
### **↑** [목차로 돌아가기](#목차)

| Request Method | URL | FUNCTION_NAME |
| -- | -- | -- |
| POST | /ai/v1/planners | PLANNER_GENERATE |
| POST | /ai/v1/personalizations/ingest | PERSONALIZATION_INGEST |
| POST | /ai/v2/reports/weekly | WEEKLY_REPORT |


### 2) PLANNER_GENERATE의 Status Code
### **↑** [목차로 돌아가기](#목차)

| Status Code | Message                                | Description                                         |
| ----------- | -------------------------------------- | --------------------------------------------------- |
| 200         | PLANNER_GENERATE_SUCCESS               | 요청 성공 (배치 결과 생성 및 응답 반환)                            |
| 400         | PLANNER_GENERATE_BAD_REQUEST           | 잘못된 요청 형식(필수 필드 누락, JSON 구조 오류 등)                   |
| 422         | PLANNER_GENERATE_VALIDATION_ERROR      | 입력 값 검증 실패(HH:MM 형식 오류, enum 값 오류, 타입별 필드 조건 불일치 등) |
| 409         | PLANNER_GENERATE_CONFLICT              | 요청 데이터 충돌(예: tasks 내 dayPlanId 혼합 등, 정책 위반)         |
| 500         | PLANNER_GENERATE_INTERNAL_SERVER_ERROR | 서버 처리 중 오류 발생                                       |
| 503         | PLANNER_GENERATE_SERVICE_UNAVAILABLE   | AI 엔진 장애/타임아웃 등으로 서비스 이용 불가                         |


### 3) PERSONALIZATION_INGEST의 Status Code
### **↑** [목차로 돌아가기](#목차)
| Status Code | Message                                      | Description                                            |
| ----------- | -------------------------------------------- | ------------------------------------------------------ |
| 200         | PERSONALIZATION_INGEST_SUCCESS               | 개인화 파라미터 생성 및 AI DB 저장 성공                              |
| 400         | PERSONALIZATION_INGEST_BAD_REQUEST           | 잘못된 요청 형식(필수 필드 누락, JSON 구조 오류 등)                      |
| 422         | PERSONALIZATION_INGEST_VALIDATION_ERROR      | 입력 값 검증 실패(HH:MM 형식 오류, enum 값 오류, createdAt 포맷 오류 등)  |
| 409         | PERSONALIZATION_INGEST_CONFLICT              | 데이터 충돌/정책 위반(예: scheduleId가 schedules[].taskId와 불일치 등) |
| 500         | PERSONALIZATION_INGEST_INTERNAL_SERVER_ERROR | 개인화 파라미터 생성/저장 중 서버 내부 오류                              |
| 503         | PERSONALIZATION_INGEST_SERVICE_UNAVAILABLE   | AI DB/개인화 엔진 장애 또는 타임아웃으로 서비스 이용 불가                    |

### 4) WEEKLY_REPORT의 Status Code
### **↑** [목차로 돌아가기](#목차)
| Status Code | Message                             | Description                                                    |
| ----------- | ----------------------------------- | -------------------------------------------------------------- |
| 200         | WEEKLY_REPORT_SUCCESS               | 주간 레포트 생성 및 백엔드 전달 성공                                          |
| 400         | WEEKLY_REPORT_BAD_REQUEST           | 잘못된 요청 형식(필수 필드 누락, JSON 구조 오류 등)                              |
| 422         | WEEKLY_REPORT_VALIDATION_ERROR      | 입력 값 검증 실패(ISO 8601 포맷 오류, BIGINT 범위 오류, baseTime 월요일 조건 위반 등) |
| 404         | WEEKLY_REPORT_DATA_NOT_FOUND        | 레포트 생성에 필요한 직전 1주 데이터가 AI DB에 없음                               |
| 409         | WEEKLY_REPORT_CONFLICT              | 동일 reportId로 이미 레포트가 생성됨(중복 생성/아이템포턴시 충돌)                      |
| 500         | WEEKLY_REPORT_INTERNAL_SERVER_ERROR | 레포트 생성(LLM/로직) 중 서버 내부 오류                                      |
| 503         | WEEKLY_REPORT_SERVICE_UNAVAILABLE   | AI DB/LLM 등 의존성 장애 또는 타임아웃으로 서비스 이용 불가                         |



# 부록. 서비스 관점의 필요성
### **↑** [목차로 돌아가기](#목차)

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