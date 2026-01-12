# 0. 개요
## 0.1. 적용 범위
- 프론트엔드
- 백엔드 
- AI
## 0.2. 환경 범위
- staging: 
    - 통합 테스트/검증이 목적 -> need: 빠른 배포
    - develop -> release 브랜치로 머지할때
- Production:
    - 안정성이 목적 -> need: 승인 기반 배포 + 강력한 롤백 논리
## 0.3. Git 브랜치 전략
- feature/*: 기능 개발
- develop: 기능 통합 (스테이징 배포 대상)
- release/*: 릴리즈 후보 묶음 (검증, 통합 테스트)
- main: 운영 브랜치 (운영 배포 대상)
- hotfix/*: 운영 긴급 패치
## 0.4. Continuos Delivery vs Continuos Deployment
두가지 언어는 상호 교환하여 사용한다

두 가지 모두 파이프라인의 추가 단계를 자동화하는 것인데, 차이는 얼마나 자동화 되는지다

### 0.4.1. Continuous Delivery (지속적 제공)

- 변경된 코드다 자동으로 배포될 준비가 된다
- 테스팅과 스테이징은 자동화 돼있다, 하지만 운영 서버에 배포되는 것은 수동 허가가 있어야한다
- 수동으로 게이트 키핑하여 더 안전하다
- 언제 배포할지를 팀 단위에서 컨트롤할 수 있다
- 수동 롤백 전략 → 롤백이 더 까다로울 경우가 많다 (DB 마이그레이션 등)
- 보통 배포 빈도수가 주 단위 이상으로 있음 (자주 배포하지 않음)

### 0.4.2. Continuous Deploy (지속적 배포)

- 변경된 코드가 자동으로 서버에 배포된다 (승인 필요 없음)
- 배포에 모든 프로세스가 자동화돼있다
- 수동 검증 단계가 없어 위험도가 지속적 제공 보다는 높다
- 탄탄한 자동 테스트로 리스크를 줄일 수 있다
- 지속적 제공 보다 빠른 배포를 할 수 있다
- 빠르게 배포해야되는 상황, 그리고 테스트 커버리지가 잘 돼있는 팀에 적합하다
- 하루에 여러번 배포를 하는 상황에 많이 사용한다
# 1. CD 도입 이유
## 1.1. 현제 배포 방식의 문제점
- 프론트엔드, 백엔드, AI 파트 담당이 클라우드 서비스 배포  경험이 없다
    - 클라우드 인원 두명이 배포 요청이 올때 마다 배포를 해줘야하는 번거로움이 생긴다
- 휴먼 에러 가능성이 높다
    - CD가 도입되지 않은 시점에서 배포 과정은 다음과 같다:
        - git pull -> buiild -> 서버 가동
    - 이러한 과정은 다음과 같은 에러를 발생 시킬수 있다:
        - 잘못된 브랜치에서 pull
        - 환경 변수/설정 파일 누락
        - 명령 순서 실수
        - 다른 서버에 배포 
- 배포 절차가 표준화 돼있지 않다 -> 재현성이 떨어진닫
    - 장애 발생시 어떤 시점에 무엇이 바뀌었는지 추적이 느려지고 원인 파악이 늦어진다
- 배포하기가 부담스러워진다
    - 릴리스가 길어지고 변경사항은 계속 쌓인다
    - 테스트 범위가 커진다
    - 장애 원인 후보가 많아진다 
    - 롤백 판단이 어려워진다
- 배포 실패시 복구가 느리다
    - 수동 배포 중 실패시, 사람이 이전 버전을 찾아 되돌리는 과정이 필요하다
    - 장애 시간이 길어지며, UX가 안 좋아질것이다
## 1.2. CD 도입 기대 효과
- 배포 과정 표준화 및 자동화: 누가 배포해도 결과가 동일해진다
- 휴먼 에러 최소화: SSH 접속, 명령 순서, 브랜치 착각 같은 실수 제거
- 배포 리스크 감소: 운영 배포는 승인 기반으로 통제, 배포 실패 시 자동 롤백
- 배포 후 품질 확인 자동화: 지표 감시 기반으로 성공 여부 판단
## 1.3. 도입 범위 결정
- Staging은 빠른 검증이 목적이다
    - release 브랜치에 머지 시 자동 배포(continuous deployment)진행
- Production은 안정성이 목적이다
    - main 머지 시도 하면 승인 기반 배포(continuous delivery)진행
# 2. 배포 전략 
## 2.1. 스테이징 서버
### 2.1.1. Continuous Deployment 적용
스테이징의 목적은 통합 테스트/검증이며, 빠른 피드백 루프가 핵심이다
- release 브랜치에 머지된 통합 결과를 즉시 확인해야 버그/통합 이슈를 빠르게 찾을 수 있다
- 수동 배포는 병목이 된다
    - 배포 경험이 클라우드 인원에게 집중되면 배포 요청이 쌓이고 협업 속도가 느려진다
- 스테이징은 운영 서버처럼 트래픽이 없다
    - 사용자가 없으니 운영 서버 만큼 검증이 중요하지 않다
### 2.1.2. 배포 전략 선정 및 근거
**최종 선정: Recreate 방식**
- 스테이징에서는 무증단 배포의 이점이 작다
- 무중단 배포를 적용하면 복잡도및 리소스 비용이 커진다
- 트래픽이 없기 때문에 무중단의 UX 이점이 없다
- 단일 인스턴스에서의 포트 스위칭은 평소보다 2배의 리소스를 점유한다
- 스테이징은 안정성보다 속도가 우선이므로 단순하고 빠른 방식이 좋다
## 2.2. 운영 서버 배포 전략
### 2.2.1. 현제 상황
현제 우리 서비스는 단일 인스턴스를 사용하고 있다, 무중단 배포를 진행하기 위해서는 포트 스위칭 기법을 활용해야한다
- 블루(포트 번호 8080)가 트래픽을 처리하는 동안
- 그린(포트 번호 8081)을 같은 인스턴스에 가동
- Nginx upstream을 green으로 전환하여 트래픽을 스위칭한다
- 문제가 있으면 즉시 Blue로 되돌려 롤백한다
### 2.2.2. Continuous Delivery 적용
운영은 사용자 영향이 크디 때문에 승인 기반 배포를 적용했다
- 운영 배포는 장애가 발생하면 사용자 UX가 크게 감소한다
- 배포 과정 중 또는 후에 장애 발생 시 바로 조치할 수 있게 실시간 모니터링이 필요하다
### **2.2.3. 배포 전략 선정 및 근거**

**프론트엔드**

- Recreate 방식 사용
- 근거
    - 프론트엔드는 교체 시간이 짧다 (빅뱅 수작업 배포 설계 6.4.1. 에서 50초 예상)
    - 사용자에게 미리 공지 후 트래픽이 가장 적은 시간에 업데이트를 진행하면 UX도 크게 나빠지지 않는다
    - 서비스 3개 전부 무중단 배포를 하면, 자원 비용이 부담된다

**AI**

- Recreate 방식 사용
- 근거
    - 사용자 핵심 플로우에 직접 걸려있지 않아 무중단 배포가 필요 없다
    - AI는 비동기 처리를 하고 사용 빈도가 백엔드 API 만큼 높지 않다
    - AI가 배포되는 시간에 "사용자 Task 자동 배치해주기" 외에는 다른 기능들은 다 사용할수 있다
    - 사용자에게 미리 공지 후 트래픽이 가장 적은 시간에 업데이트를 진행하면 UX도 크게 나빠지지 않는다
    - 서비스 3개 전부 무중단 배포를 하면, 자원 비용이 부담된다

**백엔드**

- Blue Green 방식 선정
- 근거
    - 재기동 시간이 오래 걸릴 수 있다 (대략 11.8분)
    - 인증/핵심 API 등 시스템의 주요 플로우다
    - 장애가 발생하면 롤백을 진행해야하는데, 블루-그린의 롤백 비용이 가장 저렴하다
- 진행 절차 요약
    1. Green 프로세스 가동 (8081 포트)
    2. Green 헬스체크 + 워밍업
    3. Nginx 업스트림 Green으로 전환
    4. 배포 직후 모니터링
    5. 모니터링 이상 있을 시 즉시 롤백

### 2.2.4. 백엔드 배포 전략 (블루-그린) 선정 과정

**배포 전략별 특징 조사**

- 카나리 배포는
    - 두 개의 서버를 가동
    - 하나는 구 버전, 하나는 업데이트 버전에 사용
    - 로드 밸런서를 사용해서 업데이트 버전에 부하를 조금씩 늘려가는 방식 (최신 버전이 모든 트래픽을 받을때 까지)
    - 일부 사용자에게 실험하는 방식
    - 초기에 버그나 이슈를 빠르게 발견할 수 있다
    - 소수긴 하지만, 사용자들이 버그를 경험하는 단점이 있다
- Red-Black
    - Red 가 안정적인 구버전
    - Black이 업데이트된 버전
    - Red가 모든 트래픽을 받고 있다
    - 다운타임 없이 black으로 전환하는게 목적이다
    - 블랙을 Red 와 동일한 환경에 미리 배포하여 대기 시킨다
    - 모든 트래픽을 black으로 향하게 한다, red는 종료된다
    - black에 문제가 있을시 롤백이 불가능하다
    - blue-green보다 나은점은
        - 비용 절감 (서버를 2개 띄워는 시간이 더 작음)
        - 운영단순성
    - 하지만 우리 서비스는 롤백이 굉장이 중요하다
- Blue-Green 배포
    - Red-Black과 동일하지만 롤백 기능이 추가된 형태다
    - Green으로 전환되었을 때 블루를 종료하지 않고 대기 시킨다
    - 그린에 문제 발생시 모든 트래픽을 다시 블루에게 전달한다
- Rolling 배포
    - 다중 인스턴스 혹은 컨테이너 환경에서 주로 사용되는 전략
    - 크케 in-place 방식이랑, side by side 방식으로 나뉜다
    - in-place (교체 방식)
        - 기존 버전이 있던 인스턴스에 새로운 버전을 업로드 하는 방식
        - 모든 인스턴스들을 순차적으로 새로운 버전으로 다시 가동 시킨다
    - side-by-side (동시 실행 방식)
        - 기존 인스턴스를 유지한체 새로운 버전을 병렬로 실행하는 방식
        - 새 버전의 인스턴스를 하나씩 추가하고 기존에 있던것을 하나씩 제거 해나가는 방식
        - 최종 상태는 기존 인스턴스가 다 제거되고 새 버전의 인스턴스만 가동되고 있는 상태다
- Shadow 배포
    - 블루-그린 배포 상태에서 트래픽을 블루 그린 모두에게 부여하는 방식이다
    - 블루의 응답은 사용자에게 보내고
    - 그린의 응답은 모니터링할때 사용된다
    - 코드의 안정성은 뛰어나겠지만, 유지하기 비싸고 배포까지 시간이 너무 오래 걸려서 우리 서비스와 맞지 않다고 판단했다

**타 배포 전략 제외 이유**

- 롤링 배포 제외 이유
    - 롤링 배포는 데이터베이스 스키마가 변경되면 데이터 마이그레이션 진행이 복잡하다
    - 롤릴 배포는 즉시 롤백하기 힘들다
    - 롤링 배포는 단일 인스턴스 아키텍쳐에 맞지 않는다
- 카나리 제외 이유
    - 카나리는 작은 단위의 기능들을 배포할때 적합하다
    - 우리 서비스는 배포 단위가 너무 크다 (v1→v2→v2 는 대형 업데이트다)
    - 따라서 사용자들이 경험할 오류의 단위가 너무 커질것을 예상되어 제외했다
- Red Black 제외 이유
    - 우리 서비스는 롤백이 굉장히 중요하다
    - 백엔드만 무중단 배포를 할거면, 블루-그린 배포를 진행하기 위한 자원은 충분히 있다고 판단했다
- 리크리에이트 제외 이유
    - 스프링 부트애플리케이션은 빌드하는데 시간이 오래 걸린다
    - 실행되는데 걸리는 시간이 대략 5.8 분 정도 나온다 (빅뱅 수작업 배포 설계 6.4.2. 확인)
        - 롤백을 해야하는 상황이면 실행을 총 두번 하기 때문에 11.6분(혹은 그 이상)이 걸릴 것을 예상한다
## 2.3. 장애 예측 및 해결 방안
### 2.3.1. 장애 예측 (백엔드 배포)
1. 리소스 2배 점유로 인한 OOM 및 성능 하락
    - Blue가 트래픽을 받는 동안 Green을 띄우면 CPU/메모리가 순간적으로 2배에 가까워질 수 있다
    - JVM/캐시 워밍업/클래스 로딩/JIT/커넥션 풀 초기화로 리소스가 급증할 수 있다
    - 최악의 경우 Linux OOM-Killer로 프로세스가 종료되거나 GC thrashing으로 지연이 급증한다
2. DB 공유자원 문제
    - Blue + Green이 동시에 DB 커넥션을 요구하면 커넥션 수가 순간 2배
    - Green이 워밍업 과정에서 대량 쿼리를 실행하면 운영 트래픽과 겹쳐 DB CPU/IO 증가 + 락 경합
    - 마이그레이션이 “양쪽 버전 호환”이 아니면 전환 순간 장애가 발생할 수 있다
3. Nginx reload 영향
    - graceful reload라 해도 keep-alive/업스트림 연결이 재구성되며 짧은 지연 증가가 생길 수 있다
    - 전환 순간 in-flight 요청이 섞이며 전환 순간만 오류가 발생할 수 있다
4. 포트/라우팅/헬스체크 실수로 인한 잘못된 스위칭
    - 그린이 완전히 기동/워밍업 전인데 스위칭하면 즉시 장애
    - 헬스체크 로직이 너무 단순하면 DB 연결 혹은 외부 의존성 미완료 상태에도 통과할수 있다
5. DB 롤백
    - 앱은 포트만 되돌리면 되지만
    - 배포 과정에서 스키마 변경이 있거나 데이터 포맥이 바뀌면 앱을 롤백해도 장애가 유지된다
### 2.3.2. 해결 방안 
1. 배포 전 체크
    포트 스위칭을 안전하게 하기 위해 다음과 같은 조건을 통과해야한다
    - 메모리 여유 기준 통과
    - CPU 여유 기준 통과
    - 디스크 여유 및 IO 폭증 방지
    - DB 여유 확인 
    - 피크 시간대 배포 차단
2. 리소스 상한 가드레일
    - -Xmx를 보수적으로 설정해 Green이 호스트 전체를 먹지 못하게 제한
    - 배포 구간에는 Green 커넥션 풀을 더 작게 시작
    - 블루/그린 공존 구간에는 반드시 양쪽이 동시에 동작 가능한 스키마만 허용
3. 헬스체크 강화
    - 단순 200 OK가 아니라, 최소한 아래를 포함
    - DB 연결 가능 여부
	- 필수 외부 의존성 접근 가능 여부
## 2.4. 릴리즈 트리거 규칙

| 대상 환경 | 트리거(브랜치 이벤트) | 자동화 범위 | 승인(Manual) | 의도 |
| --- | --- | --- | --- | --- |
| Staging | `develop` → `release/*` 머지 | CI + CD 자동 | X | 통합 검증을 빠르게 반복(continuous deployment) |
| Production | `release/*` → `main` 머지 | CI 자동 + CD는 승인 후 실행 | O | 운영 안정성 확보(continuous delivery) |
| Production(긴급) | `hotfix/*` → `main` 머지 | CI 자동 + CD는 승인 후 실행 | O | 장애/긴급패치 빠른 반영 + 통제된 배포 |


# 3. CD 파이프라인 흐름 설계
## 3.1. FE 파이프라인

<img width="895" height="101" alt="image" src="https://github.com/user-attachments/assets/2b5a3b81-192f-4462-afa0-c4dfa4a8bec2" />

1. 승인 (운영 환경만 진행 , 스테이징은 미진행)
2. 배포 대상 서버 접속(SSH)
3. preflight 체크 (CPU, 메모리 여유 체크) (운영 환경만 진행 , 스테이징은 미진행)
4. 리포지토리 업데이트(git pull)
5. 런타임 의존성 설치(npm ci or npm install)
6. 빌드(npm run build)
7. 기존 프로세스 중지 → 신규 프로세스 기동(PM2)
8. 실패 시: 이전 프로세스 재기동 (운영자 가 수동으로 이전 버전 배포)

**preflight 체크**
- 메모리:
    - node.js 서버는 부팅 시에 많은 메모리를 잡아 먹지 않는다 (대략 0.25GB)
    - 부팅 보다는 빌드 하는 데 더 많은 자원이 소모된다 (스케일이 큰 애플리케이션 6GB을 초과하는 경우도 있다)
    - 우리 서비스의 크기를 고려했을 때 높게 잡아서 대략 1GB를 예상한다
    - 우리 서비스는 유휴 상태일때 메모리 소모량이 1.55GB로 예상했고, 총 메모리는 4GB이며, 배포는 최대한 사용자 트래픽이 없는 시간대로 진행한다
    - 따라서 트래픽으로 인한 메모리는 거의 없을거라고 가정한다
    - 총 가용 가능한 메모리는 2.45GB(4-1.55)이고, 2.45GB를 부팅하는데 다 사용하게 허용하면 OOM이 발생할수 있으므로 값을 보수적으로 잡아야한다
    - 추후에 실제로 애플리케이션이 구현 되면 로컬에서 모니터링하며 실제 얼마나 많은 메모리를 사용하는지 테스트 해보고 더 정확한 값을 산출할 예정이다
    - 현제는 계획 상으로  MemAvailable >= 2GB로 제한을 걸어둘 예정이다 (메모리 사용량 50%)
- CPU:
    - CPU도 마찬가지로 빌드할 때 CPU를 집중적으로 사용한다
    - 빌드 구간에서 코어를 계속 태우는 배치 작업 성격이 많아서 그렇다 
    - 우리 서비스는 저트래픽 시간 대에 업데이트를 진행할 예정이다
    - CPU가 최대한 바쁘지 않을 때 업데이트를 진행해야한다
    - LoadAvg(1m && 5m)가 1 이하이고 CPU_5m_avg 가 60% 이하 일때  
        - LoadAvg는 최근 일정 시간 동안 CPU를 사용하려고 대기 중인 작업 평균 적으로 몇 개였는지 숫자로 나타낸 값이다
        - 우리는 코어가 2개이다, 서비스가 유휴 상태에 근접할 때 업데이트를 진행할 예정이어서 LoadAvg <= 1 과 같은 조건을 구상했다
        - CPU 사용량이 75%를 초과할 때 부터 시스템이 느려진다
        - 60% 보다 더 보수적인 값을 선택할 수 있었지만, 해당 시간에는 트래픽을 차단할 예정이어서 60%로 결정했다

**파이프라인 순서 이유**

- 무거운 작업을 하기 전에 지금 인스턴스가 작업을 안전하게 처리할 수 있는지 확인하기 위해 서버에 접속하고 preflight 체크를 먼저 진행한다
- 의존성이 변경될수 있으니 코드 최신화 (git pull) 부터 적용하고 의존성을 설치한다
- 빌드는 의존성이 있어야 돌아가니까 빌드 전 의존성을 설치한다
- 빌드가 마무리 되면, 기존 프로레스를 중지하고 새 프로세스를 시작해서 다운타임을 최소화한다

## 3.2. BE 파이프라인

<img width="773" height="244" alt="image" src="https://github.com/user-attachments/assets/c8afd86b-1090-4338-8ed1-205d8e9e79d0" />

1. 승인 (운영 환경만 진행 , 스테이징은 미진행)
2. 배포 대상 서버 접속 (SSH)
3. preflight 체크 (운영 환경만 진행 , 스테이징은 미진행)
    - MemAvailable (특정 임계치 이상인지 확인)
    - CPU 사용률 (특정 임계치 이하인지 확인)
    - 디스크 여유 
    - DB 커넥션 여유 
4. Green 가동 (4~7 단계: 운영 환경만 진행 , 스테이징은 미진행)
    - 커넥션 풀 축소, Xmx 보수적으로 세팅
    - pm2로 실행
5. Green 검증 및 워밍업 
    - 헬스체크 
    - 주요 API 미리 호출
6. 트래픽 전환
    - Nginx upstream 블루에서 그린으로 변경
    - nginx -t 로 설정 검증
    - nginx -s reload 로 graceful reload
7. 실패 시 롤백
    - Nginx upstream 그린에서 블루로 변경
    - Green 프로세스 종료
    - DB 변경이 있었으면 DB 롤백 필요 여부 판단

**preflight 체크**
- 메모리 체크
    - 스프링 부트는 애플리케이션은 프로세스 부팅 (기동, 워밍업) 구간에서 메모리 스파이크가 발생할 확률이 높다
    - 운영 배포는 Blue가 트래픽을 처리하는 동안 Green을 추가로 띄우는 구조이므로, 순간 메모리는 일시적으로 2배에 가까워질수 있다
    - preflight는 Green 기동 중 OOM-Killer/GC Thrashing 으로 블루의 영향을 주는 상황을 방지하기 위한 것이다
    - Green 프로세스가 호스트 전체 메모리를 잠식하지 않고, Green의 JVM 힙을 보수적으로 제한한다
        - -Xmx1024m(1GB) 수준으로 시작하고, 전환/안정화 이후 필요 시 재조정
    - 위 가정을 기반으로, Green 1개를 추가로 안전하게 띄우기 위한 여유 메모리를 보수적으로 잡는다
        - MemAvailable >= 2GB 일 때만 Green 기동을 허용한다
        - (근거) Green 힙 상한 1GB + JVM/네이티브/캐시/워밍업 오버헤드(0.5~0.8GB) + 안전 마진을 포함
    - 추후 실제 운영/스테이징에서 기동/워밍업 시점의 RSS/GC 로그를 모니터링하여 임계치를 재산출할 예정이다
- CPU 사용률
    - Green 기동 구간에서 CPU가 순간적으로 크게 사용될 수 있다
        - 초기 트래픽 워밍업(주요 API 선호출)로 인해 코어를 태우는 배치 작업 성격이 있음
    - Blue는 배포 중에도 운영 트래픽을 처리해야 하므로, FE보다 더 보수적으로 CPU가 한가한 상태에서만 배포를 시작해야 한다
    - 우리는 2 vCPU 환경이므로, 아래 조건을 모두 만족할 때만 Green 기동을 허용한다
        - LoadAvg(1m) <= 1.0 AND LoadAvg(5m) <= 1.0
        - CPU_5m_avg <= 50%
    - LoadAvg는 최근 일정 시간 동안 CPU를 사용하려고 대기(또는 실행) 중인 작업이 평균적으로 몇 개인지 나타내는 값이다
        - 2 vCPU 환경에서 LoadAvg가 2.0에 근접하면 “코어가 평균적으로 꽉 찬 상태”이며, 그 이상은 대기열이 발생하기 시작한다
        - 우리는 서비스가 유휴 상태에 근접한 시간에 배포할 계획이므로, 대기열이 거의 없는 수준(<= 1.0)으로 보수적으로 제한한다
    - CPU 사용률은 “지속 부하”를 보기 위해 5분 평균을 사용한다
        - 일반적으로 75% 이상이 지속되면 지연/큐 증가가 체감되기 쉬우므로, 배포 시점에는 그보다 낮은 50% 이하로 더 보수적으로 잡는다
- 디스크 여유
    - 빌드/로그/아티팩트 저장 과정에서 디스크가 부족하거나 I/O가 폭증하면 배포 시간이 늘어나고 장애 대응이 느려질 수 있다
    - 운영 단순화를 위해 다음 중 하나라도 만족하지 않으면 배포를 차단한다
        - 디스크 여유 공간 >= 3GB
- DB 커넥션 여유
    - Blue+Green이 동시에 DB 커넥션 풀을 확보하므로, 배포 순간 DB 커넥션 요구량이 일시적으로 증가한다
    - preflight에서 “현재 커넥션 수 + Green 예상 커넥션 수”가 DB 상한을 넘지 않는지 확인한다
    - Green은 초기에는 커넥션 풀을 더 작게 시작(예: Blue의 50% 이하)하여 DB 부담을 낮춘다
    - 현재 DB 커넥션 수 <= (DB max_connections * 60%) 이고, 남은 커넥션 >= Green 풀 크기일 때만 배포 진행

**파이프라인 순서 이유**
- 배포 중에도 Blue가 트래픽을 처리하므로, 가장 먼저 preflight로 “지금 Green을 추가로 띄워도 안전한 상태인지” 확인한다
- 코드 최신화(git pull) → 빌드 → Green 기동 순으로 진행해야, 잘못된 버전 배포/불필요한 재기동을 줄일 수 있다
- Green을 먼저 기동한 뒤 헬스체크/워밍업을 수행해 실제로 동작 가능한 상태를 만든 다음에만 트래픽 전환(Nginx upstream 변경)을 수행한다
- 전환 직후 지표/로그를 모니터링하고, 이상 징후가 있으면 즉시 Blue로 되돌릴 수 있도록(롤백 비용 최소화) Blue 프로세스를 유지한다

## 3.3. AI 파이프라인

<img width="778" height="87" alt="image" src="https://github.com/user-attachments/assets/9a9c99d4-7fed-44de-b3f4-5879c7d2aec2" />

1. 승인 (운영만)
2. 배포 대상 서버 접속 (SSH)
3. preflight 체크 (CPU, 메모리 여유 체크, 디스크 여유 공간)
4. 리포지토리 업데이트(git pull)
5. 의존성 설치 
6. 기존 프로세스 중지 → 신규 프로세스 기동

**preflight 체크**
- 메모리:
    - AI는 FastAPI 서버로 부팅 자체는 큰 메모리를 점유하지 않을것 으로 예상한다 (별도의 AI 모델을 가동중인것 도 아님)
    - 따라서 다른 프로세스 보다는 여유롭게 MemAvailable >= 1.5GB로 진행할 예정이다
- CPU: 
    - CPU도 메모리와 비슷한 개념으로 CPU_5m_avg 가 60% 이하 일때 진행할 예정이다
- 디스크 여유공간:
    - AI는 배포 시 대용량 의존성 설치가 존재하기 때문에 디스크 여유공간이 부족하면 배포 실패 가능성이 커진다 
    - 다음 조건을 만족하지 않으면 배포를 사전에 차단한다
    - 루트 파일시스템 볼륨 < 80%
    - 디스크 여유 공간 >= 3GB

**파이프라인 순서 이유**
- 무거운 작업(의존성 설치/모델 로딩/재기동)을 하기 전에, 현재 인스턴스가 이를 안전하게 처리할 수 있는지 확인하기 위해 SSH 접속 후 preflight 체크를 먼저 진행한다
- 코드 최신화(git pull) 후 의존성을 설치해야, 배포 대상 버전과 정확히 일치하는 런타임을 구성할 수 있다
- 의존성 설치가 끝난 뒤 프로세스를 교체해야, 종료는 했는데 신규 프로세스가 뜨지 않는 상황을 줄일 수 있다 (의존성 설치 안돼있으면 프로세스 실행 불가능)
- 신규 프로세스 기동 후 헬스체크를 통과한 것을 확인해야 배포 성공으로 판단할 수 있다


# 4. 실패 대응 및 롤백 전략

## 4.1. 실패 유형 정의 
| 구분    | 발생 시점         | 특징                  |
| ----- | ------------- | ------------------- |
| 빌드 실패 | 배포 이전 (CI 단계) | 사용자 영향 없음, 자동 차단 가능 |
| 지표 악화 | 배포 이후 (운영 단계) | 사용자 영향 발생 가능, 판단 필요 |


### 4.1.1. 빌드 실패

CI 단계에서 애플리케이션이 정상적으로 빌드 또는 테스트를 통과하지 못한 상태

**발생 예시**
- 컴파일 오류
- 테스트 실패
- 의존성 충돌
- 환경 변수 누락
- 빌드 스크립트 오류

**대응 전략**
배포를 하지 못하게 막는다.
배포를 진행하지 않은 상태이기때문에, 즉시 해결해야할 문제는 없다.

### 4.1.2. 지표 악화

배포는 완료되었으나, 운영 지표가 정상 범위를 벗어나 서비스 안정성이 훼손된 상태

**발생 예시**
- 5xx 오류율 증가
- API 응답 지연 급증
- 헬스체크 반복 실패
- 핵심 비즈니스 플로우 실패
- 데이터 무결성 오류 발생


**대응 전략**
| 단계 | 내용                       |
| -- | ------------------------ |
| 감지 | 모니터링 지표 또는 수동 확인         |
| 판단 | 7.1.1 롤백 / 완화조치 대상 기준 적용 |
| 분기 | 기능 비활성화 / 롤백 여부 결정       |
| 조치 | 7.2 롤백 시나리오 수행           |

<br>

# 5. 롤백 절차와 설명

### 5.1.1. 롤백 / 완화조치 대상

| 조치 대상 | 이유 | 측정방법 |
| --- | --- | --- |
| 오류율 임계값 초과 | 기능이 실패하고 있음을 직접적으로 의미 | - 서버 로그 내 5xx 응답 증가<br>- 동일 API 에러 반복 발생<br>- 정상 대비 명확한 실패 빈도 증가 |
| 지연시간 증가 | 실패는 아니지만 사용자 경험이 붕괴되는 초기 신호 | - 주요 API 수동 호출(curl)<br>- 배포 전 대비 체감 지연 급증<br>- 응답이 지속적으로 1초 이상 소요 |
| 헬스체크 연속 3회 실패 | 시스템 생존 문제 | - 헬스체크 엔드포인트 실패<br>- 프로세스 비정상 종료<br>- DB 등 필수 의존성 연결 실패 |
| 핵심 비지니스 로직 오류 | 지표가 정상이어도 서비스는 실패한 상태 | - 핵심 사용자 시나리오 직접 수행<br>- 필수 플로우 실패 확인 |


### 5.1.2. 복구 소요시간 및 그에 따른 조치

| 소요시간 | 상세 조건 | 조치 |
| --- | --- | --- |
| 10분 이내 해결 가능 |  | - Hotfix 또는 기능 비활성화 |
| 10분 이내 해결 불가능 | - 재배포 없이 문제 기능 비활성화 가능<br>- 기능 비활성화 후 오류율, 지연시간 정상 회복<br>- 데이터 무결성에 영향 없음<br>- 핵심 비즈니스 플로우 유지됨 | - 문제 기능 비활성화 상태로 운영 지속<br>- 후속 배포에서 수정 처리 |
|  | - 기능을 비활성화해도 오류, 지연 지속<br>- 데이터 손상 가능성 존재<br>- 기능 비활성화 자체가 재배포 요구<br>- 핵심 비즈니스 플로우 차단<br>- 사용자에게 잘못된 상태가 이미 노출됨 | - 즉시 애플리케이션 또는 데이터베이스 롤백 |

- **10분 기준 산정**
  - 인지: 2분
  - 상황 파악 / 가설 수립: 3분
  - 조치 실행 / 영향 차단: 5분

- 사람이 개입 가능한 최소한의 시간이라고 판단
- 우선순위는 **기능 비활성화 > 애플리케이션 롤백 > DB 롤백** 순으로 고려


### 5.1.3. (데이터베이스 변경시) DB복구 필요 여부 판단
변경유형 | 기존데이터 영향 | DB복구 필요 여부 | 판단근거
-- | -- | -- | --
테이블 생성 | 없음 | X | 기존데이터 미변경
컬럼추가(nullable) | 없음 | X | 기존row 영향없음
인덱스 추가 | 제한적 | X | 조회성능 차이
인덱스 삭제 | 없음 | X | 조회성능 차이
컬럼 타입변경(확장) | 낮음 | 조건부 | 데이터 손실 없을경우
컬럼 타입 변경(축소) | 있음 | O | 데이터 손실 가능
컬럼 삭제 | 있음 | O | 기존데이터 영구손실
테이블 삭제 | 있음 | O | 기존데이터 영구손실
제약조건 추가 | 있음 | O | 기존데이터 무효 가능

## 5.2. 롤백 시나리오

### 5.2.1. 애플리케이션 롤백

1. 롤백 대상 커밋 확인
2. 이전 커밋으로 코드 복원
3. 빌드
4. 기존 서비스 중지
5. 이전 버전 재기동
6. 로그 및 헬스체크 확인

### 5.2.2. (롤백x) 기능비활성화

1. 설정값 또는 플래그 변경
2. 기능 비활성화
3. 로그 및 지표 안정화 확인

### 5.2.3. 애플리케이션 + DB 롤백

1. 서비스 중지
2. DB 백업 파일 확인
3. DB 복구 수행
4. 애플리케이션 이전 버전 배포
5. 신규 배포 이후 생성 데이터 후처리
6. 정합성 확인 및 헬스체크

# 6. 모니터링 전략

## 6.1. 모니터링 도입 목적
- 배포 직후 이상 징후의 조기 탐지
- 롤백 판단 기준을 정성 → 정량 지표로 보완
- 운영 인력이 적은 MVP 단계에서 사람의 감시 비용 최소화
- CI/CD → 배포 → 운영 상태를 하나의 흐름으로 연결

## 6.2. 모니터링 대상 분류

### 6.2.1. 인프라
| 항목      | 관측 지표           | 목적              |
| ------- | --------------- | --------------- |
| CPU 사용률 | 평균 / 피크         | 무한루프, 스레드 고갈 감지 |
| 메모리 사용률 | RSS / OOM 발생 여부 | 메모리 릭, GC 문제    |
| 디스크 사용량 | % / IOPS        | 로그 폭증, 저장공간 부족  |
| 네트워크    | In/Out 트래픽      | 비정상 요청 폭주       |

### 6.2.2 애플리케이션
| 항목        | 관측 지표              | 목적          |
| --------- | ------------------ | ----------- |
| HTTP 상태코드 | 2xx / 4xx / 5xx 비율 | 오류율 판단      |
| 요청 지연시간   | 평균 / p95           | UX 붕괴 조기 감지 |
| 헬스체크      | 연속 실패 여부           | 서비스 생존 확인   |
| 스레드 풀     | active / queue     | 과부하 감지      |

### 6.2.3. 데이터베이스
| 항목    | 관측 지표                 | 목적         |
| ----- | --------------------- | ---------- |
| 커넥션 수 | active / max          | 커넥션 릭      |
| 쿼리 지연 | slow query            | 인덱스/쿼리 문제  |
| 에러 로그 | constraint / deadlock | 데이터 무결성 문제 |

### 6.3. 로그
| 로그 종류     | 목적         |
| --------- | ---------- |
| 애플리케이션 로그 | 비즈니스 오류 추적 |
| 에러 로그     | 롤백 판단 기준     |
| 접근 로그     | 요청 패턴 확인   |

### 6.4. 알림
| 이벤트        | 알림 시점 | 이유        |
| ---------- | -------- | --------- |
| 서버 다운      | 즉시        | 즉시 대응 필요  |
| 헬스체크 실패    | 즉시        | 롤백 트리거    |
| 오류율 급증     | 에러응답 5회 시상 지속시        | 기능 실패 가능성 |
| CPU/메모리 경고 | 80% 초과상태 5분 지속시        | 인프라 확장 대비   |

# 7. 결과 스크립트
## 7.1. 프론트엔드
```
name: FE CD (Staging + Production)
on: 
  pull_request:
    types: [closed]
    branches:
      - 'release/**'
      - 'main'
  
  push:
    branches:
      - 'releases/**'


jobs: 
  deploy-staging:
    name: Deploy to FE Staging (develop -> release)
    runs on: ubuntu-latest

    # PR merge 완료 된것들 (base가 release, head가 develop)
    if : |
      github.event_name == 'pull_request' &&
      github.event.pull_request.merged == true &&
      startsWith(github.event.pull_request.base.ref, 'release/') &&
      github.event.pull_request.head.ref == 'develop'

    steps:
      - name: Deploy via SSH (staging)
        uses: appleboy/ssh-action@1.2.3
        with:
          host: ${{ secrets.FE_STAGING_HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.FE_STAGING_SSH_KEY }}
          port: ${{ secrets.FE_SSH_PORT }}
          script_stop: true
          script: |
            set -euo pipefail

            APP_DIR="${{ secrets.FE_APP_DIR }}"
            BRANCH="${{ github.event.pull_request.base.ref }}"  
            PM2_NAME="${{ secrets.FE_PM2_NAME }}"
            PORT="${{ secrets.FE_PORT }}"

            # 프론트 디렉토리로 이동
            cd "${APP_DIR}"

            # 리포지토리 업데이트
            git fetch origin
            git checkout "${BRANCH}"
            git pull origin "${BRANCH}"

            # 의존성 설치
            if [ -f package-lock.json ]; then
              npm ci
            else
              npm install
            fi

            # 애플리케이션 빌드
            npm run build

            # 기존 프로세스 중지 (존재하면)→ 신규 프로세스 기동(PM2) 
            if pm2 describe "${PM2_NAME}" >/dev/null 2>&1; then
              pm2 restart "${PM2_NAME}"
            else
              pm2 start "npm" --name "${PM2_NAME}" -- run start -- -p "${PORT}"
            fi



  deploy-production:
    name: Deploy to FE Production 
    runs on: ubuntu-latest

    # PR merge 완료 된것들 (base가 main, head가 release/* 혹은 hotfix/*)
    if: |
      (github.event_name == 'pull_request' &&
        github.event.pull_request.merged == true &&
        github.event.pull_request.base.ref == 'main' &&
        (startsWith(github.event.pull_request.head.ref, 'release/') || startsWith(github.event.pull_request.head.ref, 'hotfix/')))
      ||
      (github.event_name == 'workflow_dispatch')

    # github 해당 environment에서 리뷰어의 승인이 필요
    environment:
      name: production
      
    steps:
      - name: Deploy via SSH (production with preflight)
        uses: appleboy/ssh-action@v1.2.3
        with:
          host: ${{ secrets.FE_PROD_HOST }}
          username: ${{ secrets.FE_SSH_USER }}
          key: ${{ secrets.FE_SSH_KEY }}
          port: ${{ secrets.FE_SSH_PORT }}
          script_stop: true
          script: |
            set -euo pipefail

            APP_DIR="${{ secrets.FE_APP_DIR }}"
            BRANCH="main"
            PM2_NAME="${{ secrets.FE_PM2_NAME }}"
            PORT="${{ secrets.FE_PORT }}"


            # TODO: Preflight 로직 
            
            # 프론트엔드 디렉토리로 이동
            cd "${APP_DIR}"

            # 리포지토리 업데이트
            git fetch origin
            git checkout "${BRANCH}"
            git pull origin "${BRANCH}"

            # 런타임 의존성 설치
            if [ -f package-lock.json ]; then
              npm ci
            else
              npm install
            fi

            # 애플리케이션 빌드
            npm run build

            # 기존 프로세스 중지 (존재하면)→ 신규 프로세스 기동(PM2) 
            if pm2 describe "${PM2_NAME}" >/dev/null 2>&1; then
              pm2 restart "${PM2_NAME}"
            else
              pm2 start "npm" --name "${PM2_NAME}" -- run start -- -p "${PORT}"
            fi


```

## 7.2. 백엔드

```
name: BE CD (Staging + Production)
on: 
  pull_request:
    types: [closed]
    branches:
      - 'release/**'
      - 'main'
  
  push:
    branches:
      - 'releases/**'


jobs: 
  deploy-staging:
    name: Deploy to FE Staging (develop -> release)
    runs on: ubuntu-latest

    # PR merge 완료 된것들 (base가 release, head가 develop)
    if : |
      github.event_name == 'pull_request' &&
      github.event.pull_request.merged == true &&
      startsWith(github.event.pull_request.base.ref, 'release/') &&
      github.event.pull_request.head.ref == 'develop'

    steps:
      - name: Deploy via SSH (staging)
        uses: appleboy/ssh-action@1.2.3
        with:
          host: ${{ secrets.BE_STAGING_HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.BE_STAGING_SSH_KEY }}
          port: ${{ secrets.BE_SSH_PORT }}
          script_stop: true
          script: |
            set -euo pipefail

            APP_DIR="${{ secrets.BE_APP_DIR }}"
            BRANCH="${{ github.event.pull_request.base.ref }}"  
            PM2_NAME="${{ secrets.BE_PM2_NAME }}"
            PORT="${{ secrets.BE_PORT }}"

            # 백엔드 디렉토리로 이동
            cd "${APP_DIR}"

            # 리포지토리 업데이트
            git fetch origin
            git checkout "${BRANCH}"
            git pull origin "${BRANCH}"

            # 애플리케이션 빌드
            ./gradlew clean build -x test

            # 기존 프로세스 제거 (존재 시) -> 새 버전 프로세스 기동
             echo "== [STAGING] pm2 restart"
            if pm2 describe "${PM2_NAME}" >/dev/null 2>&1; then
              pm2 restart "${PM2_NAME}" --update-env
            else
              pm2 start "java" --name "${PM2_NAME}" -- \
                -Xms256m -Xmx1024m \
                -jar "${JAR_PATH}" \
                --server.port="${PORT}" \
                --spring.profiles.active="${{ secrets.BE_STAGING_PROFILE }}"
            fi



  deploy-production:
    name: Deploy BE to Production (Blue-Green + Preflight)
    runs-on: ubuntu-latest

    # PR이 merge 되었고, base가 main이며 head가 release/* 또는 hotfix/* 인 경우만
    # 또는 수동 실행
    if: |
      (
        github.event_name == 'pull_request' &&
        github.event.pull_request.merged == true &&
        github.event.pull_request.base.ref == 'main' &&
        (
          startsWith(github.event.pull_request.head.ref, 'release/') ||
          startsWith(github.event.pull_request.head.ref, 'hotfix/')
        )
      )
      ||
      (github.event_name == 'workflow_dispatch')

    # github 해당 environment에서 리뷰어의 승인이 필요
    environment:
      name: production

    steps:
      - name: Deploy via SSH (production)
        uses: appleboy/ssh-action@v1.2.3
        with:
          host: ${{ secrets.BE_PROD_HOST }}
          username: ${{ secrets.BE_SSH_USER }}
          key: ${{ secrets.BE_SSH_KEY }}
          port: ${{ secrets.BE_SSH_PORT }}
          script_stop: true
          script: |
            set -euo pipefail

            APP_DIR="${{ secrets.BE_APP_DIR }}"
            BRANCH="main"

            BLUE_PORT="${{ secrets.BE_BLUE_PORT }}"     # 예: 8080
            GREEN_PORT="${{ secrets.BE_GREEN_PORT }}"   # 예: 8081
            PM2_BLUE="${{ secrets.BE_PM2_BLUE_NAME }}"
            PM2_GREEN="${{ secrets.BE_PM2_GREEN_NAME }}"

            HEALTH_BLUE="${{ secrets.BE_HEALTH_BLUE_URL }}"
            HEALTH_GREEN="${{ secrets.BE_HEALTH_GREEN_URL }}"
            WARMUP_URLS="${{ secrets.BE_WARMUP_URLS }}"  # 예: http://127.0.0.1:8081/api/users/me

            UPSTREAM_CONF="${{ secrets.BE_NGINX_UPSTREAM_CONF }}" # conf 파일 위치

            # PREFLIGHT 상수 (실제로 실행 시켜보고 값 조정 필요)
            MIN_MEM=1843200   # MemAvailable >= 1.8GB 
            MAX_LA=1.0        # Load Average <= 1.0
            MAX_5M_CPU=50     # CPU_5m_avg <= 50%
            DISK_MIN_REM=3    # 여유 디스크 공간 >= 3GB

            # DB 관련 정보
            DB_HOST="${{ secrets.BE_DB_HOST }}"
            DB_PORT="${{ secrets.BE_DB_PORT }}"
            DB_USER="${{ secrets.BE_DB_USER }}"
            DB_PASS="${{ secrets.BE_DB_PASS }}"
            DB_MAX_CONN="${{ secrets.BE_DB_MAX_CONNECTIONS }}"  # 예: 200
            # Green이 잡을 풀 크기(초기 축소)
            GREEN_POOL="${{ secrets.BE_GREEN_DB_POOL }}"         # 예: 10

            # [1]Preflight MemAvailable check
            # 현제 사용자 애플리케이션이 사용 가능한 메모리 확인
            MEM_AVAIL=$(grep -E '^MemAvailable:' /proc/meminfo | awk '{print $2}')
            # 최소 필요 메모리와 비교
            if [if [ "${MEM_AVAIL}" -lt "${MIN_MEM}" ]; then
              echo "preflight 실패: MEM_AVAIL < MIN_MEM"
              exit 1
            fi

            # [2]Preflight LoadAvg check
            # "LoadAvg(1m) <= 1.0 AND LoadAvg(5m) <= 1.0" 조건 만족하는지 확인하기
            LA_ONE=cat /proc/loadavg | awk '{print $1}'
            LA_FIVE=cat /proc/loadavg | awk '{print $1}' 
            if awk -v la1="$LA_ONE" -v la5="$LA_FIVE" -v max="$MAX_LA" 'BEGIN { exit ! (la1 <= max && la5 <= max) }'; then
              echo "preflight ok: LoadAvg(1m)=${LA_ONE}, (5m)=${LA_FIVE} <= ${MAX_LA}"
            else
              echo "preflight 실패: LoadAvg(1m)=${LA_ONE}, (5m)=${LA_FIVE} > ${MAX_LA}"
              exit 1
            fi

            # [3]Preflight free space check
            FREE_GB=$(df -BG / | awk 'NR==2 {gsub(/G/,"",$4); print $4}')
            if [ "${FREE_GB}" -lt "${DISK_MIN_REM}" ]; then 
              echo "preflight 실패: FREE_GB < DISK_MIN_REM"
              exit 1
            fi

            # [4] Preflight DB Connection check
            # 조건: CUR_CONN <= MAX_CONN*60%  AND  (MAX_CONN - CUR_CONN) >= GREEN_POOL

            CUR_CONN=$(MYSQL_PWD="${DB_PASS}" mysql \
              -h "${DB_HOST}" -P "${DB_PORT}" -u "${DB_USER}" \
              -Nse "SHOW STATUS LIKE 'Threads_connected';" 2>/dev/null | awk '{print $2}')    # 뒤에 있는 SQL 실행하고 종료하는 명령어, Threads connected은 지금 현제 DB에 접속한 사용자 수를 뜻함
              
              MAX_CONN="${DB_MAX_CONN}"  

              THRESH_CONN=$(( MAX_CONN * 60 / 100 ))
              REMAIN_CONN=$(( MAX_CONN - CUR_CONN ))

              if [ "${CUR_CONN}" -gt "${THRESH_CONN}" ]; then
                echo "preflight 실패: CUR_CONN(${CUR_CONN}) > MAX_CONN*60%(${THRESH_CONN}) (MAX_CONN=${MAX_CONN})"
                exit 1
              fi

              if [ "${REMAIN_CONN}" -lt "${GREEN_POOL}" ]; then
                echo "preflight 실패: 남은 커넥션(${REMAIN_CONN}) < GREEN_POOL(${GREEN_POOL}) (MAX_CONN=${MAX_CONN}, CUR_CONN=${CUR_CONN})"
                exit 1
              fi

            # preflight 통과, 빌드 시작

            # 백엔드 디레토리로 이동
            cd "${APP_DIR}"

            # 리포지토리 최신화
            git fetch origin
            git checkout "${BRANCH}"
            git pull origin "${BRANCH}"

            # 빌드
            ./gradlew clean build -x test

            # 빌드 파일 위치
            JAR_PATH="${{ secrets.BE_JAR_PATH }}"
            PROFILE="${{ secrets.BE_PROD_PROFILE }}"

              # conf 파일 예시:
              # upstream be_upstream {
              # server 127.0.0.1:8080;
              # }
            
            # 현제 어디 포트가 업스트립인지 판단
            # UPSTREAM_CONF 에서 conf 파일에 업스트림 어디로 설저 돼있는지 확인
              ACTIVE_PORT=$(grep -Eo '127\.0\.0\.1:[0-9]+' "${UPSTREAM_CONF}" | head -n 1 | cut -d: -f2)
              
            
              if [ "${ACTIVE_PORT}" = "${BLUE_PORT}" ]; then
                ACTIVE_COLOR="BLUE"
                IDLE_COLOR="GREEN"
                IDLE_PORT="${GREEN_PORT}"
                ACTIVE_PM2="${PM2_BLUE}"
                IDLE_PM2="${PM2_GREEN}"
                ACTIVE_HEALTH="${HEALTH_BLUE}"
                IDLE_HEALTH="${HEALTH_GREEN}"
              else [ "${ACTIVE_PORT}" = "${GREEN_PORT}" ]; then
                ACTIVE_COLOR="GREEN"
                IDLE_COLOR="BLUE"
                IDLE_PORT="${BLUE_PORT}"
                ACTIVE_PM2="${PM2_GREEN}"
                IDLE_PM2="${PM2_BLUE}"
                ACTIVE_HEALTH="${HEALTH_GREEN}"
                IDLE_HEALTH="${HEALTH_BLUE}"
            fi
            # [5] IDLE(Green/Blue) 프로세스 기동 (새 빌드 JAR로 실행)
            if pm2 describe "${IDLE_PM2}" >/dev/null 2>&1; then
              pm2 delete "${IDLE_PM2}" >/dev/null 2>&1 || true
            fi

            pm2 start "java" --name "${IDLE_PM2}" -- \
              -jar "${JAR_PATH}" \
              --server.port="${IDLE_PORT}" \
              --spring.profiles.active="${PROFILE}"

            # TODO: [6] IDLE 헬스체크 (최대 60초)
      
            # TODO:[7] 워밍업 

            # [8] NGINX upstream 스위치 (conf에 active 서버 1개만 있다는 전제)
            sudo sed -i -E "0,/127\\.0\\.0\\.1:[0-9]+/s//127.0.0.1:${IDLE_PORT}/" "${UPSTREAM_CONF}"
            
            sudo nginx -t
            sudo systemctl reload nginx || sudo nginx -s reload

            # 스위치 후에도 IDLE(새버전) 헬스가 유지되는지 최종 확인
            if ! curl -fsS "${IDLE_HEALTH}" >/dev/null; then
              # 헬스체크 실패하면 롤백 
              sudo sed -i -E "0,/127\\.0\\.0\\.1:[0-9]+/s//127.0.0.1:${ACTIVE_PORT}/" "${UPSTREAM_CONF}"
              sudo nginx -t
              sudo systemctl reload nginx || sudo nginx -s reload
              exit 1
            fi

            # [9] 구버전 프로세스 종료
            echo "== [PROD] stop OLD process: ${ACTIVE_PM2} =="
            pm2 delete "${ACTIVE_PM2}" >/dev/null 2>&1 || true
            pm2 save >/dev/null 2>&1 || true

            echo "== [PROD] deploy success: ${IDLE_COLOR} is now active =="
    
```

## 7.3. AI
```
name: AI CD (Staging + Production)

on: 
  pull_request:
    types: [closed]
    branches:
      - 'release/**'
      - 'main'
  
  push:
    branches:
      - 'releases/**'


concurrency:
  # 단일 인스턴스/단일 AI 프로세스면 배포 겹치지 않게 1개만
  group: ai-cd
  cancel-in-progress: true


jobs: 
  deploy-staging:
    name: Deploy to AI Staging (develop -> release)
    runs on: ubuntu-latest

    # PR merge 완료 된것들 (base가 release, head가 develop)
    if : |
      github.event_name == 'pull_request' &&
      github.event.pull_request.merged == true &&
      startsWith(github.event.pull_request.base.ref, 'release/') &&
      github.event.pull_request.head.ref == 'develop'
      steps:
      - name: Deploy via SSH (staging)
        uses: appleboy/ssh-action@v1.2.3
        with:
          host: ${{ secrets.AI_STAGING_HOST }}
          username: ${{ secrets.AI_SSH_USER }}
          key: ${{ secrets.AI_SSH_KEY }}
          port: ${{ secrets.AI_SSH_PORT }}
          script_stop: true
          script: |
            set -euo pipefail

            APP_DIR="${{ secrets.AI_APP_DIR }}"

            # PR merge면 base.ref(release/*)를 사용, direct push면 ref_name(release/*) 사용
            if [ "${{ github.event_name }}" = "pull_request" ]; then
              BRANCH="${{ github.event.pull_request.base.ref }}"
            else
              BRANCH="${{ github.ref_name }}"
            fi

            PM2_NAME="${{ secrets.AI_STAGING_PM2_NAME }}"
            PORT="${{ secrets.AI_STAGING_PORT }}"
            
            # 실행 커맨드는 아직 안 정해짐 (예시: uvicorn)
            START_CMD="${{ secrets.AI_START_CMD }}"

            # AI 디렉토리로 이동
            cd "${APP_DIR}"

            # 리포지토리 최신화
            git fetch origin
            git checkout "${BRANCH}"
            git pull origin "${BRANCH}"

            # 의존성 설치 (pip3 아닐수도 있음)         
            pip3 install -r requirements.txt
          

            # 기존 프로세스 중지 (존재하면)→ 신규 프로세스 기동(PM2) 
            pm2 delete "${PM2_NAME}" >/dev/null 2>&1 || true
            pm2 start bash --name "${PM2_NAME}" -- -lc "${START_CMD} ${PORT}"
            


  deploy-production:
    name: Deploy AI to Production (approval + preflight)
    runs-on: ubuntu-latest

    # PR이 merge 되었고, base가 main이며 head가 release/* 또는 hotfix/* 인 경우만
    # 또는 수동 실행
    if: |
      (
        github.event_name == 'pull_request' &&
        github.event.pull_request.merged == true &&
        github.event.pull_request.base.ref == 'main' &&
        (
          startsWith(github.event.pull_request.head.ref, 'release/') ||
          startsWith(github.event.pull_request.head.ref, 'hotfix/')
        )
      )
      ||
      (github.event_name == 'workflow_dispatch')

    environment:
      name: production

    steps:
      - name: Deploy via SSH (production with preflight)
        uses: appleboy/ssh-action@v1.2.3
        with:
          host: ${{ secrets.AI_PROD_HOST }}
          username: ${{ secrets.AI_SSH_USER }}
          key: ${{ secrets.AI_SSH_KEY }}
          port: ${{ secrets.AI_SSH_PORT }}
          script_stop: true
          script: |
            set -euo pipefail

            APP_DIR="${{ secrets.AI_APP_DIR }}"
            BRANCH="main"

            PM2_NAME="${{ secrets.AI_PROD_PM2_NAME }}"
            PORT="${{ secrets.AI_PROD_PORT }}"
            START_CMD="${{ secrets.AI_START_CMD }}"

            # TODO: preflight 로직 구현  

            # AI 디렉토리로 이동
            cd "${APP_DIR}"

            # 리포지토리 최신화
            git fetch origin
            git checkout "${BRANCH}"
            git pull origin "${BRANCH}"

            # 의존성 설치 (pip3 아닐수도 있음)         
            pip3 install -r requirements.txt
            

            # 기존 프로세스 중지 (존재하면)→ 신규 프로세스 기동(PM2) 
            pm2 delete "${PM2_NAME}" >/dev/null 2>&1 || true
            pm2 start bash --name "${PM2_NAME}" -- -lc "${START_CMD} ${PORT}"

```