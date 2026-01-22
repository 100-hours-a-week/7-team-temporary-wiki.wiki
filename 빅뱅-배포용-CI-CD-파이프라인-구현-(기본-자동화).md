# 2. FE CI (dev/staging/prod)

### 2.1 개요

빅뱅 배포 이후, 설계 단계 2에서 정의한 CI 파이프라인 구조를 기준으로 실제 CI 환경 구성을 완료하였다.

환경별 운영 목적과 배포 정책의 차이를 고려하여 브랜치별로 서로 다른 CI 기준을 적용하였다.

CI 서버는 **GitHub Actions**를 사용하였다.

선정 이유에 대한 상세 내용은

[설계 2단계 – CI 파이프라인 구성 2.3.1](https://github.com/100-hours-a-week/7-team-temporary-wiki/wiki/CI-파이프라인-구축-설계)에 기술되어 있다.

### 2.2. 흐름

**Pull Requst**

- develop : 린트 → 빌드
- release : 린트 → 빌드
- main : 린트 → 빌드

**Push(Merge)**

- develop : 빌드
- release : 빌드 → 보안검사
- main : 빌드 → 보안검사

### 2.3. 흐름 선정 이유

초기 설계 단계에서 정의한 CI 구조를 그대로 적용하지 않고, 팀원들과 협의하여 재설계를 진행하였다.

- **테스트 단계 제거**
    - 프론트엔드 영역에서 테스트 코드 작성 및 테스트 자동화 계획이 존재하지 않음
    - 테스트 코드가 없는 상태에서 CI 테스트 단계를 유지할 경우
        - 실질적인 품질 검증 효과 없음
        - CI 수행 시간만 증가
    - 이에 따라 테스트 단계는 파이프라인에서 제외함
- **코드 스타일 검사(정적 린트 규칙 일부) 축소**
    - 프론트엔드 개발 인원이 1명으로 구성되어 협업 간 코드 스타일 충돌 가능성이 없음
    - 스타일 강제 규칙으로 인한 개발 속도 저하 가능성 존재
    - 필수 문법 오류 및 빌드 차단 목적의 린트만 유지, 코드 스타일 통일 목적의 세부 규칙은 적용하지 않음
- **품질 관리 도구(SonarQube 등) 미적용**
    - 정적 품질 분석(SonarQube 등)은 초기 도입 비용 대비 효율이 낮다고 판단
    - 빅뱅배포 취지에 맞는 빠른 CI를 목적으로 함

### 2.4. 파이프라인 구성

```yaml

name: BigBang-FE-CI

on:
  pull_request:
    branches:
      - develop
      - main
      - 'release/**'
  push:
    branches:
      - develop
      - main
      - 'release/**'

jobs:
  fe:
    name: Frontend CI (Next.js)
    runs-on: ubuntu-latest

    # 공통
    steps:
      # 체크아웃
      - name: Checkout
        uses: actions/checkout@v4

      # Node.js 설치
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      # Corepack 활성화 / pnpm 설치
      - name: Enable Corepack (pnpm)
        run: |
          corepack enable
          corepack prepare pnpm@9.15.1 --activate

      # 의존성 설치
      - name: Install dependencies
        run: |
          set -euo pipefail
          pnpm install --frozen-lockfile

      # PR : develop/main/release(린트)
      - name: Lint (PR)
        if: github.event_name == 'pull_request'
        run: pnpm run lint

      # PR/Merge : develop/main/release(빌드)
      - name: Build (Next.js)
        run: pnpm run build

      # Merge : main/release(보안)
      - name: Security Audit (deps)
        if: >
          github.event_name == 'push' &&
          (
            github.ref == 'refs/heads/main' ||
            startsWith(github.ref, 'refs/heads/release/')
          )
        run: pnpm audit --audit-level=high


```

### 2.5. CI 성공 내역

<img width="1832" height="1074" alt="image" src="https://github.com/user-attachments/assets/af7091cd-51b9-487c-9ded-8c447051de20" />

<img width="2558" height="742" alt="image" src="https://github.com/user-attachments/assets/37cde1c5-fd4d-4d8f-b726-f2ff034e9551" />

<img width="2558" height="1146" alt="image" src="https://github.com/user-attachments/assets/bc00988a-5b78-43c1-935b-e8753b4a576f" />

### 2.6. 트러블슈팅 기록

**에러 상황**

CI 환경(GitHub Actions)에서 pnpm install 실행 시 패키지 설치 단계에서 지속적으로 실패가 발생하였다.

에러 로그에서는 다음과 같은 메시지가 반복적으로 출력되었다.

- 특정 경로(/Users/...)를 찾을 수 없음

**CI 환경에서 pnpm 동작 방식**

CI에서 pnpm install을 실행하면 pnpm은 어떤 규칙으로 패키지를 설치해야 하는지를 이해하기위해 아래 내용을 자동으로 모두 읽는다.

```plain text
1. 현재 프로젝트 디렉터리
2. 상위 디렉터리
3. 사용자 홈(~/.npmrc)
4. 프로젝트 루트의 .npmrc
```

그래서 `.npmrc`에 내용이 저장되어있어 pnpm은 **무조건 해당 경로를 사용해야 한다고 인식**한다.

**문제 원인**

GitHub에 업로드된 프로젝트 내부에 .npmrc 파일이 존재하였고, 해당 파일에는 **로컬 개발 환경 기준의 절대 경로**가 그대로 포함되어 있었다.

```plaintext
store-dir=/Users/ga/Library/pnpm/store/v3
```
이로 인해 다음과 같은 문제가 발생했다.

- /Users/ga/... 경로가 존재하지 않음
- CI환경은 github actions runner로 보통 리눅스 환경이므로 사용자와 홈디렉터리 구성이 다름
- pnpm / npm 이 해당 경로에 접근하려다 EACCES / permission denied 발생
- CI에서 pnpm install 또는 npm install 실패

**해결과정**

문제 원인이 **환경 종속 경로가 포함된 .npmrc 설정**임을 확인한 후, 프론트엔드 개발자와 협의하여 다음 조치를 수행하였다.


# 3. FE Staging Server CD

개발편의 용도로 배포한 스테이징 서버와 실제 운영서버 두개의 배포가 진행되었다.

개발서버는 aws를 사용하였기에 aws ssh키로 접근하여 배포하였다. 

### 2.2. 흐름

**Push(Merge)**

- release/ 로 시작하는 브랜치를 새롭게 분기하는경우, release로 코드를 push하는경우 배포가 진행된다.

### 2.3. 파이프라인

```yaml

name: BigBang-FE-CD

on:
  push:
    branches:
      - main
      - "release/**"

concurrency:
  group: fe-cd-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build:
    name: Build Artifact
    runs-on: ubuntu-latest

    steps:
      #체크아웃
      - name: Checkout
        uses: actions/checkout@v4

      #Node.js 설치 
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      #Corepack 활성화 / pnpm 설치
      - name: Enable Corepack (pnpm)
        run: |
          corepack enable
          corepack prepare pnpm@9.15.1 --activate
          
      #의존성 설치
      - name: Install dependencies
        run: |
          set -euo pipefail
          pnpm install --frozen-lockfile

      - name: Build (Next.js)
        run: pnpm run build

      - name: Package artifact
        run: |
          set -euo pipefail
          if [ ! -d ".next" ]; then
            echo "Build output (.next) not found"; exit 1;
          fi
          mkdir -p release_bundle
          cp -r .next release_bundle/
          for path in public package.json pnpm-lock.yaml next.config.ts; do
            if [ -e "$path" ]; then
              cp -r "$path" release_bundle/
            fi
          done
          tar -czf app.tar.gz -C release_bundle .

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-build
          path: app.tar.gz
          retention-days: 3

  deploy_aws:
    name: Deploy to AWS (release)
    needs: build
    runs-on: ubuntu-latest
    if: startsWith(github.ref, 'refs/heads/release/')
    env:
      AWS_HOST: ${{ secrets.HOST_STAGING }}
      AWS_USER: ${{ secrets.USER_STAGING }}
      AWS_TARGET_DIR: ${{ secrets.APP_DIR_AWS }}
      AWS_SERVICE: ${{ secrets.PM2_NAME }}

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: app-build
          path: .

      - name: Add SSH key
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_KEY_STAGING }}

      - name: Add host key
        run: |
          set -euo pipefail
          mkdir -p ~/.ssh
          ssh-keyscan -H "$AWS_HOST" >> ~/.ssh/known_hosts

      - name: Deploy (pm2)
        run: |
          set -euo pipefail
          if [ -z "$AWS_HOST" ] || [ -z "$AWS_USER" ] || [ -z "$AWS_TARGET_DIR" ]; then
            echo "Missing AWS_HOST/AWS_USER/AWS_TARGET_DIR secrets"; exit 1;
          fi

          scp app.tar.gz ${AWS_USER}@${AWS_HOST}:/tmp/app.tar.gz

          ssh ${AWS_USER}@${AWS_HOST} "AWS_TARGET_DIR='${AWS_TARGET_DIR}' AWS_SERVICE='${AWS_SERVICE:-app}' bash -se" <<'EOSSH'
            set -euo pipefail
            TARGET_DIR="${AWS_TARGET_DIR:-}"
            if [ -z "${TARGET_DIR}" ]; then
              echo "AWS_TARGET_DIR is empty"; exit 1;
            fi
            case "$TARGET_DIR" in
              "~"|"~/"*) TARGET_DIR="${HOME}${TARGET_DIR#\~}";;
            esac
            if ! command -v node >/dev/null 2>&1; then
              echo "Node.js is required on target host"; exit 1;
            fi
            if command -v corepack >/dev/null 2>&1; then
              corepack enable
              corepack prepare pnpm@9.15.1 --activate
            fi
            if ! command -v pm2 >/dev/null 2>&1; then
              echo "pm2 is required on target host"; exit 1;
            fi

            # 타임스탬프 기반 릴리즈 디렉토리 사용
            RELEASE_DIR="${TARGET_DIR}/releases/$(date +%Y%m%d_%H%M%S)"
            CURRENT_LINK="${TARGET_DIR}/current"
              
            mkdir -p "${RELEASE_DIR}"

            tar -xzf /tmp/app.tar.gz -C "${RELEASE_DIR}"
            cd "${RELEASE_DIR}"
            pnpm install --prod --frozen-lockfile

            # current 심볼릭 링크 업데이트
            ln -sfn "${RELEASE_DIR}" "${CURRENT_LINK}"
              
            # PM2는 current 링크 경로 사용
            cd "${CURRENT_LINK}"
            pm2 reload "${AWS_SERVICE}" || pm2 start npm --name "${AWS_SERVICE}" -- start
              
            # 오래된 릴리즈 정리 (최근 3개만 유지)
            ls -dt ${TARGET_DIR}/releases/* 2>/dev/null | tail -n +4 | xargs -r rm -rf || true
          EOSSH

```

### 2.4. CD 성공내역

<img width="2590" height="886" alt="image" src="https://github.com/user-attachments/assets/cbee7293-e1b6-47c5-9e09-6840c6e1d6d0" />

<img width="2590" height="886" alt="image" src="https://github.com/user-attachments/assets/95add079-7150-4172-97fc-6d0803e71de7" />

<img width="1952" height="200" alt="image" src="https://github.com/user-attachments/assets/f2855176-71a3-4f71-846e-e8014e0c5872" />

### 2.5. 트러블 슈팅 기록

**작업중 빈번한 pr과 merge**

프론트 CI작업부터 스테이징 CD작업을 진행하기까지 계속 github repository에 배포하여 actions가 돌아가는걸 실제로 테스트했다. 그러나 해당 방법은 한번 테스트를 해보는데 시간이 너무 오래걸리고, 개발환경에 지저분한 테스트 기록이 많이 남게되어 번거로웠다. 

개발환경과 버젼관리 환경을 분리하고 싶어 방법을 찾아보다 act라는 로컬테스트 방식을 알게되었다. 로컬에서 도커로 컨테이너를 띄워 github actions와 유사한 환경을 만들고, 여기에 명령어를 통해 실행해볼수있는 프로그램이었다. 원하는 브랜치에 원하는 트리거를 넣을수있었다. 

그래서 프론트 스테이징 서버 cd작업부터 로컬로 환경을 옮겨서 테스트하였고, 개발속도를 높일수있었다.

그러나 act사용과정에서 호환성문제를 마주했다.

완전한 actions runner환경이 아니고 유사한 환경을 구현한거다 보니 아티펙트 저장및 조회, ssh키인증방식에서 오류가 발생했다. 

1. 아티펙트 로컬 호환성 문제
    
    문제 1
    
    act는 컨테이너를 띄우고 job당 컨테이너하나를 사용하여 파이프라인을 처리한다. 그런데 각각의 job이 나뉘어 있다보니 로컬에 저장하는 아티펙트는 각 컨테이너가 분리되어있어 서로의 저장파일을 공유하지 못하는 상태가 되어버린다. 그래서 저장하고 해당파일을 가져다 배포하는 구조가 성립되지않았다. 
    
    문제 해결
    
    컨테이너가 분리되어있어서 생기는 문제였고, job한개당 컨테이너가 한개로 분리되는것이기때문에 기존에 문제없이 돌아가는 단계들(테스트,빌드 등등)을 따로 저장해두고 하나의 job에 모든 파이프라인 내용을 넣어 하나의 컨테이너에서 서로 아티펙트를 공유하도록 변경하였다. 이를 통해서 배포시나리오에서 아티펙트 사용 흐름을 테스트해볼수있었다.
    
    문제 2
    
    act는 로컬환경이다 보니 webfactory/ssh-agent@v0.9.0를 사용할수없었다. 이 방식은 우회해도 사용이 어려웠어서 어쩔수없이 github repository에서 ssh키를 webfactory/ssh-agent@v0.9.0로 인증해서 서버에 접속하는방법까지만 확인을 했다. 
    
    문제 해결
    
    그후 서버내부에서 배포하는 로직은 act에서 진행하였는데, 로컬환경에서만 ssh키를 직접 복사해서 접속하는 정석 방법을 사용해서 배포과정을 테스트했다. ssh부분은 이미 테스트가 완료된상태였으므로 로컬에 맞게 환경을 변경하였다. 배포 스크립트 내용은 실제 방식도 동일하게 유지하여 테스트를 했고, 빠르게 오류를 찾아가며 개발을 했다.
    

**배포 버져닝**

**문제점**

recreate로 배포하는 점, 버전에대한 기록이 서버내부에 남지않는 점이 문제점이었다. 깃헙에서는 release브랜치를 통해서 버젼관리를 할수있지만, 서버내부에 들어와서는 어떤버젼이 배포되고있는지 확인이 불가능했다. 

문제 해결

배포버젼을 관리하기 위해 release폴더에 타임스탬프를 기록하여 버젼을 관리했다. 언제 배포된 버젼이 최신상태인지 current라는 심볼릭링크를 걸어두고, 최신3개의 배포버젼만 볼수있도록 자동삭제하는 구조로 파이프라인을 구성하여 빅뱅배포에서도 나름의 버젼관리를 할수있는 구조를 만들었다.

/ \이스케이프경로오류 → 이스케이프 제거 및 폴더경로 절대경로로 변경
(작성진행중...)

# 4. FE Production Server CD

- 배포 서버는 GCP Compute Engine(VM) 환경이다

## 4.1. 러너 인증 방식

- GCP는 AWS처럼 **PEM 키(고정 SSH 키)** 기반 인증을 주 방식으로 쓰기보다,
    
    GitHub Actions 같은 외부 워크로드가 접근할 때 **WIF(Workload Identity Federation)** 를 통해 인증할 수 있다.
    
- WIF는 **서비스 계정 키(JSON) / PEM 같은 장기 비밀키 없이** GitHub가 발급하는 **OIDC 토큰**을 GCP가 검증한 뒤 **단기 자격증명**으로 교환해 사용하는 방식이다.
- 동작 원리
    1. GitHub Actions → OIDC 토큰 발급
        - GitHub가 워크플로 실행 시점에 OIDC ID Token(JWT) 을 발급한다.
    2. GCP STS → 토큰 교환(Token Exchange)
        - 발급된 OIDC 토큰을 GCP STS(Security Token Service) 로 전달한다.
        - STS가 토큰의 유효성(issuer/audience/조건 등)을 검증한 뒤,
            
            GCP에서 사용할 수 있는 federated token(중간 단계 단기 토큰) 을 반환한다.
            
    3. Service Account 대리(impersonation)
        - federated token을 기반으로 지정된 Service Account 권한으로 동작할 수 있는
            
            access token(단기) 을 발급받아 gcloud/API 호출에 사용한다.
            

## 4.2. 사전 설정

WIF를 사용하려면 GCP 측에 아래 구성이 필요하다.

### **4.2.1. Workload Identity Pool 생성**

- 외부 주체(GitHub Actions)의 신원을 받아들이는 **컨테이너** 역할
- 설정 항목
    - Provider 유형: **OIDC**
    - Provider ID 설정 및 **Issuer URL** 등록(GitHub OIDC)
    - **Attribute mapping/condition** 구성(예: 특정 repo/branch만 허용)

### **4.2.2. Security Token Service API 활성화**

- OIDC 토큰을 federated token으로 교환하기 위해 **STS API** 활성화가 필요하다.

### **4.2.3. Service Account 권한(IAM) 설정**

- Workload Identity Pool에서 온 주체가 특정 Service Account로 접속 할 수 있도록
    
    IAM 바인딩을 설정한다.
    
- 이후 해당 Service Account에 부여된 권한 범위 내에서 gcloud compute ssh/scp 등 배포 작업을 수행한다.

## 4.3. 주요 코드 및 코드 설명

- Auth to GCP

```yaml
name: Authenticate to GCP
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.GCP_SERVICE_ACCOUNT_EMAIL }}
          project_id: ${{ secrets.GCP_PROJECT_ID }}

```

     - Github Actions 러너가 GCP에 접근할 수 있게 해주는 단계
     - Github이 러너에게 OIDC 발급 → GCP STS 검증 → federated token 반환
     - federated token으로 gcloud에 사용할수 있는 access token을 준비해준다

- Set up gcloud

```yaml

- name: Setup gcloud
        uses: google-github-actions/setup-gcloud@v2

```
     - 러너에 gcloud 설치

- Force set active

```yaml

name: Force set active project (critical)
        shell: bash
        run: |
          set -euo pipefail
          gcloud config set project "${GCP_PROJECT}"
          echo "ACTIVE_PROJECT=$(gcloud config get-value project)"
          gcloud config list

```

- gcloud가 사용할 프로젝트를 강제해주는 역할
- gcloud가 다른 프로젝트를 대상으로 명령을 실행하는 것을 방지
- SSH to VM
    
    ```
     - name: SSH into VM (public IP) and run simple commands
            shell: bash
            run: |
              set -euo pipefail
              echo "Using project=${GCP_PROJECT}, zone=${GCP_ZONE}, instance=${GCP_INSTANCE}, user=${GCP_USER}"
              gcloud compute ssh "${GCP_INSTANCE}" \
                --project "${GCP_PROJECT}" \
                --zone "${GCP_ZONE}" \
                --quiet \
                --command "echo 'SSH_OK'; whoami; hostname; uname -a"
    ```
    

## 4.4. 트러블 슈팅

처음 배포를 시도했을 때 다음과 같은 에러 메시지를 받았다

```yaml
Run google-github-actions/auth@v2
Error: google-github-actions/auth failed with: gitHub Actions did not inject $ACTIONS_ID_TOKEN_REQUEST_TOKEN or $ACTIONS_ID_TOKEN_REQUEST_URL into this job. This most likely means the GitHub Actions workflow permissions are incorrect, or this job is being run from a fork. For more information, please see https://docs.github.com/en/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token
```

Github OIDC 토큰을 받아야 WIF 인증을 시작할 수 있는데, Github Actions가 이 Job 안에 OIDC 토큰 요청용 환경변수를 아예 주입하지 않았다는 에러 로그다

- `ACTIONS_ID_TOKEN_REQUEST_URL` / `ACTIONS_ID_TOKEN_REQUEST_TOKEN`  ← 환경변수를 주입해줘야하는데 주입하지 않음

**발생 이유:**

- OIDC 토큰 발급은 기본적으로 열려있지 않고, 워크플로우 안에 다음과 같은 코드가 있어야 한다

```yaml
permissions:
	# 토큰 발급 권한
  id-token: write
  # 워크플로우의 레포 읽기 권한
  contents: read
```

- 위 코드를 추가했더니 해당 오류는 해결됐다

# 5. BE CI (dev/staging/prod)

be cicd과정 간략기록

린트테스트 checkstyleMain → check

25버젼 빌드도구 호환안되는거 많다

최신버젼 다 찾아서 적용함 

jacoco, pmd와 spotbug dependency check선택이유 →check랑 다른거 불필요 개발자1명

코드스타일 , 패턴, 통합품질 불필요 → 개발자한명 / mvp개발중 속도중요

이후 docker로 전환시 소나큐브 도입 고려중

jacoco →백엔드 요청사항

pmd → gradle 9버젼→ 10넘어갈때 경고 → 주입방식 변경하여 해결

spotbug → 최신버젼으로 변경
