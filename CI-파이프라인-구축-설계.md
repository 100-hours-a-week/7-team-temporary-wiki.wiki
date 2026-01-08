# 1. 도입 이유
## 1.1. 목표
- 코드가 저장소에 통합되는 순간 코드를 자동으로 검증하고, 팀이 안심하고 빠르게 배포까지 이어갈 수 있도록 하는 것
- PR/Merge 전에 최소한의 테스트/정적 분석 자동 수행  
## 1.2. 현제 워크플로우의 문제점
- 빌드/테스트가 개발자 개인 습관에 의존 
  - 누락시 결함이 해당 브랜치로 유입
- 버그 발견 늦어짐 혹은 발견하지 못함
    - 서비스 품질 하향
- 수동 테스트는 시간이 오래 걸린다
    - 개발 시간 느려짐
- 리뷰 피로도 증가
- 배포 신뢰도 부족
- 긴급 수정 비용 증가
## 1.3. 기대효과
- 결함이 생길 가능성을 낮춰준다
- 빠른 버그 발견으로 빠른 수정 가능 
- 수동 테스트 빈도 감소, 개발 속도 증가
- 리뷰 피로도 감소 및 배포 신뢰도 증가
- 긴급 수정 횟수 감소
# 2. 도구 선정
## 2.1 Version Control System 선정
### 2.1.1. 필요성
- 원활한 협업을 위함
- 코드 업데이트 기록 관리
- 이슈 및 프로젝트 관리 
- 브랜치 관리 
### 2.1.2. 후보 비교

### 2.1.3. 선정 결과 및 근거
### 2.1.4. git branch 전략
## 2.2. CI 서버 선정
### 2.2.1. 필요성
### 2.2.2. 후보 비교
Git 레포에 붙는 CI

- GitHub Actions
- GitLab CI/CD
- Bitbucket Pipelines
- Azure DevOps Pipelines
- CircleCI
- Travis CI

자체 호스팅 중심

- Jenkins
- TeamCity
- Bamboo
- Drone CI / Woodpecker

하이브리드 

- Buildkite

클라우드 벤더 네이티브 CI 

- AWS CodeBuild/CodePipeline
- Google Cloud Build
- Azure Pipelines

Kubernetes 네이티브/DevOps 플랫폼형

- Tekton
- Argo Workflows
### 2.2.3. 선정 결과 및 근거
## 2.3. Test Framework
### 2.2.1. 필요성
- **Backend**
- **Frontend**
- **AI**
### 2.2.2. 후보 비교
### 2.2.3. 선정 결과 및 근거
- **Backend**
- **Frontend**
- **AI**
# 3. 서비스별 고려 사항
## 3.1. Frontend
## 3.2. Backend
## 3.3. AI
# 4. 결과
## 4.1. ci-frontend.yml
## 4.2. ci-backend.yml
## 4.3. ci-AI.yml

