## 최종 수정일 : 2026년 1월 17일   
> 수정 이력
> - 26.01.17 주간 레포트 작성과 챗봇 파이프라인 작성

## 작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)
---

<img width="600" height="800" alt="스크린샷 2026-01-18 193254" src="https://github.com/user-attachments/assets/c2febf33-f1df-42b5-a2d3-cd70d5dbd4f6" />    
---
<img width="600" height="704" alt="스크린샷 2026-01-18 193308" src="https://github.com/user-attachments/assets/fe3209bb-9587-491e-9501-b1ab613f0f46" />



# 목차
> I. AI 플래너 생성  
>  
> II. 개인화 AI  
>  
> III. 주간 레포트 작성과 챗봇  
> &nbsp;&nbsp;&nbsp;&nbsp;III-1. [동작 시나리오](#III-1-동작-시나리오)  
> &nbsp;&nbsp;&nbsp;&nbsp;III-2. [레포트와 챗봇 파이프라인](#III-2-레포트와-챗봇-파이프라인)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. [주간 레포트](#1-주간-레포트)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. [챗봇](#2-챗봇)  
---
# I. AI 플래너 생성


# II. 개인화 AI


# III. 주간 레포트 작성과 챗봇
### **↑** [목차로 돌아가기](#목차)
AI 서버는 사용자의 이전 주간 활동을 기반으로 레포트를 작성한다.  
이것은 챗봇 형식으로 출력되며, 사용자는 이것을 바탕으로 챗봇과 대화를 나눌 수 있다.  
이때 레포트의 내용만으로 사용자의 질문에 답변할 수 없는 경우, MCP서버의 자연어 DB 검색을 통해 추가 정보를 제공한다.

## III-1. 동작 시나리오
### **↑** [목차로 돌아가기](#목차)
<img width="800" height="505" alt="image" src="https://github.com/user-attachments/assets/00ba7aaa-af04-46fa-a745-76e9258109a6" />

### ① 레포트 출력
AI 서버는 사용자의 주간 활동을 기반으로 레포트를 작성, 백엔드의 `Reports`데이터베이스에 저장한다.  
사용자는 해당 주의 레포트에 접속할 수 있으며, 레포트는 챗봇 형식으로 출력된다.

### ② 사용자의 입력
사용자는 해당 레포트를 바탕으로 챗봇과 대화를 나눌 수 있다.  
하루 최대 10회 질문을 입력하면 `ChatBot of Weekly Report`(챗봇 LLM)에 해당 내용이 전달된다.

### ③ 챗봇의 출력
챗봇 LLM은 주간 레포트와 사용자의 질문을 기반으로 답변을 생성한다.  
이후 이것은 사용자에게 전달되어 MARKDOWN형식으로 출력된다.

### ④ 자연어 DB 조회 (MCP, 조건부)
사용자가 과거 상세한 플래너 정보 또는 앞으로의 작업의 추천 요구 등 주간 레포트를 기반으로 답변하기 어려운 질문을 입력한 경우,   
챗봇은 MCP서버의 자연어 DB 조회 함수를 이용, 과거 데이터를 조회하여 추가 정보를 제공한다.

## III-2. 레포트와 챗봇 파이프라인
### **↑** [목차로 돌아가기](#목차)
> 위의 동작 시나리오를 기반으로 파이프라인을 작성한다.

<img width="600" height="804" alt="image" src="https://github.com/user-attachments/assets/86312d0d-8e38-4cb9-acee-7a0d3da51406" />

### 1. 주간 레포트
### **↑** [목차로 돌아가기](#목차)
사용자의 최근 4주간의 활동을 바탕으로 상세한 주간 레포트(+ 4주간의 활동 요약)를 작성한다.
#### 1-1. 레포트 생성
매주 월요일 0시 20분(UTC+9)에 백엔드 서버는 AI서버의 주간 레포트 생성 서버로 레포트 생성 `POST /ai/v2/reports/weekly`을 요청한다.  
#### 1-2. 최대 4주 데이터 조회
주간 레포트 생성 서버는 `POST /ai/v2/reports/weekly`을 통해 받은 사용자아이디 `userId`를 기반으로 AI 데이터베이스의 플래너 저장소에 접근한다.  
이때 최근 4주간의 사용자의 플래너 데이터를 조회한다.  
이를 기반으로 `Gemini 3 flash`를 통해 주간 레포트가 생성된다.  
#### 1-3. 레포트 전달
생성된 레포트는 백엔드 서버로 전달되어 `Reports` 데이터베이스에 저장된다.    
#### 1-4. 레포트 출력
사용자는 해당 주의 레포트 챗봇에 접속하면 `Reports` 데이터베이스에 저장된 레포트가 출력된다.  
- 과거의 대화 내역이 있다면 함께 출력한다.  

### 2. 챗봇
### **↑** [목차로 돌아가기](#목차)
사용자는 Rest API를 통해 챗봇과 대화를 나눌 수 있다.  
응답은 SSE(Server-Sent Events)를 통해 스트리밍되어 전달된다.
#### 2-1. 사용자의 입력
사용자는 주간 레포트를 바탕으로 레포트 챗봇에 질문을 입력한다.  
#### 2-2. 사용자의 입력 전달
해당 입력 내용은 백엔드 서버를 거처 AI 서버로 전달된다.  
챗봇은 `ChatBot of Weekly Report`이며, Runpod의 GPU를 통해 구동되는 vLLM을 사용한다.  
- 이때 `POST /ai/v2/reports/{reportId}/chat/respond`을 통해 SSE 구독 키를 발급받는다.  
- 이후 `GET /ai/v2/reports/{reportId}/chat/respond/{messageId}/stream`을 통해 SSE 구독을 시작한다.  
#### 2-3. DB 조회(조건부)
만일 사용자의 질문이 주간 레포트의 내용만으로 답변하기 어려운 경우,  
마찬가지로 Runpod의 CPU에서 구동중인 MCP서버의 자연어 DB 조회 함수를 이용,  
과거 데이터를 조회하여 추가 정보를 제공한다.
- MCP서버는 챗봇과 SSE로 통신하며, 긴밀하고 빠른 통신을 위해 동일한 Runpod 서버에서 구동된다.
#### 2-4. 챗봇의 답변 생성 및 전달
위의 과정을 통해 생성된 챗봇의 답변은 SSE를 통해 백엔드로 전송, 사용자에게 전달된다.
#### 2-5. 챗봇의 답변
해당 답변은 MARKDOWN 형식으로 레포트 챗봇에 출력된다.

#### 대화 내역 상시 저장
챗봇과의 대화 내역은 상시 `Reports` 데이터베이스에 저장된다.  
또한 Redis에 실시간 저장 및 출력되어 챗봇의 세션을 유지하여 빠른 답변을 제공한다.