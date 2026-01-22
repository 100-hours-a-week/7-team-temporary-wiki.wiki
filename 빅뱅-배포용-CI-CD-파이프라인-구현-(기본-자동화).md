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

