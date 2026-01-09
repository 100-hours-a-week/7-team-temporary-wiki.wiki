# 1. 도입 이유

## 1.1. 목표
- 코드가 저장소에 통합되는 시점에 자동 검증을 수행하여, 결함이 있는 코드가 메인 브랜치로 유입되는 것을 사전에 차단한다.
- PR 또는 Merge 이전에 최소한의 정적 분석, 빌드, 보안 검사를 자동 수행하여 개발자가 안심하고 배포 단계로 이어갈 수 있도록 한다.
- 수동 테스트와 개인 습관에 의존하던 품질 관리를 시스템 기반 품질 게이트로 전환한다.


## 1.2. 현제 워크플로우의 문제점
- 빌드 및 테스트 수행 여부가 개발자 개인 습관에 의존
- 버그 발견 시점 지연
- 수동 테스트 비용 과다
- 코드 리뷰 피로도 증가
- 배포 신뢰도 부족
- 긴급 수정(Hotfix) 비용 증가


## 1.3. 기대효과
- 결함 코드가 메인 브랜치로 유입될 확률 자체를 구조적으로 감소
- 버그를 PR 단계에서 조기 발견 → 수정 비용 최소화
- 수동 테스트 빈도 감소로 개발 속도 및 집중도 향상
- 코드 리뷰 범위를 설계/로직 중심 으로 축소 → 리뷰 피로도 감소
- 배포 성공률 증가 및 배포 안정성 확보
- 운영 단계에서의 긴급 수정 빈도 감소











# 2. 도구 선정

## 2.1 Version Control System 선정

### 2.1.1. 필요성
- 원활한 협업을 위함
- 코드 업데이트 기록 관리
- 이슈 및 프로젝트 관리 
- 브랜치 관리 

### 2.1.2. 비교조사

| 항목 | Git | SVN (Subversion) | Mercurial (Hg) | Perforce (P4 / Helix Core) | Unity Version Control (구 Plastic SCM) |
|---|---|---|---|---|---|
| 관리 모델 | 분산(DVCS) | 중앙집중(CVCS) | 분산(DVCS) | 기본 중앙집중, DVCS 기능도 지원 | 중앙/분산 워크플로우 모두 지원 |
| 강점 요약 | 생태계/도구/호스팅(예: GitHub) 압도적, PR 기반 협업 표준 | 모델 단순, 중앙 통제로 운영/감사에 익숙 | DVCS, 브랜치 제공, 개념이 비교적 단순 | 대규모 조직/대용량 에셋(바이너리) 관리에 강함, 접근제어/감사/성능 강점 | 대용량 파일/바이너리 + 아티스트 친화 워크플로우에 최적화 |
| 대표 약점 | 큰 바이너리/에셋은 LFS 등 추가 설계 필요 | 중앙 서버 의존(오프라인 제약), 브랜치/머지 경험이 Git 대비 불편 | Git 대비 생태계/호스팅/인력풀 작음 | 운영/학습 비용, 인프라/라이선스 고려 필요 | 팀 규모에 따라 비용(유료화) 이슈, 게임/콘텐츠 워크플로우에 강점 치우침 |
| 대용량 바이너리/에셋 | △ (LFS/아키텍처 필요) | ○ | △ | ◎ | ◎ |
| 잘 맞는 팀/상황 | 대부분의 SW 팀(웹/서버/앱), 오픈소스/PR 중심 협업 | 중앙 통제/권한이 강한 조직, 중앙형 선호 | DVCS를 원하지만 Git 대신 Hg를 쓰는 조직/레거시 | 게임/미디어/VFX 등 대형 에셋 + 대규모 협업, 강한 보안/감사 요구 | 게임/실시간 3D 등 아티스트+개발자 혼합 팀, 큰 바이너리 레포 |

### 2.1.3. 선정 결과 및 근거
**선정 결과: Git**
- SVN 제외: 관리 모델은 분산 버전 관리 시스템 사용을 해야함
    - 히스토리가 단일 서버에 집중되어 서버 장애시 복구가 안될 가능성이 있음
    - 서버에 연결되지 않으면 커밋/로그/브랜치 작업이 제약되어 불편함
    - 충돌 방지를 위해 lock 방식을 사용하는 경우가 많음, 병렬 작업을 못하는 것이 단점
- Unity Version Control 제외 
  - 우리 서비스는 게임/3D 등 대령 asset 중심이 필요 없음
  - 프리티어가 3인팀 까지 지원 되는데 현제 5인팀 구성이다 
- Git 선정 근거
  - 팀원들 모두가 Git 사용 경험이 있어 온보딩 비용이 거의 없다
    - 따라서 사용하기 더 쉽다고 평가된 Mercurial을 사용할 이유가 없다
  - Git 기반 PR 협업 (리뷰, 브랜치 보호, 체크 통과 강제)과 CI 연동성이 좋다


## 2.2. CI 서버 선정(중요)

### 2.2.1. 필요성(보완필요/근거부족)
- 코드 통합 시 자동 검증 수행
- 사람의 개입 없이 품질 기준 강제
- 반복 가능한 빌드/검증 환경 제공

### 2.2.2 2025년 글로벌 CI툴 사용순위
<img width="900" height="530" alt="the-best-cicd-tools-according-to-deveco-2024" src="https://github.com/user-attachments/assets/6e1e66e7-3c74-4096-981b-2cae474e4269" />


## 2.3. CI/CD 도구 비교 정리

| 도구명 | 특징 | 비용 | 호스팅 |
|---|---|---|---|
| Github Actions | - 개인 프로젝트에서 가장 인기 있는 CI/CD 도구<br>- 주요 모든 플랫폼에서 빌드 러너 지원<br>- GitHub 이벤트 기반 워크플로우(PR, push 등)<br>- 이슈 트래커·패키지 매니저 연동<br><br>[장점]<br>- 클라우드/자체 러너 선택 가능<br>- 코드 라인 단위 실시간 피드백<br><br>[단점]<br>- GitHub 저장소에만 한정<br><br>[추천환경]<br>- GitHub를 저장소로 사용하는 개발자 | 공개 저장소: 무료<br>비공개 저장소: 요금제별 무료 러너 제공<br>추가 러너: $0.008/분 | 클라우드 |
| GitLab CI/CD | - GitLab 통합 CI/CD 파이프라인<br>- GitHub·Bitbucket 연동 가능<br>- DevSecOps 기본 지원<br>- Merge Request·코드리뷰 통합<br>- 멀티 프로젝트 파이프라인 지원<br><br>[장점]<br>- 템플릿 기반 빠른 초기 구성<br>- 클라우드/자체 호스팅 제공<br><br>[단점]<br>- 무료/유료 차이 큼<br>- Git 저장소만 지원<br>- 복잡도 증가 시 관리 비용 상승<br><br>[추천환경]<br>- 보안 테스트를 CI/CD에 통합하려는 조직 | 무료: 월 400분<br>추가: 1,000유닛 $10<br>유료: $29/인/월~ | 클라우드/자체 |
| Bitbucket Pipelines | - Bitbucket Cloud 통합 CI/CD 애드온<br>- 커밋·푸시·PR 시 자동 빌드/배포<br>- Jira Service Management 승인 워크플로우<br>- DORA 메트릭 제공<br><br>[장점]<br>- 사전 구성 워크플로우 제공<br><br>[단점]<br>- Bitbucket 저장소만 지원<br>- Bamboo에서 이전 시 난이도 높음<br><br>[추천환경]<br>- Bitbucket 기반 팀 | 무료: 월 50분<br>유료: $15/월 (≤5명) | 클라우드 |
| CircleCI | - 클라우드/온프레미스 제공<br>- GPU·ARM·Android 지원<br>- SSH 디버깅<br>- Docker·Kubernetes 지원<br><br>[장점]<br>- AI·게임용 GPU 파이프라인<br>- 설정 공유 용이<br><br>[단점]<br>- 복잡한 요금 체계<br>- GitHub/GitLab/Bitbucket 한정<br><br>[추천환경]<br>- 대규모 빌드·보안 요구 기업 | 무료 티어 + 사용량 기반 | 클라우드/자체 |
| Travis CI | - 가장 오래된 클라우드 CI/CD<br>- 매트릭스 빌드 지원<br>- YAML 기반 구성<br>- Server 플랜 자체 호스팅 제공<br><br>[장점]<br>- VCS 범용 호환<br>- 단순한 요금 체계<br><br>[단점]<br>- Git 계정 필요<br>- 온프레미스는 Server 플랜 한정<br><br>[추천환경]<br>- 완전 관리형 CI/CD 선호 개발자 | $13.75/월 (80 동시 작업) | 클라우드/자체 |
| Jenkins | - 1000+ 플러그인<br>- 완전 오픈소스<br>- 모든 주요 VCS·도구 연동<br><br>[장점]<br>- 매우 유연·확장성 높음<br>- 활발한 커뮤니티<br><br>[단점]<br>- 플러그인 의존도 높음<br>- 자체 관리 필요<br><br>[추천환경]<br>- CI/CD를 직접 통제하려는 팀 | 무료 | 자체 |
| TeamCity | - SaaS + 온프레미스 제공<br>- 다중 VCS 지원<br>- 테스트 병렬화<br>- UI → 코드 설정 생성<br><br>[장점]<br>- 강력한 플러그인 생태계<br>- 하이브리드 운영 가능<br><br>[단점]<br>- 러닝 커브 존재<br>- 온프레미스 유지보수 필요<br><br>[추천환경]<br>- 엔터프라이즈 CI/CD | On-Prem 무료(에이전트 3대)<br>추가 $299/년~<br>SaaS $15/월 | 클라우드/자체 |
| Bamboo | - Atlassian 자체 CI/CD<br>- Jira·Bitbucket·Confluence 통합<br>- Java/YAML 설정<br><br>[장점]<br>- Atlassian 도구와 강한 연계<br><br>[단점]<br>- 비용 큼<br>- 서드파티 연동 제한적 | $1,200/년~ | 자체 |
| Drone CI / Woodpecker | - Docker·Kubernetes 중심 CI<br>- YAML 선언형 파이프라인<br>- 단순한 UI<br><br>[장점]<br>- 컨테이너 친화적<br>- AWS/GCP 플러그인<br><br>[단점]<br>- Git 저장소만 지원<br>- 기능 제한적<br><br>[추천환경]<br>- 단순한 컨테이너 CI | OSS/학생 무료<br>Enterprise $300/월~ | 클라우드/자체 |
| Buildkite | - 하이브리드 CI/CD<br>- 에이전트는 자체 인프라 실행<br>- 클라우드 오케스트레이션<br>- 대규모 병렬 빌드<br><br>[장점]<br>- 높은 확장성<br>- 강한 인프라 제어<br><br>[단점]<br>- 인프라 운영 부담<br><br>[추천환경]<br>- 보안·제어 중시 조직 | $9~35/인/월 | 하이브리드 |
| AWS CodeBuild & CodePipeline | - AWS 관리형 CI/CD<br>- JSON 선언형 파이프라인<br>- Lambda 커스텀 액션<br><br>[장점]<br>- 인프라 관리 불필요<br><br>[단점]<br>- AWS/GitHub/GitLab/Bitbucket 제한<br><br>[추천환경]<br>- AWS 인프라 배포 팀 | 프리티어 포함<br>월 1 파이프라인 무료 | 클라우드 |
| Google Cloud Build | - 서버리스 CI/CD<br>- Docker 기반 빌드<br>- 보안 인사이트 제공<br><br>[장점]<br>- 인프라 관리 불필요<br>- 프라이빗 네트워크 빌드 가능<br><br>[단점]<br>- Windows 컨테이너 제약<br>- 비용 예측 어려움<br><br>[추천환경]<br>- GCP 기반 엔터프라이즈 | 하루 120분 무료<br>$0.003/분 | 클라우드 |
| Azure DevOps Pipelines | - MS DevOps 제품군 일부<br>- 클라우드/온프레미스 에이전트<br>- Azure·GitHub 연동<br>- 테스트·패키지 통합<br><br>[장점]<br>- 올인원 DevOps<br>- 애자일 관리 용이<br><br>[단점]<br>- 구성 난이도 높음<br>- 대규모 팀 비용 상승<br><br>[추천환경]<br>- MS 기술 스택 조직 | OSS 무료(병렬 10)<br>Basic $6/인/월~ | 클라우드/자체 |


### 2.3.1. 선정 결과 및 근거

선택기준  
: MVP 단계에서 가장 적은 비용과 노력으로 CI를 안정적으로 도입할 수 있는 선택지

- Jenkins: 자유도는 높으나 운영 부담 과다
- GitLab CI/CD: 기능은 강력하나 무료/유료 경계가 부담
- Cloud Build / CodeBuild: 특정 CSP 종속성 발생

| 항목    | 판단                                   |
| ----- | ------------------------------------ |
| 최종 선택 | GitHub Actions                       |
| 적용 범위 | MVP 단계 CI    |
| 선택 이유 | 비용 대비 효율, GitHub 기반 개발 흐름과의 자연스러운 통합 |


## 2.4. Test Framework

### 2.4.1. 필요성

코드 변경 시 기존 기능의 정상 동작을 보장하고,
배포 이후에 발생할 수 있는 치명적인 장애를 사전에 차단하기 위한 기본 품질 장치이다.



## 2.5. 정적 파일(코드) 분석

### 2.5.1. 필요성
런타임 장애로 이어질 가능성 높은 결함을 사전에 탐지하기 위함

**Backend**  
비즈니스 로직 오류는 서버 장애 및 데이터 무결성 훼손으로 직결됨
API 단위 테스트를 통해 핵심 로직의 정상 동작을 사전에 검증
  
**Frontend**  
UI 및 사용자 인터랙션 변경 시 화면 깨짐, 기능 오동작 방지
주요 사용자 흐름에 대한 최소한의 안정성 확보
  
**AI**  
프롬프트, 전처리/후처리 로직 변경 시 파이프라인 붕괴 방지
모델 성능 평가가 아닌 동작 안정성 검증 목적  

**주요 탐지 대상**
- null pointer 가능경로
- 리소스 누수(db커넥, 파일핸들링)
- 예외처리누락
- 보안취약패턴(인젝션)

백엔드와 ai는 특히 이런 문제가 배포후에 발생시 즉각적인 장애포 간주되어 긴급수정이 필요해진다.

mvp단계는 테스트 커버리지가 충분하지 않을수있으므로 정적분석을 통해 실행전에 차단 가능한 결함을 ci단계에서 걸러내는것이 비용 대비 효과가 높다


## 2.6. 린팅(Linting) 포인트
### 2.6.1. 필요성
코드스타일을 넘어 실수가능성이 높은 패턴을 조기에 차단하는 역할

- 사용되지 않은 변수
- 잘못된 비동기처리
- 리액트 훅 규칙위반
- 파이썬 문법오류

특히 fe/ai에서는 린트오류가 즉시 런타임오류로 이어질 가능성이 높다

린팅을 ci에서 강제하여 코드리뷰에서 반복적으로 발생하는 저부가가치 피드백을 제거한다.


## 2.7. 보안 취약점 검사
### 2.7.1. 필요성

사용자 수가 적은 mvp단계에서도 보안취약점은 치명적일수있다

특히 의존라이브러리 기반 취약점은 개발자가 인지하지 못한 상태로 유입될가능성이 높다

- 알려진 cve포함 라이브러리
- 이미 exploit사례가 존재하는 ㅜ치약점
- 패치되지않은 오래된 의존성

ci단계에서 위와같은 문제를 탐지하여 최소한의 보안필터링을 적용하고, 알려진 위험을 인지한채 배포하는 상황을 방지한다


# 2.8. 라이브러리 및 의존성 문제 체크
### 2.8.1. 필요성
- 로컬에서 정상이나 서버에서 빌드실패
- 배포시점에 의존성충돌
- 재배포시 동일버젼 재현불가

위와같은 장애가 발생할수있으며, ci에서 항상 동일한 결과를 보장하려는 재현가능한 빌드를 기준으로 설계한다.

# 2.8.2. 사용도구 

| 구분     | Frontend   | Backend         | AI         |
| ------ | ---------- | --------------- | ---------- |
| 테스트    | Jest + RTL | JUnit + Mockito | PyTest     |
| 정적 분석  | ESLint     | SonarQube       | SonarQube  |
| 린팅     | ESLint     | Checkstyle      | Flake8     |
| 보안 취약점 | Dependabot | Dependabot      | Dependabot |
| 의존성 관리 | Dependabot | Dependabot      | Dependabot |


# 3. git branch 전략(중요)

## 3.1. 필요성
- 품질 검증이 완료되지않은 코드의 메인 브랜치 유입
- pr마다 수행해야할 검증 범위 불명확
- 긴급수정시 검증생략 또는 과도한 검증으로 인한 지연
- ci비용 , 실행시간의 비효율 증가

위 문제들을 해결하기위해 브랜치전략과 ci를 결합하여 검증범위, 실행시점, 실패시 차단지점 등을 명확히 구분한다.

## 3.2. 브랜치 구성

| 브랜치명         | 용도            | 설명                                                   |
| ------------ | ------------- | ---------------------------------------------------- |
| **main**     | 운영(배포) 기준 브랜치 | 실제 서비스에 배포되는 기준 브랜치로, 항상 배포 가능한 안정 상태를 유지해야 함        |
| **develop**  | 기능 통합 브랜치     | 여러 feature 브랜치가 병합되는 통합 단계 브랜치                       |
| **feature/** | 기능 개발 브랜치     | 개별 기능 단위 개발을 위한 브랜치로, 작업 완료 후 삭제                     |
| **hotfix/**  | 긴급 수정 브랜치     | 운영 중 발생한 치명적인 오류를 수정하기 위한 브랜치로, main 기준으로 분기         |
| **release/** | 스테이징 / QA 브랜치 | 스테이징 서버 배포 및 QA 용도로 사용되며, 검증 완료 후 develop 및 main에 병합 |







## 3.3. 브랜치별 CI Rule
### 3.3.1. 목적

브랜치별로 ci검증 강도를 차등적용한다

모든 검증단계를 동일시하면 ci시간증가, 개발속도 저하로 ci의 의미가 퇴색될수있다. 그래서 불필요한 실행시간을 줄이면서도 품질 기준이 퇴색되지않도록 브랜치별로 트리거와 검증뎁스를 다르게 설정한다



### 3.3.2. 브랜치보호정책

- main / develop 브랜치 직접 push 금지
- PR 기반 병합만 허용
- CI 통과 필수 조건 설정
- 최소 리뷰어 1인 이상
- force push 금지




### 3.3.3. 트리거 설계원칙

- 코드가 다른 브랜치에 영향을 미치는 시점에만 CI 실행
- 단순 로컬 개발 단계에서는 CI 과부하 방지
- 배포로 이어질수록 검증 강도 및 실행 조건 강화


### 3.3.4. 브랜치별 CI 트리거 기준

| 브랜치          | CI 트리거               | 목적                        |
| ------------ | -------------------- | ------------------------- |
| **main**     | PR 생성 / Merge        | 운영 배포 전 코드 품질 및 안정성 최종 검증 |
| **release/** | PR 생성 / Merge        | 스테이징 환경 검증 및 QA           |
| **develop**  | PR 생성 / Merge        | 기능 통합 안정성 검증              |
| **feature/** |      |   |
| **hotfix/**  | Push / PR 생성 / Merge | 긴급 수정에 대한 신속,안전한 검증       |


### 3.3.5. CI 트리거 전략 선정이유

브랜치별 책임을 명확하게 하기위해 해당 규칙을 적용했다.

**feature**  
feature의 경우 개발을 목적으로 사용하는 브랜치이고, 
해당 코드가 실제 배포 흐름에 포함되는 시점은 develop에 병합될 떄이다.
1. 개발과정마다 수시로 ci를 하는것은 비효율적
2. 개발과정의 브랜치이기때문에 테스트코드 작성도 안되어있을수있음
3. 테스트가 없는 상태에서 CI를 강제하면 검증 목적이 퇴색됨

따라서, feature단계에서는 CI를 수행하지 않고, 코드레벨의 품질은 pr리뷰를 통해 최대한 확보하고, 해당 브랜치에서 생긴 결함들은 develop에 merge하는시점에 재검증한다.

<br>

**develop / release / main**  
이 브랜치들은 다른 브랜치에 영향을 주거나 배포로 이어지는 브랜치이다.
- develop : 기능이 결합되는 최초의 통합지점
- release : 실사용과 유사한 환경에서 검증되는 QA단계
- main : 실제 운영 배포 기준

PR 시점과 Merge 시점은 검증 대상이 다르기때문에, PR시점에는 해당 코드를 수용가능한지 판단하고, Merge시점에는 합쳐진 결과가 안전한가를 검증해야한다. 
따라서, PR생성시 CI를 검증하고, 배포후 해당부분에 문제가 없는지 한번더 재검증을 통해, 
안정성을 확보한다.

<br>

**hotfix**  
이 브랜치는 운영 장애 대응을 위한 브랜치이다.
- 빠른 수정
- 높은 안정성

운영서버에 직접/긴급하게 수정을 반영하는 브랜치이므로, 최소검증 수준을 거치는 경량화된 CI를 실행하여 속도와 안전성을 확보한다.


### 3.3.6. CI 검증 뎁스 설계 원칙

- 빠르게 실패할수있는 검증 우선
- 브랜치가 배포와 가까워질수록 검증범위 확대
- PR CI시간은 피드백이 가능한 수준으로 제한

### 3.3.7. 브랜치별 CI 검증 뎁스 기준

**Pull Request의 경우**

| 브랜치 | CI 뎁스 | 검증 항목 |
| --- | --- | --- |
| develop | 중간 | 린트, 테스트, 빌드 |
| release | 깊음 | 린트, 테스트, 빌드, 정적파일 분석 |
| main | 깊음 | 린트, 테스트, 빌드, 정적파일 분석 |
| hotfix/* | 얕음 | 빌드, 스모크테스트 |

**Merge의 경우**
| 브랜치 | CI 뎁스 | 검증 항목 |
| --- | --- | --- |
| develop | 중간 | 린트, 테스트, 빌드, 정적분석, 보안검사 |
| release | 깊음 | 모든 품질 기준 적용 |
| main | 깊음 | 모든 품질 기준 적용 |
| hotfix/* | 중간 | 빌드, 핵심 스모크테스트 |

### 3.3.8. CI 검증뎁스 설계 근거

PR 시 CI는 개발자 피드백을 위한 빠른 검증을,
Merge 시 CI는 브랜치 보호를 위한 최종 검증을 목적으로 하며,
동일한 파이프라인 내에서 실행 단계를 분리하여 운영한다.

### 3.3.9. CI 검증 뎁스 실패 기준

**정적 분석 심각도 기준**
| 등급       | 의미        |
| -------- | --------- |
| Blocker  | 즉시 수정 필요  |
| Critical | 높은 장애 가능성 |
| Major    | 품질 저하     |
| Minor    | 권장 사항     |
| Info     | 참고        |

**보안검사 심각도 기준**
| 등급       | 의미         |
| -------- | ---------- |
| Critical | 즉각적인 공격 가능 |
| High     | 실질적 위험     |
| Medium   | 제한적 위험     |
| Low      | 낮은 위험      |


**실패 허용 임계값**
| 항목    | develop (통합 단계)        | release / main (배포 단계) |
| ----- | ---------------------- | ---------------------- |
| 린트    | 경고 허용                  | 경고 포함 전부 실패            |
| 테스트   | 핵심 실패만 차단           | 전체 테스트 실패 시 차단         |
| 정적 분석 | Critical / Blocker만 차단 | Major 이상 차단            |
| 보안 검사 | High 이상 차단             | Medium 이상 차단           |
| 빌드    | 성공 여부만 확인              | 배포 아티팩트 생성까지 확인        |

- develop은 문제 인지가 목적
- release, main은 문제 차단이 목적

# 4. 서비스별 CI 고려 사항(중요)
- 빌드속도
- CI 실행 속도
- 코드 통합시 충돌 가능성
- 실행 순서에 따른 성능차이
- 캐시 전략

| 영역       | 빌드 특성                    |
| -------- | ------------------------ |
| Frontend | 번들링 중심, 상대적으로 예측 가능      |
| Backend  | 컴파일 기반, 캐시 활용 용이         |
| AI   | 라이브러리/모델 의존성으로 변동성 큼 |



## 4.1. Frontend CI

### 4.1.1.특징
- 번들링 중심
- 실패시 즉시 사용자화면 장애
- 속도예측가능

### 4.1.2. 주요 작업

**작업 핵심 및 우선순위**

린트를 가장 먼저 테스트한다
FE에서 린트오류는 곧 런타임 오류이기때문에 나머지 작업이 성공해도 린트가 실패하면 실행이 불가하다. CI작업과정의 불필요한 호출을 막기위해 린트를 가장먼저 실행하여 실패여부를 검증한다.

번들링을 최대한 늦춘다.
Build가 상대적으로 제일 무거운 작업이기때문에, 맨 처음에 있다면 린트실패로 CI가 실패했을때 이미 번들링 비용이 지불된 상태가 된다. 실패했을때의 손실을 방지하기 위해서 무거운 작업인 Build를 마지막에 둔다




## 4.2. Backend CI

### 4.2.1. 특징
- 컴파일 기반
- 장애 시 전체 서비스 다운
- 정적 분석 효과가 큼

### 4.2.2. 주요 작업

**작업의 핵심 및 우선순위**

BE는 컴파일 성공이 반드시 서비스의 안정성을 보장하지는 않는다.
빌드는 되지만, 런타임에서 NPE나 트랜잭션 오류가 날수있다. 
그렇기때문에 BE는 정적분석이 중요하다.

하지만 정적분석은 속도가 느리고, 무겁기떄문에, 테스트나 빌드에서 코드가 깨질것을 고려하면 앞부분에 위치하는것이 비효율적이다. 정적분석은 린트+테스트+빌드 의 뒤에 배치한다.

보안검사는 맨마지막에 배치한다.
최종적으로 배포가능한 상태에 대해서만 실행하는게 적합하기때문에 모든 CI작업후에 보안검사를 한다.


## 4.3. AI CI

### 4.3.1. 특징
- 파이썬은 가볍지만 라이브러리/모델 무거움
- 모델 가중치 다운로드가 CI시간의 대부분을 차지함
- CI를 잘못설계하면 비용, 시간이 크게 늘어남
  
### 4.3.2. 주요 작업

**대용량 모델/라이브러리 처리**

 ai는 파이썬 자체가 가볍지만, 라이브러리가 매우 무겁고, 모델 가중치파일의 경우 수백MB~수GB에 달하는 경우가 있다.

깃허브액션의 경우엔 사용시간이(월 2000분)으로 한정되어있고, 다른 CI도구를 사용한다면 비용폭탄의 문제를 발생시킨다.

그렇기때문에 캐싱전략을 필수로 해야한다. 캐싱대상은 다음과 같다
- 파이썬 패키지(pip)
- 모델 가중치
- 토크나이저, 임베딩 리소스
- 외부에서 내려받는 모든 대용량 아티팩트

CI실행마다 모델을 다시받지 않고, 한번받은 모델을 재사용한다. 또한, 변경이 없다면 캐시를 무효화하지않는다. 이를 통해 CI시간단축 및 비용절약을 할수있다.

**작업의 핵심 및 우선순위** 

가장먼저 캐시를 복원한다. AI는 CI자체가 무겁고 비용이 많이 들기때문에 캐시에 이전내역이 남아있는지를 확인하고 다음 작업을 진행한다.

린트와 테스트 작업을 모델로딩보다 앞에 배치한다. 
AI의 CI를 매번 돌리는것은 부담이 크다.
그렇기때문에, AI의 파이프라인 안정성 검증은 가장 마지막에 두어 중간단계실패시 불필요한 호출이 되지않도록 한다.


# 5. 결과
## 5.1. CI FE 다이어그램

<img width="675" height="466" alt="스크린샷 2026-01-09 오후 8 37 39" src="https://github.com/user-attachments/assets/6f6af032-48b2-4f7d-abec-ea52d458092c" />

## 5.2. CI-frontend.yml
```yaml
name: CI-Frontend

on:
  pull_request:
    branches:
      - develop
      - main
      - 'release/**'
      - 'hotfix/**'
  push:
    branches:
      - develop
      - main
      - 'release/**'
      - 'hotfix/**'

jobs:
  fe:
    name: Frontend CI (Next.js)
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: frontend

    # 공통
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        run: npm ci

      # PR : develop/main/release/hotfix(린트, 테스트)
      - name: Lint (PR)
        if: github.event_name == 'pull_request'
        run: npm run lint

      - name: Test (PR - core only)
        if: github.event_name == 'pull_request'
        run: npm test -- --runInBand

      # PR/Merge : develop/main/release/hotfix(빌드)
      - name: Build (Next.js)
        run: npm run build

      # Merge : main/release/hotfix(보안)
      - name: Security Audit (deps)
        if: >
          github.event_name == 'push' &&
          (
            github.ref == 'refs/heads/main' ||
            startsWith(github.ref, 'refs/heads/release/') ||
            startsWith(github.ref, 'refs/heads/hotfix/')
          )
        run: npm audit --audit-level=moderate

```

## 5.3. CI BE 다이어그램 

<img width="819" height="462" alt="스크린샷 2026-01-09 오후 8 36 13" src="https://github.com/user-attachments/assets/ae8fc17d-9784-4c35-96d3-781cf2431647" />

## 5.4. CI-Backend.yml
```yaml
name: CI-Backend

on:
  pull_request:
    branches: [develop, main, 'release/**', 'hotfix/**']
  push:
    branches: [develop, main, 'release/**', 'hotfix/**']
    

jobs:
  be:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend

    # 공통
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - name: Cache Gradle
        uses: actions/cache@v3
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: gradle-${{ runner.os }}-${{ hashFiles('backend/**/*.gradle*', 'backend/**/gradle-wrapper.properties') }}
          restore-keys: |
            gradle-${{ runner.os }}-

      
      # PR: develop/main/release(린트,테스트,빌드)
      # PR: hotfix/* (빌드+스모크)
      - name: Lint (PR - develop/main/release)
        if: >
          github.event_name == 'pull_request' &&
          (
            github.base_ref == 'develop' ||
            github.base_ref == 'main' ||
            startsWith(github.base_ref, 'release/')
          )
        run: ./gradlew checkstyleMain --no-daemon

      - name: Test (PR - develop/main/release)
        if: >
          github.event_name == 'pull_request' &&
          (
            github.base_ref == 'develop' ||
            github.base_ref == 'main' ||
            startsWith(github.base_ref, 'release/')
          )
        run: ./gradlew test --no-daemon

      - name: Build (PR - all including hotfix)
        if: github.event_name == 'pull_request'
        run: ./gradlew clean build -x test --no-daemon

      - name: Smoke Test (PR - hotfix only)
        if: >
          github.event_name == 'pull_request' &&
          startsWith(github.head_ref, 'hotfix/')
        run: ./gradlew test --tests "*Smoke*" --no-daemon

      # PR: release/main (정적분석)
      - name: Static Analysis (PR - release/main)
        if: >
          github.event_name == 'pull_request' &&
          (
            github.base_ref == 'main' ||
            startsWith(github.base_ref, 'release/')
          )
        run: ./gradlew sonar --no-daemon

    
      # Merge: develop/main/release(린트,테스트,빌드,정적분석)
      # Merge: hotfix/* (빌드+핵심기능스모크)
      - name: Lint (Merge - develop/main/release)
        if: >
          github.event_name == 'push' &&
          (
            github.ref == 'refs/heads/develop' ||
            github.ref == 'refs/heads/main' ||
            startsWith(github.ref, 'refs/heads/release/')
          )
        run: ./gradlew checkstyleMain --no-daemon

      - name: Test (Merge - develop/main/release)
        if: >
          github.event_name == 'push' &&
          (
            github.ref == 'refs/heads/develop' ||
            github.ref == 'refs/heads/main' ||
            startsWith(github.ref, 'refs/heads/release/')
          )
        run: ./gradlew test --no-daemon

      - name: Build (Merge - all)
        if: github.event_name == 'push'
        run: ./gradlew clean build -x test --no-daemon

      - name: Static Analysis (Merge - develop/main/release)
        if: >
          github.event_name == 'push' &&
          (
            github.ref == 'refs/heads/develop' ||
            github.ref == 'refs/heads/main' ||
            startsWith(github.ref, 'refs/heads/release/')
          )
        run: ./gradlew sonar --no-daemon

      # Merge: develop/main/release(보안)
      - name: Security Scan (Merge - develop/main/release)
        if: >
          github.event_name == 'push' &&
          (
            github.ref == 'refs/heads/develop' ||
            github.ref == 'refs/heads/main' ||
            startsWith(github.ref, 'refs/heads/release/')
          )
        run: ./gradlew dependencyCheckAnalyze --no-daemon

      # Merge: hotfix/** (스모크)
      - name: Smoke Test (Merge - hotfix only)
        if: >
          github.event_name == 'push' &&
          startsWith(github.ref, 'refs/heads/hotfix/')
        run: ./gradlew test --tests "*Smoke*" --no-daemon

```

## 5.5. CI AI 다이어그램
<img width="838" height="320" alt="스크린샷 2026-01-09 오후 8 44 05" src="https://github.com/user-attachments/assets/cbfc41a6-9b3e-4ca0-8c57-2c684878064c" />


## 5.6. CI-AI.yml
```yaml
name: CI-AI

on:
  pull_request:
    branches: [develop, main, 'release/**']
  push:
    branches: [develop, main, 'release/**']

jobs:
  ai:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ai

    env:
      PIP_CACHE_DIR: .cache/pip
      HF_HOME: .cache/hf
      TRANSFORMERS_CACHE: .cache/hf
      # 모델/가중치 저장 위치
      MODEL_CACHE_DIR: .cache/models

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      # 캐시 조회
      - name: Restore caches (pip/hf/model)
        uses: actions/cache@v3
        with:
          path: |
            ai/.cache/pip
            ai/.cache/hf
            ai/.cache/models
          key: ai-cache-${{ runner.os }}-${{ hashFiles('ai/requirements.txt', 'ai/requirements.lock', 'ai/pyproject.toml') }}
          restore-keys: |
            ai-cache-${{ runner.os }}-

      - name: Install deps
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # PR: develop/main/release(린트, 테스트)
      - name: Lint (PR)
        if: github.event_name == 'pull_request'
        run: flake8 .

      - name: Light Test (PR - no model)
        if: github.event_name == 'pull_request'
        run: pytest -q tests/light

      # PR: release/main 정적분석
      - name: Static Analysis (PR - release/main, limited)
        if: >
          github.event_name == 'pull_request' &&
          (
            github.base_ref == 'main' ||
            startsWith(github.base_ref, 'release/')
          )
        run: |
          # 예: 정적 분석을 '코드 품질' 용도로만 제한
          # 실제 Sonar 연동이면 여기서 실행(설정 필요)
          python -m compileall .

      
      # Merge : develop(린트,테스트,모델)
      # Merge : release/main(린트,테스트,모델,보안)
      - name: Lint (Merge)
        if: github.event_name == 'push'
        run: flake8 .

      - name: Light Test (Merge - no model)
        if: github.event_name == 'push'
        run: pytest -q tests/light

      - name: Heavy Test (Merge - model load/infer)
        if: >
          github.event_name == 'push' &&
          (
            github.ref == 'refs/heads/develop' ||
            github.ref == 'refs/heads/main' ||
            startsWith(github.ref, 'refs/heads/release/')
          )
        run: pytest -q tests/heavy

      - name: Security (deps) - release/main only
        if: >
          github.event_name == 'push' &&
          (github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/heads/release/'))
        run: |
          pip install pip-audit
          pip-audit

```


