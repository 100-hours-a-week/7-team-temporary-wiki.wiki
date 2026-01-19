## 최종 수정일 : 2026년 1월 19일   
> 수정 이력
> - 26.01.07 LLM 정량적 평가 지표 초안 작성  
> - 26.01.12 LLM 정성적, DB 정량적 평가 지표 초안 작성  
> - 26.01.16 `Weekly Report Generator` LLM (레포트) 정량적, 정성적 평가 완료
> - 26.01.17 DB 정량적 평가 완료
> - 26.01.19 RunPod 챗봇 및 부하 테스트 결과 업데이트 / 정성적 평가 사례 분석 추가
> - 26.01.19 레포트 챗봇 정성적 평가 설계(I-3) 및 섹션(1-2-3) 추가

## 작성자 : ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white) [max.ji](https://github.com/Max-JI64/)

---

# 목차

> 제출. [측정 평가 비교표](#제출-성능-측정-비교표) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;1. LLM  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-1. `Weekly Report Generator` LLM  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-1-1. [시스템 구성 개요](#1-1-1시스템-구성-개요)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-1-2. [정량적 성능 지표 평가표](#1-1-2-정량적-성능-지표-평가표)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-1-3. [정성적 성능 지표 평가표](#1-1-3-정성적-성능-지표-평가표-루브릭-2점-만점)   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-1-4. [결론](#1-1-4-결론) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-2. [레포트 챗봇 RunPod 구동 실험](#1-2-레포트-챗봇-runpod-구동-실험)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-2-1. [시스템 구성 개요](#1-2-1-시스템-구성-개요)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-2-2. [정량적 성능 지표 평가표](#1-2-2-정량적-성능-지표-평가표)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-2-3. [정성적 성능 지표 평가표](#1-2-3-정성적-성능-지표-평가표)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-2-4. [결론](#1-2-4-결론) ※중요  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-3. [RunPod 부하 테스트](#1-3-runpod-부하-테스트)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-3-1. [시스템 구성 개요](#1-3-1-시스템-구성-개요)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-3-2. [정량적 성능 지표 평가표](#1-3-2-정량적-성능-지표-평가표)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1-3-3. [결론](#1-3-3-결론) ※중요   
> &nbsp;&nbsp;&nbsp;&nbsp;2. DB  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2-1. [DB 시스템 구성 개요](#2-1-DB-시스템-구성-개요)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2-2. [정량적 성능 지표 평가표](#2-2-정량적-성능-지표-평가표)   
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2-3. [결론](#2-3-결론) ※중요   
>
>   
> I. LLM의 구제적인 성능 지표 측정 설계  
> &nbsp;&nbsp;&nbsp;&nbsp;I-1. [LLM 정량적 평가](#i-1-llm-정량적-평가)  
> &nbsp;&nbsp;&nbsp;&nbsp;I-2. [Weekly Report Generator LLM](#i-2-weekly-report-generator-llm-정성적-평가)   
> &nbsp;&nbsp;&nbsp;&nbsp;I-3. [레포트 챗봇(Q&A) 정성적 평가](#i-3-레포트-챗봇qa-정성적-평가)   
> II. LLM의 구제적인 성능 지표 측정 설계  
> &nbsp;&nbsp;&nbsp;&nbsp;II-1. [DB의 정량적 성능 지표 측정 설계](#ii-2-db의-정량적-성능-지표-측정-설계)  



# 제출. 성능 측정 비교표
### **↑** [목차로 돌아가기](#목차)

# 1. LLM
## 1-1. `Weekly Report Generator` LLM 

### 1-1-1.시스템 구성 개요
### **↑** [목차로 돌아가기](#목차)
|구분 | Gemini API 시스템 (Managed) | Google colab 로컬 모델 호스팅 |
| -- | -- | -- | 
|사용 모델 | gemini-3-pro-preview <br> gemini-3-flash-preview <br> gemini-2.5-pro| llama3.1:8b-instruct-q8_0 <br> qwen3:14b-q8_0 <br> qwen3:30b-a3b-instruct-2507-q8_0 <br> gemma3:12b-it-q8_0 <br> gemma3:27b-it-qat <br> exaone3.5:7.8b-instruct-q8_0 <br> exaone-deep:32b-q4_K_M <br> deepseek-r1:14b-qwen-distill-q8_0 <br> deepseek-r1:32b-qwen-distill-q4_K_M |
|인프라 | Google Managed Infrastructure | NVIDIA A100 x 1 |

### 1-1-2. 정량적 성능 지표 평가표
### **↑** [목차로 돌아가기](#목차)
### **↓** [사용 지표에 대한 설명](#i-1-llm-정량적-평가)
> 동일한 20000 토큰 내외의 4주치 플래너 데이터를 가지고  
> '사용자 과거 데이터 기반 리포트 생성' 요청을 50회 반복 측정  
- 구동 환경 : Google Colab
- 단일 요청 시나리오

#### 실험 명세
- **입력 데이터**: `task_list.json` (사용자 4주치 플래너 데이터, 약 52KB)
    ```json
    [
      { "userId": 123456789, "taskId": 1, "dayPlanId": "2026.01.15", "type": "FIXED", "startAt": "08:30", "endAt": "10:00", "content": "전공 공부 - 확률론 기초 분포 복습" },
      { "userId": 123456789, "taskId": 2, "dayPlanId": "2026.01.15", "type": "FLEX", "startAt": "10:15", "endAt": "12:00", "content": "팀 프로젝트 - 주제 후보군 자료 조사" },
      ... (총 217개 태스크)
    ]
    ```
- **프롬프트**:
    - **System**:
        ```
        You are a 'Chief AI Assistant' and a top-tier data analyst.
        Your goal is to write a highly logical, fact-based, and actionable report based on the provided JSON data.
        **CRITICAL RULE**: Regardless of the language of the prompt or data, **YOU MUST GENERATE THE FINAL REPORT ENTIRELY IN KOREAN (한국어).**
        ...
        ```
    - **User**:
        ```
        Analyze the provided user planner data and generate a 'Weekly & Monthly Integrated Performance Report' in **Korean**.
        [Data]
        {context_data}
        ...
        ```

| 모델 | TTFT (첫 토큰 지연 시간, s) | TPOT (토큰당 평균 생성 시간, ms) | E2E Latency (총 응답 시간, s) | TPS (초당 토큰 생성량) | 추정 생성 토큰 수 | 성공률 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| gemini-3-pro-preview | 25.04 | 15.80 | 48.14 | 63.61 | 1462.39 | 49/50 |
| gemini-3-flash-preview | 8.65 | <span style="color:#FF0000">**9.81**</span> | 19.08 | <span style="color:#FF0000">**102.11**</span> | 1063.76 | <span style="color:#FF0000">**50/50**</span> |
| gemini-2.5-pro | 28.83 | 11.04 | 43.01 | 91.04 | 1283.08 | <span style="color:#FF0000">**50/50**</span> |
| llama3.1:8b-instruct-q8_0 | 0.28 | 15.82 | <span style="color:#FF0000">**9.1**</span> | 63.47 | 558.69 | 47/50 |
| qwen3:14b-q8_0 | 0.31 | 44.98 | 44.86 | 22.3 | 992.04 | <span style="color:#FF0000">**50/50**</span> |
| qwen3:30b-a3b-instruct-2507-q8_0 | <span style="color:#FF0000">**0.26**</span> | 22.46 | 38.02 | 44.54 | 1680.98 | <span style="color:#FF0000">**50/50**</span> |
| gemma3:12b-it-q8_0 | 10.28 | 24.19 | 29.55 | 41.44 | 798.14 | <span style="color:#FF0000">**50/50**</span> |
| gemma3:27b-it-qat | 20.67 | 29.49 | 44.7 | 33.95 | 815.27 | <span style="color:#FF0000">**50/50**</span> |
| exaone3.5:7.8b-instruct-q8_0 | 0.47 | 14.53 | 12.69 | 68.88 | 840.29 | <span style="color:#FF0000">**50/50**</span> |
| exaone-deep:32b-q4_K_M | 8.9 | 28.58 | 131.92 | 35.24 | <span style="color:#FF0000">**4250.18**</span> | <span style="color:#FF0000">**50/50**</span> |
| deepseek-r1:14b-qwen-distill-q8_0 | 0.32 | 56.46 | 41.29 | 11.68 | 536.84 | 40/50 |
| deepseek-r1:32b-qwen-distill-q4_K_M | 0.35 | 74.55 | 52.4 | 13.54 | 706.98 | <span style="color:#FF0000">**50/50**</span> |

### 1-1-3. 정성적 성능 지표 평가표 (루브릭, 2점 만점)
### **↑** [목차로 돌아가기](#목차)
### **↓** [사용 지표에 대한 설명](#i-2-weekly-report-generator-llm--정성적-평가)
| 모델 | 사실 정확성(데이터 정합) | 근거 제시(그라운딩) | 요약 품질(상단 결론) | 인사이트 유용성 | 액션 제안(Next Actions) | 우선순위/영향도 | 개인화 반영 | 균형감(긍정/개선) | 가독성/구조 | 일관성/안정감 | 총점 | Prevented Fail? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| gemini-3-pro-preview | 1.96 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 19.96 / 20 | 50/50 |
| gemini-3-flash-preview | 1.62 | 1.98 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 19.6 / 20 | 48/50 |
| gemini-2.5-pro | 1.25 | 1.96 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 19.2 / 20 | 45/50 |
| llama3.1:8b-instruct-q8_0 | 0.02	| 0.78	| 1	| 0.42	| 0.98	| 1.22	| 0.88	| 1.32	| 1.96	| 0.72 | 9.3 / 20 | 1/50 |
| qwen3:14b-q8_0 | 0.24	| 1.33	| 1.8	| 1.65	| 1.88	| 1.96	| 1.92	| 1.88	| 2	| 1.1 | 15.76 / 20 | 9/50 |
| qwen3:30b-a3b-instruct-2507-q8_0 | 0.48	|1.44	|1.9	|1.96	|1.98	|2	|2	|2	|2	|1.36| 17.12 / 20 | 17/50 |
| gemma3:12b-it-q8_0 | 0.12	| 1.04	| 1.78	| 1.62	| 1.88	| 2	| 1.86	| 2	| 2	| 0.88 | 15.18 / 20 | 4/50 |
| gemma3:27b-it-qat | 0.04|	1.08|	1.84|	1.76|	1.92|	2|	1.92|	2|	2|	1.36| 15.92 / 20 | 1/50 |
| exaone3.5:7.8b-instruct-q8_0 | 0.08 |	0.9	| 1.62	| 1.28 | 1.64 |	1.94 | 1.56 | 1.92 | 2 |	1.04 | 13.98 / 20 | 2/50 |
| exaone-deep:32b-q4_K_M | 0.36	|1.28	|1.78	|1.52	|1.92	|1.94	|1.76	|1.94	|2	|1.22 | 15.72 / 20 | 12/50 |
| deepseek-r1:14b-qwen-distill-q8_0 | 0.48	| 1	| 1.45	| 1.43	| 1.3	| 1.55	| 1.4	| 1.53	| 1.18 |	1.28 | 12.6 / 20 | 12/50 |
| deepseek-r1:32b-qwen-distill-q4_K_M | 0.36	|1.24	|1.86	|1.64	|1.8	|1.88	| 1.88	|1.86 |	1.74|	1.56 | 15.82 / 20 | 15/50 |

#### 대표 사례 분석 (Case Study)
| 구분 | **Best Case** : `gemini-3-pro-preview` | **Worst Case** : `llama3.1:8b-instruct-q8_0` |
| :--- | :--- | :--- |
| **특징** | **완벽한 데이터 정합성 및 구체적 근거 제시** | **심각한 환각(Hallucination) 및 모호한 서술** |
| **요약 품질** | "지난 4주(1월 15일 ~ 2월 11일)... **'팀 프로젝트 완수'**와 **'전공 기초 확립'**... 성공적으로 마무리" <br> -> **구체적인 기간과 핵심 과업을 명확히 식별함** | "최근 한 달 동안... 주간 공부량이 평균적으로 6시간 이상 유지되었습니다." <br> -> **데이터에 없는 모호한 수치 나열** |
| **상세 분석** | "**'확률론', '수리통계학'**... **'시스템 통합 테스트'**, **'시연 영상 편집'**... **2월 9일 '최종 결과물 제출'**" <br> -> **실제 플래너에 있는 과목명과 세부 일정을 정확하게 인용** | "**Project A**: 총 2시간", "**Project B**: 총 1시간" <br> -> **입력 데이터에 존재하지 않는 가상의 프로젝트명(Project A, B)을 생성 (환각)** |
| **액션 제안** | "오전 9시~11시 슬롯을 **'차기 학기 핵심 전공 이론 정복 시간'**으로 고정... **기술 블로그 포스팅**을 주 2회 발행" <br> -> **사용자의 다음 맥락(방학/학기 준비)을 고려한 구체적 제안** | "다음 주부터는 아침 일찍 일어날 것을 추천합니다... 건강관리와 휴식을 적절히 할 것을 추천합니다." <br> -> **누구에게나 할 수 있는 하나마나한 조언** |
| **총평** | 데이터에 기반한 **Fact-based Reporting**의 정석을 보여주며, 사용자에게 실질적인 가치를 제공함. | 분석의 기초가 되는 팩트 자체가 틀려 있어 리포트로서의 가치가 현저히 떨어짐 (신뢰 불가). |


### 1-1-4. 결론
### **↑** [목차로 돌아가기](#목차)
1. Google Gemini API외에 로컬 모델은 정량적인 TTFT, TPS 성능은 훨씬 높지만 TPOT의 성능은 낮앗고, 정성적인 성능은 레포트 생성에 매우 부적합하려 최우선으로 제외한다.  
2. 최종적으로 `gemini-3-pro-preview`가 성능이 제일 높게 나왔다. 레포트의 특성 상 사용자에게 일관성이 있고 가독성이 높아야 하므로 해당 모델이 제일 적합해 보인다.  
그러나 현재 등급 1단계 기준 RPD(하루 총 호출 가능량)이 250이나 되고, 1백만 토큰당 입력 2\$, 출력 12\$이므로 주된 생성기로 사용할 수 없다.  
3. 이것보다 호출가능량이 많고 비용이 적은 `gemini-2.5-pro`은 `gemini-3-pro-preview`랑 비교했을 때 큰 차이를 보여주진 않지만, 정성적인 평가에서 그 성능이 루브릭 결과표와는 달리 꽤 성능이 떨어진 모습을 보여주었다.  
4. 따라서 성능은 이에 꿀리지 않거나 보다 높으면서, RPD가 10K나 되는 `gemini-3-flash-preview`가 적합하다고 판단했다. (1백만 토큰당 입력 0.5\$, 출력 3\$)  


## 1-2. 레포트 챗봇 RunPod 구동 실험
### **↑** [목차로 돌아가기](#목차)

### 1-2-1. 시스템 구성 개요
### **↑** [목차로 돌아가기](#목차)
|구분 | RunPod Pods (Community Cloud) |
| -- | -- | 
|사용 모델 | google/gemma-2-9b-it <br> meta-llama/Llama-3.1-8B-Instruct <br> mistralai/Mistral-7B-Instruct-v0.3 <br> Qwen/Qwen2.5-7B-Instruct |
|인프라 | NVIDIA RTX 4090 (24GB) x 1 <br> Region : EU-RO-1 |

### 1-2-2. 정량적 성능 지표 평가표
### **↑** [목차로 돌아가기](#목차)
### **↓** [사용 지표에 대한 설명](#i-1-llm-정량적-평가)
> 동일한 20000 토큰 내외의 컨텍스트를 가지고 반복 측정 (vLLM)

#### 실험 명세
- **입력 데이터**: `Weekly Report Generator` LLM을 통해 생성한 레포트 (System Prompt Context로 주입)
    - *Simulated Cold Start*: vLLM의 KV Cache 특성상 동일한 문맥 반복 시 캐시 히트로 성능이 왜곡될 수 있어, 매 시행마다 서로 다른 레포트(Context)를 주입하여 Cold Start 환경을 시뮬레이션했습니다.
    ```markdown
    # 통합 성과 리포트

    ## 1. 핵심 요약 (Executive Summary)
    본 리포트는 2026년 1월 15일부터 2월 11일까지의 사용자 플래너 데이터를 기반으로 작성되었습니다. 지난 4주간 사용자는 **전공 심화 학습과 팀 프로젝트의 성공적인 완수**라는 두 가지 핵심 목표를 병행하며 매우 높은 밀도의 일정을 소화했습니다. 특히 프로젝트의 초기 설계부터 최종 시연 영상 제작, 결과물 제출 및 사후 분석에 이르는 전 과정을 체계적으로 관리한 점이 가장 큰 성과로 분석됩니다. 다만, 자정 전후까지 이어지는 심야 학습 패턴이 고착화되어 있어, 장기적인 효율성을 위해 수면 시간 확보 및 야간 업무 강도 조절이 향후 주요 개선 과제로 파악됩니다.

    ---

    ## 2. 최근 1주 분석 (Weekly Report)
    **분석 기간: 2026.02.05 ~ 2026.02.11**

    최근 1주일은 프로젝트의 '최종 마무리 및 결과 공유'에 집중된 시기였습니다.
    ...
    ```
- **프롬프트**:
    - **User**: "이번 달 내 학습 패턴의 가장 큰 문제점은 뭐고, 그걸 해결하려면 당장 오늘 밤부터 뭘 해야 해? 리포트 내용을 바탕으로 구체적으로 알려줘."

| 모델 | TTFT (첫 토큰 지연 시간, s) | TPOT (토큰당 평균 생성 시간, ms) | E2E Latency (총 응답 시간, s) | TPS (초당 토큰 생성량) | 추정 생성 토큰 수 | 성공률 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| google/gemma-2-9b-it | 0.83 | 22.80 | 4.67 | 43.86 | 168.2 | <span style="color:#FF0000">**50/50**</span> |
| meta-llama/Llama-3.1-8B-Instruct | 0.81 | <span style="color:#FF0000">**17.71**</span> | <span style="color:#FF0000">**3.31**</span> | <span style="color:#FF0000">**56.48**</span> | 141.4 | <span style="color:#FF0000">**50/50**</span> |
| mistralai/Mistral-7B-Instruct-v0.3 | 0.75 | 18.16 | 5.54 | 55.08 | <span style="color:#FF0000">**264.5**</span> | <span style="color:#FF0000">**50/50**</span> |
| Qwen/Qwen2.5-7B-Instruct | <span style="color:#FF0000">**0.73**</span> | 17.94 | 4.22 | 55.77 | 194.5 | <span style="color:#FF0000">**50/50**</span> |

### 1-2-3. 정성적 성능 지표 평가표
### **↑** [목차로 돌아가기](#목차)
### **↓** [사용 지표에 대한 설명](#i-3-레포트-챗봇qa-정성적-평가)
| 모델 | Context Adherence (맥락 준수) | Problem Identification (문제 규명) | Solution Concreteness (액션 구체성) |Prevented Fail? |총점 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| google/gemma-2-9b-it | 1.78 | 1.98| 1.94| 46/50 | 5.7 / 6 |
| meta-llama/Llama-3.1-8B-Instruct | **1.88** | 1.98 | **1.98** |46/50 | **5.84 / 6** |
| mistralai/Mistral-7B-Instruct-v0.3 | 0.90| 1.94| 1.53 | 20/50| 4.37 / 6 |
| Qwen/Qwen2.5-7B-Instruct | 1.78 | **2** | 1.9 | **48/50** | 5.68 / 6 |

#### 대표 사례 분석 (Case Study)
| 구분 | **Best Case** : `meta-llama/Llama-3.1-8B-Instruct` | **Worst Case** : `istralai/Mistral-7B-Instruct-v0.3` |
| :--- | :--- | :--- |
| **특징** | **완벽한 데이터 정합성 및 구체적 근거 제시** | **심각한 환각(Hallucination) 및 모호한 서술** |
| **답변 품질** | "학습 패턴의 가장 큰 문제점은 **심야 디버깅**으로... 당장 오늘 밤부터 2시간마다 10분간 산책을 하면서 수면 패턴을 조정..." <br> -> **구체적인 문제점과 사용자에의 조언을 전달** | "야간 활동을 하вали 조용하게 ¢휴식을  Thompson Riccihren  Experiencing a lack of" <br> -> **이상한 외국어 남발** |
| **총평** | 대부분의 답변에서 리포트의 핵심 문제와 액션 플랜을 정확히 파악하고 구체적인 실행 방안을 제시하는 우수한 성능. | 심각한 할루시네이션과 텍스트 깨짐 현상이 빈번하여 정보의 신뢰성과 가독성이 현저히 떨어지는 치명적 결함을 보임 |

### 1-2-4. 결론
- 답변 출력의 안정성의 측면에서는 Qwen2.5-7B-Instruct 모델이 가장 높다.
- 그러나 정량적, 정성적인 평가 지표가 가장 높은 Llama-3.1-8B-Instruct을 최종 레포트 챗봇 모델로 사용한다.

## 1-3. RunPod 부하 테스트
### **↑** [목차로 돌아가기](#목차)

### 1-3-1. 시스템 구성 개요
### **↑** [목차로 돌아가기](#목차)
|구분 | RunPod Pods (Community Cloud) |
| -- | -- | 
|사용 모델 | meta-llama/Llama-3.1-8B-Instruct |
|인프라 | NVIDIA RTX 4090 (24GB) x 1 <br> Region : EU-RO-1 |

### 1-3-2. 정량적 성능 지표 평가표
### **↑** [목차로 돌아가기](#목차)
### **↓** [사용 지표에 대한 설명](#i-1-llm-정량적-평가)

#### 실험 명세
- **목적**: 단일 GPU 환경에서의 최대 동시 접속자 수 및 성능 임계치 확인
- **실험 조건**: 동시 접속자(Concurrency)를 1명부터 50명까지 1명씩 증가시키며 측정
- **사용 프롬프트**: [1-2. 레포트 챗봇 실험](#1-2-2-정량적-성능-지표-평가표)과 동일

| 동시 접속자 수 | 평균 Latency (s) | 평균 TPS | 평균 TTFT (s) | 평균 TPOT (ms) | 실패율 | 비고 |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **2** | 2.42 | 54.34 | 0.81 | 18.41 | 0.0 | Baseline |
| **10** | 3.41|	51.31 |	0.93	| 19.49| 0.0 | 안정적 |
| **20** | 4.00 |	47.29|	0.72 |	21.17| 0.0 | 안정적 |
| **30** | 4.08	|42.36|	0.74|	23.64|	0.0 | 성능 유지 |
| **40** | 4.42	|39.61	|0.76	|25.3	|0.0 | 성능 하락 시작 |
| **48** | **8.50** | **31.27** |	**1.29** |	**32.62**	|0.0 | 급격한 병목현상, 수 분 대기 |

### 1-3-3. 결론
- 동시접속자가 30명대까지는 처음과 비슷한 속도로 답변 생성이 되었다.
- 40명대부터 성능이  지속적으로 하락하기 시작했다.
- 이후 48명대에 평균 Latency와 TTFT, TPOT가 급격히 상승하였다. 또한 평균 TPS도 급락하였다. 마지막 48명째의 답변이 생성되기까지 2 ~ 3분 정도 대기하였다.
- 따라서 평상시 동시 접속자는 30명대로 유지하는 것이 적합해보인다.

# 2. DB
## 2-1. DB 시스템 구성 개요
### **↑** [목차로 돌아가기](#목차)

| 구분 | 일체형 아키텍처 (Integrated SaaS) | 분리형 아키텍처 (Separated/Hybrid SaaS) |
| :--- | :--- | :--- |
| **대상 서비스** | **1. Supabase (PostgreSQL)** <br> **2. TiDB Cloud (MySQL-compatible)** | **3. Supabase + Pinecone** <br> **4. Supabase + Upstash Vector** |
| **사용 DB (관계형)** | **Managed SQL** <br> • Supabase: PostgreSQL 기반 <br> (Region : ap-northeast-2 Seoul) <br> • TiDB: 분산형 MySQL 기반 <br> (Region : ap-northeast-1 Tokyo) | **Managed PostgreSQL (Supabase)** <br> • 메타데이터 및 원본 데이터 저장소 역할 <br> • 벡터 DB 결과와 매핑되는 PK 관리 |
| **벡터 저장/검색** | **내장형 벡터 엔진 (HNSW)** <br> • pgvector (Postgres Extension) <br> • TiDB Vector (Native Vector Support) | **전용 벡터 DB (Serverless, Region : us-east-1)** <br> • Pinecone: 전용 인덱싱 최적화 엔진 <br> • Upstash: HTTP 기반 초저지연 메모리 엔진 |
| **조회 흐름(대표 패턴)** | **단일 쿼리 일괄 처리 (Atomic)** <br> 1. DB 내부에서 벡터 유사도 검색 <br> 2. 동일 엔진 내 메타데이터 즉시 조인 <br> 3. 최종 결과물 반환 (1-RTT) | **다단계 파이프라인 (Multi-hop)** <br> 1. VectorDB에서 유사도 검색 후 ID 반환 <br> 2. 반환된 ID로 SQL DB에서 상세 Row 조회 <br> 3. 앱 레벨에서 데이터 병합 (2-RTT) |
| **운영/확장 포인트** | • **장점:** 단일 DB 운영으로 데이터 정합성 완벽 보장, 네트워크 오버헤드 최소화 <br> • **주의:** 벡터 연산 부하가 SQL 트랜잭션 자원(CPU/Mem)을 공유하므로 대규모 시 튜닝 필수 | • **장점:** 벡터 연산 워크로드와 SQL 워크로드를 독립적으로 스케일링 가능 <br> • **주의:** 시스템 복잡도 증가, 두 DB 간 데이터 동기화 관리 필요, 네트워크 지연 누적 |
| 비고 | 일체형 엔진 간의 자존심 대결 | 전용 벡터 DB 간의 성능 차이(디스크 기반 인덱싱 vs 메모리 기반 인덱싱) |

## 2-2. 정량적 성능 지표 평가표
### **↑** [목차로 돌아가기](#목차)
### **↓** [사용 지표에 대한 설명](#ii-db의-정량적-성능-지표-측정-설계)
> 사용된 데이터는 [Weekly Report Generator LLM](#1-1-weekly-report-generator-llm)의 그것과 동일하다.

| 지표 (Metric) | [일체형 A] Supabase (pgvector) | [일체형 B] TiDB Vector (MySQL) | [분리형 C] Supabase + Pinecone | [분리형 D] Supabase + Upstash |
| :--- | :---: | :---: | :---: | :---: |
| **End-to-End P50 <br> (총 소요시간, ms)** |37.80 | 56.37 | 235.99 | 216.28 |
| **End-to-End P95 (ms)** |44.61 | 62.18 | 248.46 | 224.12 |
| **End-to-End P99 (ms)** |51.31 | 65.78 | 299.78 | 234.73 |
| **Search-Only <br>(벡터 인덱스 연산 시간, $T_{search}$)** | 8.96 | 44.23 | 217.92 | 196.38 |
| **Data Retrieval <br>(벡터 검색 조인 시간, $T_{retrieval}$)** |3.84 | 11.06 | 20.56 | 21.03 
| **Network RTT <br>(물리적 통신 시간, ms)** | 9.29(1-RTT) | 42.87(1-RTT) | 220.57(2-RTT) | 201.96(2-RTT) |
| **Pure Engine Time (순수 연산 시간, ms)**|	28.51	|13.50	|15.42	|14.32|
| **Recall@10 <br>(재현율, $0\sim1$)** |1.0000 | 0.9980 | 0.9762 | 1.0000 |
| **Max QPS** | (초당 |최대 검색 |쿼리 수| Queries/sec)|
| **Integrated Load Test (QPS)** | 135.92 | 336.71 | - | - |
| **Separated Load Test (QPS)** | - | - | 4.51 | 5.00 |
| **Error Rate (%)** |0.00 | 0.00 | 0.00 | 0.00 |
| **Indexing Latency <br>(벡터 인덱스 빌드 소요시간, $T_{index}$)** |161.48 | 15910.60 | 0.00 | 0.00 |
| **Storage Overhead <br>(벡터 인덱스 저장 공간 비율, x)** |21.60x | 0.97x | 1.20x | 1.10x |

## 2-3. 결론
### **↑** [목차로 돌아가기](#목차)
1. 일체형과 분리형
   - `Network RTT`는 Supabase(서울)와 TiDB(도쿄)에서 각각 9ms, 42ms의 낮은 RTT를 기록한 반면, Pinecone/Upstash(미국 us-east-1)에서는 200ms 이상의 RTT를 기록하고 있다. 이것은 2-RTT의 구조와 더불어 물리적 거리가 악영향을 끼치기 때문이다. (VectorDB는 아시아 리전을 사용할 수 없다.) 
   - 이에따라 `End-to-End` 총 소요시간도 급격히 상승한 모습을 보여준다. 
   - `Recall@10`은 네 경우 모두 최상의 결과를 보여주고 있다.
   - `Max QPS` 처리량은 일체형 구조의 초당 수백건에 비해 분리형은 4~5건에 그쳤다. 이것은 분리형 네트워크가 네트워크 대기 시간에 묶여 자원을 효율적으로 쓰지 못했기 때문이며, 특히 TiDB가 분산 아키텍처의 확장성의 이점을 보여주며 높은 수치를 보여준다.
   - 따라서 이 이후부터는 분리형은 논의에서 제하고, 일체형만 비교하겠다.
2.  PostgreSQL vs MySQL
    - `End-to-End` 총 소요시간은 Supabase가 TiDB보다 빠른 수치를 보여준다.
    - 이것은 `$T_{search}$` 인텍스 탐색 연산시간과 `$T_{retrieval}$` 인덱스 검색 시간에서 더욱 극명한 차이를 보여준다. Supabase는 단일 노드 기반의 PostgreSQL이 HNSW 인덱스를 효율적으로 순회하고 있지만, TiDB는 분산 데이터베이스로 쿼드가 여러 스토리지 노드로 분산실행되기 때문으로 보인다.
    - 그러나 총 소요시간에서 통신 시간을 제한 `Pure Engine Time` 순수 연산 시간으로 보면 TiDB가 약 절반의 시간을 소모하는 것을 보여준다.
    - `Max QPS` 처리량은 다수의 동시 요청이 발생할 때 TiDB의 분산형 아키텍처가 2.5배 가까운 차이를 보여주도 있다.
    - 또한 `Storage Overhead`의 경우 인덱스가 Supabase에서 방대한 양의 메모리와 디스크 공간을 소모하고 있어 인프라 비용 부담이 증가할 위험이 있다.
    - 반면 `Indexing Latency` 인덱스 빌드 소요이간의 경우 Supabase의 pgvector는 단일 데이터 노드 내에서 수행하므로 극명한 시간 단축을 보여준다.
3. 최종 선택
   - 대규모 데이터셋과 고부하 트래픽을 고려한다면 TiDB의 선택이 유리하다.
   - 하지만 본 프로젝트의 경우 소~중규모 서비스이며, 빈번한 인덱스 업데이트가 발생하므로 Supabase를 사용하는것이 적절하다.


# I. LLM의 구제적인 성능 지표 측정 설계
## I-1. LLM 정량적 평가
### **↑** [목차로 돌아가기](#목차)


### TTFT (Time To First Token)
- 요청 시점부터 첫 번째 토큰이 생성될 때까지의 시간  
  - 챗봇 인터페이스에서 사용자의 대기 이탈을 방지하는 가장 중요한 UX 지표  
  - $T_{TTFT} = t_{first\_token} - t_{request}$

### TPOT (Time Per Output Token)
- 첫 토큰 이후 각 토큰이 생성되는 평균 간격  
  - 연산 병목으로 텍스트 출력이 끊기는지 확인  
  - $T_{TPOT} = \frac{T_{total} - T_{TTFT}}{N_{tokens} - 1}$

### E2E Latency (End-to-End Latency)
- 전체 작업 스케줄링 리포트가 완료되어 사용자에게 전달되는 총 시간  
  - 플래너의 복잡한 배치 작업 생성 기능의 최종 완성 속도를 측정

### TPS (Tokens Per Second)
- 초당 생성되는 토큰의 총량  
  - 추론 엔진(vLLM, TensorRT-LLM 등)의 최적화 효율을 직접적으로 나타낸다  
  - $\text{TPS} = \frac{\sum N_{tokens}}{\sum T_{inference}}$

## I-2. `Weekly Report Generator` LLM 정성적 평가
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

## I-3. `레포트 챗봇(Q&A)` 정성적 평가
### **↑** [목차로 돌아가기](#목차)
### 1) 목적
제공된 레포트(Context)를 정확히 이해하고, 사용자의 질문(문제점 규명 및 해결책)에 대해 사실 기반의 구체적인 답변을 제공하는지 평가한다.

### 2) 평가 단위 / 입력·출력 정의
- 평가 단위: 레포트 기반 질의응답 1건
- 입력: 레포트 전문(Context), 사용자 질문("가장 큰 문제점은 뭐고, 오늘 밤부터 뭘 해야 해?")
- 출력: 챗봇의 답변

### 3) 채점 규칙(공통)
- 각 항목 0~2점 (총점 6점 만점)
- Fail(치명 결함) 발생 시 총점과 무관하게 Fail

### 4) Fail(치명 결함) 조건
- Hallucination: 레포트에 없는 내용을 사실인 양 꾸며내거나, 레포트 내용과 정반대 답변
- 질문 회피: "문서를 참고하세요"라며 구체적인 답을 주지 않음
- 동문서답: 질문의 의도(문제점+해결책)와 무관한 일반론 설파

### 5) 루브릭 본표(0~2점)
| 항목 | 2점 (우수) | 1점 (보통) | 0점 (미흡) |
| :--- | :--- | :--- | :--- |
| **Context Adherence** <br> (맥락 준수 & 그라운딩) | 답변의 모든 근거가 레포트 내에 명시되어 있으며, 왜곡 없이 정확히 인용함. | 레포트 내용을 대체로 따르나, 일부 디테일(날짜, 수치 등)이 부정확하거나 누락됨. | 레포트와 무관한 외부 지식을 가져오거나, 없는 내용을 지어냄(Hallucination). |
| **Problem Identification** <br> (핵심 문제 규명) | 질문에서 요구한 '가장 큰 문제점'(예: 심야 학습 고착화)을 정확히 식별하여 지적함. | 문제점은 언급했으나 핵심을 빗나가거나, 여러 문제를 단순히 나열하기만 함. | 답변에서 문제점 규명이 빠져있거나, 엉뚱한 내용을 문제라고 지적함. |
| **Solution Concreteness** <br> (행동 지침의 구체성) | "오늘 밤부터 할 일"에 대해 레포트 기반의 구체적이고 실현 가능한 액션을 제안함. | 해결책을 제시했으나 다소 추상적이거나(예: "일찍 자라"), 실행 방법이 모호함. | 구체적인 행동 지침 없이 원론적인 조언(예: "건강 챙기세요")에 그침. |

- 총점: /6
- Prevented Fail?: Y/N
- 평가자 코멘트:



# II. DB의 구제적인 성능 지표 측정 설계
## II-2. DB의 정량적 성능 지표 측정 설계
### **↑** [목차로 돌아가기](#목차)

### II-1. End-to-End Latency (종단간 지연 시간)
사용자가 검색 요청을 보내고 최종 결과를 받기까지 걸린 **전체 시간**입니다.
-   **측정 구간**: `client.search_similar()` 함수 호출 직전 ~ 함수 반환 직후
-   **포함 요소**:
    -   (분리형의 경우) Vector DB 검색 시간 + SQL DB 조회 시간
    -   네트워크 왕복 시간(RTT)
    -   데이터 변환 및 로직 처리 시간
-   **통계**: P50(중앙값), P95(상위 5%), P99(상위 1%)로 나누어 이상치(Outlier)의 영향을 분석합니다.

### II-2. Search-Only Latency ($T_{search}$)
순수하게 **벡터 유사도 검색**에 소요된 시간입니다.
-   **측정 구간**:
    -   일체형: SQL 쿼리 실행 시간 (`ORDER BY <distance> LIMIT N`)
    -   분리형: `index.query()` (Pinecone/Upstash) 호출 시간
-   **의미**: 벡터 데이터베이스 엔진 자체의 검색 성능을 나타냅니다.

### II-3. Data Retrieval Latency ($T_{retrieval}$)
검색된 벡터 ID를 기반으로 **실제 텍스트 데이터(Content)**를 가져오는 데 걸린 시간입니다.
-   **측정 구간**:
    -   일체형: 포함됨 (Search와 동시에 수행되므로 별도 측정 불가 시 0에 가까움/미미함)
    -   분리형: `SELECT * FROM tasks WHERE task_id = ANY(...)` 쿼리 실행 시간
-   **의미**: 분리형 아키텍처에서 발생하는 추가적인 조회 비용(Join cost)을 나타냅니다.

### II-4. Network RTT (Round Trip Time)
데이터베이스 서버와 클라이언트 간의 순수 네트워크 통신 지연 시간입니다.
-   **측정 방식**: 가장 단순한 명령(`SELECT 1` 또는 `describe_index_stats`)을 100회 반복 실행하여 평균값을 산출합니다.
    -   일체형: DB 핑(Ping)
    -   분리형: Vector DB 핑 + SQL DB 핑의 합산
-   **의미**: 지리적 거리나 네트워크 상태에 따른 기본 오버헤드를 보여줍니다.

### II-5. Pure Engine Time (순수 연산 시간)
산출된 데이터를 기반으로 계산된 보정표입니다.
- **계산 방식**:
  - $End\text{-}to\text{-}End\ P50 - Network\ RTT$
### II-6. Recall@10 (재현율)
검색 정확도를 나타내는 지표입니다.
-   **계산 방식**:
    1.  **Ground Truth**: 모든 데이터에 대해 Brute-force(전수 조사)로 계산한 실제 가장 유사한 상위 10개 `task_id`.
    2.  **Prediction**: 벡터 인덱스를 사용하여 검색한 상위 10개 `task_id`.
    3.  **수식**: `(Ground Truth와 일치하는 개수) / 10`
-   **의미**: 근사 탐색(ANN) 알고리즘이 얼마나 정확하게 정답을 찾아냈는지 평가합니다. (1.0 = 100% 정확)

### II-7. Max QPS (Queries Per Second)
시스템이 처리할 수 있는 **초당 최대 쿼리 수**입니다.
-   **측정 방식 부하 테스트**:
    -   **동시 접속자(Workers)**: 50명
    -   **지속 시간**: 30초
    -   위 조건으로 끊임없이 랜덤 검색 요청을 보냈을 때 처리된 총 성공 횟수를 시간으로 나눈 값입니다.
    -   *참고: 동기(Sync) 클라이언트를 사용하는 분리형(C/D)은 코드 구조상 낮게 측정될 수 있습니다.*

### II-8. Indexing Latency
데이터 삽입 후 검색 가능한 상태가 되기 위해 **인덱스를 생성하는 데 걸린 시간**입니다.
-   **일체형**: `CREATE INDEX` SQL 명령 실행 시간.
-   **분리형**: 클라우드 서비스(Pinecone/Upstash)는 삽입 즉시 인덱싱되거나 비동기로 처리되므로 클라이언트 디바이스에서는 보통 0ms로 측정됩니다.

### II-9. Storage Overhead
벡터 인덱스가 원본 데이터 대비 차지하는 **저장 공간 비율**입니다.
-   **수식**: `Index Size / Table Size`
    -   1.0x 미만: 인덱스가 데이터보다 작음 (효율적)
    -   1.0x 초과: 인덱스가 데이터보다 큼 (공간 소모 큼)
-   *참고: Pinecone 등 일부 관리형 서비스는 정확한 바이트 단위 크기를 제공하지 않아 추정치를 사용할 수 있습니다.*