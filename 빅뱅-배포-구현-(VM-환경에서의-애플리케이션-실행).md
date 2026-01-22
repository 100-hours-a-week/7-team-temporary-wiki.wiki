# 1. Terraform 기반 인프라 구성 및 인스턴스 생성

### 1.1. IaC도구선정

해당 프로젝트에서는 Infrastructure as Code(IaC) 도구로 Terraform을 선택했다. 

Terraform을 선택한 이유는 다음과 같다.

- 향후 멀티클라우드 환경(GCP, AWS) 운영을 고려
- CSP 종족적인 IaC도구가 아닌, 여러 클라우드 환경을 동일한 방식으로 관리할수있는 도구 필요
- 단일 문법(HCL)을 통해 인프라 구조를 일관되게 유지 가능

이에대한 상세한 선정 근거는 [[M3.IaC문서](https://www.notion.so/M1-2efc0ff4ce3180e4bac1fb79200345cd?pvs=21)](https://www.notion.so/M1-2efc0ff4ce3180e4bac1fb79200345cd?pvs=21)에 정리해 두었다.

### 1.2. 배포환경 구성전략

**운영 서버 (Production)**

- **배포 환경**: GCP
- **배포 방식**: Terraform 기반 인프라 구성
- **스펙 기준**:
    - GCP E2-medium
    - [[설계 단계(1단계) – Big-Bang 방식 수작업 배포 설계](https://www.notion.so/M1-2efc0ff4ce3180e4bac1fb79200345cd?pvs=21)](https://www.notion.so/M1-2efc0ff4ce3180e4bac1fb79200345cd?pvs=21) 3.4인스턴스 스펙 선정

운영 서버의 스펙은 설계 단계에서 정의한 구조와 **완전히 동일한 사양**으로 선정하였다.

해당 사양을 유지한 이유는 설계 단계 문서에 명시되어 있다.

**스테이징 서버 (Staging)**

개발 및 테스트 용도로 별도의 **스테이징 서버를 구축**하였다.

- **배포 환경**: AWS
- **배포 방식:** Terraform 기반 인프라 구성
- **스펙기준:**
    - t3.small
    - 테스트용 서버이므로 프로그램이 돌아갈수있는 최소스펙을 산정하여 적용하였다.
- **목적**
    - Terraform **이중 환경(GCP / AWS) 관리 연습**
    - 개발 중 빠른 수정 및 반복 배포를 위한 환경 확보
    - 팀원 요청에 따라 운영 서버보다 **빠른 배포 속도 요구**
- **AWS 선택 이유**
    - 프론트와 백엔드측에서 개발서버 빠른 구축을 필요로함
    - 개발서버 CI/CD를 빠르게 적용하고 반복적으로 검증할 수 있는 환경이 요구됨
    - GCP는 운영 환경으로 채택하였으나,개발 환경까지 동일하게 구성할 경우 학습 및 설정에 따른 시간 소모가 큼
    - 제한된 일정 내에서 개발 환경을 신속히 구축해야 했기 때문에, 사용 경험이 있어 즉시 구성 가능한 AWS를 선택

### 1.3. 작업 수행 목록

- GCP CLI 설치 및 인증
- GCP 프로젝트 설정
- AWS CLI 설치 및 인증
- Terraform을 통한 인프라 초기화 및 배포
- GCP 인스턴스 접속
- SSH 키 기반 서버 접속 환경 구성

### 1.4. 작업 수행 과정(스테이징 서버 생략)
```bash


# gcloud 설치
brew install google-cloud-sdk

# 설치우 버젼 확인
gcloud version

# CP Cloud 프로젝트 생성후 GCP Oauth인증
gcloud auth login

# GCP Cloud 프로젝트 지정
gcloud config set project 'MOLIP-Project-ID' 

# 지정된 프로젝트 확인
gcloud config get-value project

# 테라폼 및 SDK 서비스 접근을 위해 ADC 설정
gcloud auth application-default login

# 테라폼 초기화
terraform init

# 인프라 배포
terraform apply
 
# 인스턴스 목록 조회
gcloud compute instances list

# SSH 접속
gcloud compute ssh 'Molip-Instance-Name' --zone=asia-northeast3-a


```

### 1.5. 테라폼으로 인스턴스 생성 완료
<img width="941" height="884" alt="iji" src="https://github.com/user-attachments/assets/4642bc8e-272e-4d68-9236-c2fae7bf5463" />



### 1.6 트러블 슈팅 기록
**서브넷 CIDR 설정 오류로 인한 외부 접속 실패**

테라폼을 이용하여 gcp 인스턴스를 생성한 이후, 외부 IP가 정상적으로 할당되었음에도 불구하고, 다음과 같은 문제가 발생하였다.

- VM인스턴스 생성 : 정상 / 외부 IP : 존재
- 그러나 SSH 및 외부접속 : 모두실패

원인은 테라폼으로 생성한 네트워크 구성중 서브넷의 CIDR블록 설정이 잘못되어있었다. 

ip_cidr_range = “0.0.0.0”

이 설정은 유효한 CIDR 형식이 아니고, 실제 네트워크 대역을 의미하지 않는다. 

서브넷 CIDR을 0.0.0.0/0로 변경하여 테라폼을 다시 적용했고 문제를 해결했다. 

하지만 생각해보니 0.0.0.0/0을 설정하는것도 위험하다. 전셰게 모든 네트워크 대역을 허용한다는 의미인데, 출처를 제한하지 않고 완전개방상태가 되어 편의성이 높지만, 보안위험이 높다.

그래서 nginx설정과 log를 확인했을때, 불특정대상이 네트워크 접근시도를 하는 로그가 나타났다. 

무차별대입공격(ssh 로그인시도, 봇넷기반 패스워크 크래킹등) 위험이 존재한다고 생각되었다.


# 2. 인스턴스 환경설정 및 패키지 설치 (로이)

인스턴스 생성 후 백엔드, 프론트엔드 및 서버 운영에 필요한 패키지를 설치했다

- java (v 25.0.1)
- redis (v 8.0.5)
- mysql (v 8.0.44)
- node (v 22.22.0)
- npm
- pm2
- git
- nginx

### 2.1. 결과 사진

<img width="955" height="406" alt="iiiiiii" src="https://github.com/user-attachments/assets/06f14956-6279-4b4e-8e8a-e339b1c0b421" />

### 2.2. 패키지 설치 이유

- Java / Redis / MySQL은 백엔드 담당자와 필요한 버전을 사전에 협의한 뒤 설치했다.
- Node.js 역시 프론트엔드 담당자에게 권장 버전을 확인한 후 설치했다.
- Git은 원격 레포지토리에서 코드를 내려받고 버전 관리를 하기 위해 설치했다.
- Nginx는 단일 인스턴스 아키텍처에서 들어오는 사용자 요청을 경로 기반으로 라우팅(Reverse Proxy)하기 위해 설치했다.

추가로 PM2는 각 애플리케이션을 백그라운드에서 실행하고 프로세스를 관리하기 위해 사용했다. 다만 위키 작성 시점에서 돌아보면, 별도의 패키지 없이 사용할 수 있는 Linux 기본 서비스 관리 도구인 systemd로도 충분히 운영이 가능했을 것으로 보인다. 당시에는 프론트엔드와 백엔드가 즉시 개발 / 테스트할 수 있는 실행 환경을 빠르게 마련해야 하는 상황이었고, 그 과정에서 systemd 기반 운영까지 충분히 검토할 여유가 부족해 PM2를 선택했다.

# 3. FE 배포 / 배포스크립트

### 3.1. 개요

Frontend(Next.js) 애플리케이션을 대상으로  **스테이징 서버와 운영 서버에 직접 접속하여 수작업(Big-Bang) 방식으로 배포** 를 수행하였다.

### 3.2. 환경분리

구분 | 스테이징 | 운영
-- | -- | --
목적 | 개발 검증 | 실제 서비스
클라우드 | AWS | GCP
배포 대상 | FE 스테이징 서버 | FE 운영 서버
배포 트리거 | 개발/검증용 | 최종 배포
안정성 기준 | 빠른 수정 우선 | 안정성 최우선

### 3.3. 환경 분리 이유

- 개발중 코드 변경 사항을 운영환경에 직접 반영하지 않기위함
- 기능 검증 및 배포 테스트를 사전에 수행하기 위함
- 운영 장애 발생 가능성을 최소화하기 위함

### 3.4. 작업수행 목록

- fe 코드 클론
- pnpm 빌드
- pm2 실행

### 3.5. 작업수행 과정(스테이징 생략)

```bash

# 폴더생성
sudo mkdir fe

# 폴더 이동
cd fe

# 레포지토리 클론
git clone https://github.com/100-hours-a-week/7-team-temporary-fe.git

# 빌드
pnpm install
pnpm run build

# 서비스 실행
pm2 start npm --name molip-fe -- start

# 상태확인
pm2 status

```

### 3.6. 배포 상태 확인

<img width="2554" height="320" alt="image" src="https://github.com/user-attachments/assets/86b30168-126d-430a-a57e-7f80e3f0e8cd" />

<img width="2000" height="1026" alt="image" src="https://github.com/user-attachments/assets/00461b1b-3728-45de-b498-bdb072a3ed3e" />

### 3.7. 트러블 슈팅 기록

npm과 pnpm의 차이를 몰라 조금 방황했다. 큰이슈는 없었다.


# 4. BE 배포 / 배포스크립트

### 4.1. 개요

Backend(spring) 애플리케이션을 대상으로  **스테이징 서버와 운영 서버에 직접 접속하여 수작업(Big-Bang) 방식으로 배포** 를 수행하였다.

자동화된 CI/CD 이전 단계로,

서버 환경에서 애플리케이션을 직접 빌드하고 실행하는 전체 배포 흐름을 확인하는 것을 목표로 하였다

### 4.2. 환경분리

3.2 의 환경분리 항목 확인

### 4.3. 작업수행 목록

- backend 코드 클론
- gradle 기반 애플리케이션 빌드
- pm2기반 jar 파일 실행

### 4.4. 작업수행 과정(스테이징 생략)

```bash

# 폴더생성
sudo mkdir be
cd be

# 레포지토리 클론
git clone https://github.com/100-hours-a-week/7-team-temporary-be.git

# 빌드
./gradlew clean bootJar

# 서비스 실행
pm2 start java --name molip-be -- -jar build/libs/server-0.0.1-SNAPSHOT.jar


# 상태확인
pm2 status

```

### 4.5. 배포상태 확인

<img width="2554" height="320" alt="image" src="https://github.com/user-attachments/assets/52f3f569-1b44-4d32-b20a-945b77235bcb" />

### 4.6 트러블슈팅 기록

**Backend 빌드 실패 및 Java 버전 차이로 인한 실행 오류**

Backend(Spring Boot) 애플리케이션을 운영 서버에 배포하는 과정에서 로컬 개발 환경에서는 정상적으로 빌드 및 실행되었으나, 배포 환경(GCP 서버)에서는 **빌드 및 실행 과정에서 오류가 발생**하였다.

**문제 상황**

백엔드 개발자는 개발환경에서 **Java 25 환경**을 사용하고 있었으며, 문제가 없었지만 운영서버에서 빌드시에는 애플리케이션 실행 시 main 메서드를 찾지 못한다는 오류가 발생하였다.

```java
Error:Main method not foundinclass ...
```

**원인분석**

- Java 25에서는 일부 최신 문법 사용이 가능
- 로컬 환경에서는 IDE 또는 실행 환경에서 자동으로 처리됨
- 그러나 서버 실행 시 java -jar 방식에서는 표준 JVM Entry Point 규칙을 엄격히 적용
- `void main(String[] args)` 형태의 메서드는 JVM 실행 기준에서 정식 진입점으로 인식되지 않음

**조치**

메인 클래스의 진입 메서드를JVM 표준 규격에 맞게 수정하였다.

```java

# 수정 전
void main(String[] args) {
    SpringApplication.run(Application.class, args);
}

# 수정 후
public static void main(String[] args) {
    SpringApplication.run(Application.class, args);
}

```

**결과**

- 운영 서버 환경에서 정상적으로 애플리케이션 실행

**배운점**

- 로컬 개발 환경과 서버 실행 환경은 동작 방식이 다를 수 있다. (로컬 ≠ 실행
- JVM은 java -jar 실행 시 표준 Entry Point 규칙을 엄격히 적용한다.
- 최신 Java 버전의 문법 지원 여부와 실제 배포 환경 동작은 별도로 검증이 필요하다.

환경 차이에 따른 배포 실패 가능성을 사전에 인지할 수 있었으며,  CI/CD 환경 구성 시 동일 문제를 방지하는 기준을 세우는데 참고가 되었다.


# 5. 리버스 프록싱 + 도메인구매 + SSL / DNS

### 5.1. 개요

하나의 인스턴스에 프론트와 백엔드를 동시에 배포하고난후 다음과 같은 문제가 발생하였다.

- Frontend와 Backend가 서로 다른 포트를 사용
- 외부에서 직접 포트로 접근해야 하는 구조
- 도메인 기반 접근 및 HTTPS 적용 불가

이를 해결하기 위해 **웹 서버를 통한 Reverse Proxy 구조를 도입**하였다.

### 5.2. 웹서버 Nginx선정이유

여러 웹 서버중 nginx를 선정한 이유 및 비교 분석은

[[설계 단계 — Big-Bang 배포 4. 웹 서버 선정 문서](https://www.notion.so/M1-2efc0ff4ce3180e4bac1fb79200345cd?pvs=21)](https://www.notion.so/M1-2efc0ff4ce3180e4bac1fb79200345cd?pvs=21)에 상세히 작성되어 있다.

### 5.3. 작업수행 목록

- Reverse Proxy 구성
- 도메인 구매 및 연결
- DNS 및 SSL(HTTPS) 적용

### 5.4. 작업수행 과정(스테이징 생략)

**리버스 프록시 설정**

요청 경로 | 전달 대상
-- | --
/ | Frontend
/api | Backend

**nginx.conf 파일**

<img width="1538" height="732" alt="image" src="https://github.com/user-attachments/assets/804a858e-7e9d-4e62-af9a-c38dfdf91389" />

**도메인 구매**

서비스 이름이 Molip이고, 취준생 일정관리를 도와주는 앱이기에 molip.today라는 도메인을 구매하였다.

- 운영서버 : molip.today
- 스테이징 : {staging주소}.molip.today

구매한 도메인을 각 서버의 공인 IP와 매핑하였다.

- 운영 서버 → GCP 인스턴스 외부 IP
- 스테이징 서버 → AWS EC2 외부 IP

<img width="1862" height="978" alt="image" src="https://github.com/user-attachments/assets/f26dd9c9-de36-4488-ab70-90f9d88e859d" />

**SSL설정 , DNS연동**

Certbot과 Let’s Encrypt를 통해 무료 SSL인증서를 발급받았다.

```bash

# ssl 인증서 적용
sudo certbot --nginx

```

<img width="1676" height="1518" alt="image" src="https://github.com/user-attachments/assets/79588bd7-c89d-4c3e-930c-846849302953" />


### 5.5 적용상태확인

<img width="2762" height="1282" alt="image" src="https://github.com/user-attachments/assets/dc358ef1-618f-48df-98d9-6f7e36802621" />


### 5.6 트러블 슈팅 기록

문제상황은없었지만, 리버스 프록시, ssl인증서, dns적용시 한번에 했을경우 에러 추적이 어려울것을 미리 예상하여 3단계(리버스적용확인 → ssl인증서 적용 확인 → dns 적용) 순서로 분류하여 작업을 하였다. 덕분에 문제가 크게 없었고, 오류가 어디서 발생했는지 빠르게 찾을수있었다.

# 회고

이번 마일스톤을 진행하면서 기술적인 구현보다도 스스로의 작업 방식에 대해 많이 돌아보게 되었다. 팀원들의 요청이 몰리는 상황에서 급하게 대응하다 보니, 이전에 사용해봤던 기술을 우선적으로 선택하려는 습관이 드러났다. 1단계 설계 문서를 기준으로 작업을 진행하려고 했지만, 일정이 촉박한 순간에는 깊게 고민하지 않고 넘어가려 했던 부분이 분명히 있었다. 문서화를 하는 과정에서 그 빈약함이 들어났고, 기술 선택은 목적과 구조를 기준으로 이루어져야 한다는 점을 다시 인식하게 되었다. 앞으로는 각 기능마다 왜 이 기술을 선택했는지 스스로 설명할 수 있는 기준을 반드시 세운 뒤 작업을 진행해야겠다고 느꼈다.

또한 마일스톤을 세부적인 작업 단위로 나누지 않고 전체 흐름만 바라본 채 작업을 진행하면서 시간 관리에 많은 어려움을 겪었다. 어느 작업에 얼마나 시간이 소요되는지, 하루에 실제로 사용할 수 있는 시간이 어느 정도인지에 대한 인식이 부족하다 보니 끝이 보이지 않는 작업에 계속 시간을 쓰게 되었고, 그 결과 일정 지연이 반복되었다. 이러한 문제를 인지한 이후 팀원들과 함께 작업 트래커를 만들었고, 마일스톤을 작은 단위의 Task로 분리하고 각 작업의 소요 시간을 가늠하는 방식으로 작업 구조를 개선하기로 하였다. 단순히 오래 앉아 있는 것이 아니라 계획된 범위 안에서 작업하는 것이 중요하다는 점을 체감했다

문서화 방식에 대해서도 반성할 점이 많았다. 매주 금요일에 문서화를 하기로 약속했지만, PL미팅 이후 빠르게 정리를 하게되었고, 3일밖에 안지났지만, 그럼에도 이미 수행한 작업의 세부 맥락을 상당 부분 잊어버린 상태가 되었다. 이 경험을 통해 하루가 끝날 때 그날 했던 작업과 판단을 간단하게라도 회고로 남기기로 규칙을 수정하였다

이번 마일스톤은 단순히 배포를 완료했다는 결과보다, 왜 자동화가 필요하고 왜 설계와 기록이 중요한지를 몸으로 이해하게 된 단계였다. 다음 마일스톤에서는 이번에 드러난 문제들을 바탕으로 기술 선택의 근거를 명확히 하고, 작업 단위를 구조화하며, 반복되는 작업은 자동화 대상으로 인식하는 방향으로 개선해 나갈예정이다.
