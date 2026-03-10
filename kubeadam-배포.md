# kubeadam-배포

# 쿠버네티스 설계 5단계 - kubeadm

<img width="1656" height="1158" alt="쿠버" src="https://github.com/user-attachments/assets/9d436b6d-816e-4326-9cdd-2c0c6db30dce" />


## 1. Kubeadm 도입 배경 및 필요성

### 1.1 기존 AWS Docker 인프라 구조

현재 서비스는 AWS 환경에서 서비스별로 독립된 EC2 인스턴스에 Docker 컨테이너를 배포하고, ALB(Application Load Balancer)로 트래픽을 분배하는 구조로 운영 중이다.

| 구성 요소 | 현재 인프라 | 역할 |
| --- | --- | --- |
| Frontend | EC2 + ASG + Docker (Next.js) | SSR 렌더링, UI 서빙 |
| Task API | EC2 + ASG + Docker (Spring Boot) | 할일/프로젝트 CRUD |
| Chat API | EC2 + ASG + Docker (Spring Boot) | 실시간 채팅 (WebSocket) |
| AI Server | EC2 + Docker | AI API 호출 |
| 미들웨어 | Redis + Kafka | 캐시, 메시지 큐 |
| DB | RDS MySQL | 데이터 저장 |
| 트래픽 | ALB → Target Group별 라우팅 | L7 로드밸런싱 |

### 1.2 기존 구조의 한계

> **트래픽 특성 변경:** 과거에는 짧은 장애가 발생해도 트래픽이 적은 시간대가 존재했으나, 현재는 상시 트래픽으로 인해 작은 장애도 즉시 사용자에게 영향이 발생한다.사용자가 일정 확인/생성이 불가능해지면, 서비스의 핵심 가치(더 나은 하루)를 제공할 수 없게 되므로 즉각 복구(Self-healing)가 필요하다.
> 

> **다운타임 비용 증가:** 우리 서비스의 핵심은 Task Manager이며, 사용자는 언제든 일정/시간표를 조회·생성·수정할 수 있어야 한다. 일정 기능이 중단되면 “오늘의 계획” 자체가 깨지므로, 짧은 장애라도 서비스 신뢰도 하락으로 직결된다.
> 

> **서비스별 개별 관리 부담:** 6개 서비스가 각각 독립된 EC2 + ASG + Target Group + ALB 규칙으로 구성되어 있어, 서비스 추가 시마다 인프라 리소스를 수동으로 생성해야 한다. 특히 Media Server(WebRTC SFU)는 UDP 트래픽을 처리해야 하므로 ALB가 아닌 NLB를 별도로 구성해야 하는 복잡성이 추가된다.
> 

> **배포 파이프라인 분산:** 각 서비스마다 배포 스크립트/절차/권한/환경변수가 제각각이라 운영자가 관리해야 하는 포인트가 서비스 수만큼 늘어나고, 배포할 때마다 체크·검증·수동 작업이 누적된다. 이 구조는 실수 가능성을 키우며, 장애 시에도 동일한 기준으로 되돌리기/재배포하기가 어려워진다. MAU 1,000만 규모에서는 한 번의 배포 실수가 수십만 명에게 영향을 줄 수 있으므로, 배포 방식을 표준화해 관리 포인트를 줄이는 통합 배포 시스템이 필수적이다.
> 

> **자원 낭비 및 스케일링 한계**: ASG는 EC2 인스턴스 단위로 스케일링하므로 확장에 1-3분이 소요된다. MAU 1,000만 서비스에서 피크 타임에 사용자가 급증하면, 인스턴스 단위의 느린 스케일링으로는 대응이 어렵다.
> 

> **WebRTC 특유의 운영 복잡성**: Media Server(SFU)는 실시간 미디어 스트림을 중계하므로 CPU/네트워크 사용량이 높고, 룸 단위의 세션 상태를 가진다. ASG가 인스턴스를 갑자기 종료하면 해당 룸의 모든 참여자가 끊기는 문제가 있으며, 이를 Graceful하게 처리할 수단이 부족하다.
> 

### 1.3 Kubernetes 전환의 필요성

| 기존 (EC2 + ASG + ALB) | Kubernetes 전환 후 |
| --- | --- |
| 서비스마다 ASG + TG + ALB 규칙 개별 생성 | Deployment YAML 선언적 관리로 통합 |
| EC2 인스턴스 단위 스케일링 (1~3분) | Pod 단위 HPA 스케일링 (10~30초) |
| Media Server 종료 시 룸 전체 끊김 | preStop + PDB로 Graceful Drain 보장 |
| 서비스별 CodeDeploy 또는 수동 배포 | ArgoCD + Helm으로 전 서비스 통합 GitOps |
| 서비스 간 호출 = Private IP 하드코딩 | CoreDNS 기반 서비스 디스커버리 |
| WebRTC SFU + TURN 개별 관리 | 같은 클러스터에서 통합 관리 + hostNetwork |

### 1.4 Kubeadm 선택 이유

| 도구 | 장점 | 단점 |
| --- | --- | --- |
| **Kubeadm** | K8s 표준 100%, CNI/보안 세밀 제어, EKS 마이그레이션 용이 | Control Plane 수동 관리 |
| k3s | 경량 | etcd 대신 SQLite, MAU 1000만 규모에 부적합 |
| EKS | Control Plane 완전 관리 | 월 $75+, 클라우드 종속 |

> 최종선택: Kubeadm으로 학습한 클러스터 구조는 EKS 전환 시 그대로 적용 가능하며, 포트폴리오 및 실무 역량 측면에서 가장 효과적인 선택이다.
> 

### 1.5 도입 기대 효과

| 기존 문제 | K8s 도입 후 |
| --- | --- |
| 서비스별 ASG 개별 관리 | Deployment YAML 선언적 통합 |
| EC2 단위 자원 낭비 | Pod 단위 bin-packing |
| 분 단위 ASG 스케일링 | 초 단위 HPA Pod 스케일링 |
| Media Server 비정상 종료 | preStop + PDB Graceful Drain |
| 배포 파이프라인 분산 | ArgoCD GitOps 통합 |
| 설정값 하드코딩 | ConfigMap/Secret 중앙 관리 |

---

## 2. 서비스 규모 산정 및 트래픽 분석

초기 트래픽이 0에 가까울 수 있으므로, min replica는 고가용성 유지 기준(2개)으로만 설정하고, 트래픽 증가는 HPA + CA가 자동으로 대응한다.

목표 트래픽(MAU 1,000만)은 max replica 상한선 및 노드 확장 경로의 근거로만 사용한다

### 2.1 목표 서비스 규모

| 지표 | 수치 | 산정 근거 |
| --- | --- | --- |
| MAU | 10,000,000명 | 목표 규모 |
| DAU | ~1,500,000명 | MAU의 약 15% (일반 서비스 기준) |
| 피크 동시접속 | ~150,000명 | DAU의 약 10%, 저녁 7~11시 집중 |
| 독서실 동시 이용자 | ~50,000명 | 피크 동시접속의 약 1/3이 독서실 사용 |
| 독서실 룸 수 | ~7,000개 | 룸당 평균 6~8명 |
| 평균 RPS | ~5,000 | REST API 기준 |
| 피크 RPS | ~15,000 | 피크 시 3배 |

### 2.2 서비스별 트래픽 특성

| 서비스 | 역할 | 부하 유형 | 네트워크 |
| --- | --- | --- | --- |
| fe  | SSR, 일부 CDN | CPU 경량 | API/L7 |
| be-default | Rest API, 미디어서버 signaling | CPU + DB I/O | API/L7 |
| be-chat | 채팅 서버 (WebSocket) | 커넥션 수 비례 | API/L7 |
| be-media | WebRTC SFU (LiveKit Server) | CPU + 대역폭 집약 | 미디어/L4 |
| ai | LLM 호출 서버 (I/O 대기 위주) | I/O 대기 위주, CPU 거의 안 씀 | API/L7 |

### 2.3 Media Server 트래픽 상세 분석

**LiveKit 미디어 스펙**

| 항목 | 값 |
| --- | --- |
| 해상도 | 320×240 이하 |
| 프레임레이트 | 10~15fps |
| 비트레이트 | 100~200kbps |
| 방당 최대 인원 | 10명 |
| 방식 | SFU (Selective Forwarding Unit) |

> 
> 
> 
> LiveKit은 SFU + TURN + 시그널링 + 방 관리가 내장된 오픈소스 미디어 서버
> 
> 별도 coturn 불필요 (LiveKit 내장 TURN 사용)
> 
> 용도: 독서실 상호 감시용 저화질 다대다 영상 (방당 최대 10명, 320×240, 10~15fps, 100~200kbps)
> 

**참여자당 사용 cpu**

| 항목 | 수치 |
| --- | --- |
| 참여자당 업스트림 | 1 video × 150kbps (320×240, 10fps) = 150kbps |
| 룸 인바운드 합계 | 10명 × 150kbps = 1.5Mbps |
| 참가자당 다운스트림 | 9명 × 150kbps = 1.35Mbps |
| 룸 아웃바운드 합계 | 10명 × 1.35Mbps = 13.5Mbps |
| 룸당 SFU 총 처리량 | 1.5 + 13.5 = 15Mbps |
| 룸당 CPU (SFU) | ~0.1 vCPU (저화질 + 오디오 없음 + simulcast 없음) |

---

## 3. 클러스터 아키텍처 설계

> 
> 
> 
> 서비스 특성에 따라 CPU와 Memory의 request와 limit을 설정하였다. request는 서비스가 안정적으로 동작하기 위해 반드시 보장되어야 하는 최소 자원, limit은 순간적인 부하 증가 시 Pod가 사용할 수 있는 최대 자원 상한으로 설정하였다.
> 

> 이렇게 산정된 Pod 단위의 request 자원을 합산하여 전체 서비스가 필요로 하는 최소 자원량을 계산하고, 여기에 kubelet, CNI, 모니터링 에이전트 등 클러스터 시스템 컴포넌트가 사용하는 시스템 예약 자원을 추가하였다.
> 

> 최종적으로 계산된 값이 클러스터가 항상 유지해야 하는 최소 노드 용량이 되며, 이는 곧 서비스가 트래픽이 없을 때에도 발생하는 최소 인프라 비용이 된다. 이후 트래픽 증가 상황에서는 HPA와 Cluster Autoscaler를 통해 Pod와 Node가 자동으로 확장되도록 설계하여 평상시에는 최소 비용으로 운영하면서도 부하 증가 시 확장 가능한 구조를 구성하였다.
> 

> 또한 서비스 특성에 따라 노드를 **API/L7 워크로드, Media/L4 워크로드, Stateful Data 워크로드**로 분리하여 리소스 간섭을 최소화하였다.
> 

### 3.1 Pod 리소스 산정 기준

스테이징 환경 docker stats 실측값을 기반으로 산정한다.

| 서비스 | 실측 CPU | 실측 Memory |
| --- | --- | --- |
| fe | ~0% | 81Mi |
| be-task | 0.10% | 238Mi |
| be-chat | 0.12% | 438Mi |
| ai | 0.20% | 190Mi |

> 
> 
> 
> request: 실측값 × 1.5 (최소 보장치 100m 이상)
> limit: request × 2~3
> Java 서비스(task, chat)는 JVM 특성상 Memory를 넉넉히 확보
> ai 서비스는 외부 LLM API 호출 후 응답 대기가 대부분이므로 경량 설정
> 

### 3.2 전체 Pod 리소스 산정

| 서비스 | CPU req/lim | Memory req/lim | 리소스 | Probe | 배포전략 | 비고 |
| --- | --- | --- | --- | --- | --- | --- |
| fe | 100m / 300m | 128Mi / 512Mi | Deploy+ClusterIP | L+R | Rolling | 정적 자산은 CDN, SSR 처리 |
| be-task | 250m / 500m | 512Mi / 1Gi | Deploy+ClusterIP | L+R | Rolling | CRUD API, 트래픽 최다 |
| be-chat | 250m / 500m | 768Mi / 1.5Gi | Deploy+ClusterIP | L+R | Rolling | WebSocket 커넥션 유지, JVM 메모리 |
| ai | 100m / 300m | 300Mi / 600Mi | Deploy+ClusterIP | L+R | Rolling | LLM 호출 I/O 대기 위주 |
| livekit | 250m / 500m | 256Mi / 512Mi | Deploy+Headless+hostNetwork | L+R | Rolling
(maxUnavail:0) | 저화질 SFU, TURN 내장, 독서실 감시용 경량 |
| kafka | 500m /1000m | 1Gi / 2Gi | STS+Headless | L(tcp) | Ordered | 브로커 ID/PVC 고정, 메시지 영속성 중요 |
| redis | 200m / 500m | 512Mi / 1Gi | STS+Headless | L(tcp) | Ordered | 캐시/세션/방 상태 공유, Sentinel 별도 |

### 3.3 **초기 Pod 설계 및 스케일링 범위**

| 서비스 | 산정 근거 | 기본 Pod | HPA Max |
| --- | --- | --- | --- |
| Next.js FE | 정적 자산 CDN 오프로드, SSR 부하 낮음 | 2 | 4 |
| Default API | CRUD API, 트래픽 가장 많음 | 2 | 12 |
| Chat API | WebSocket 동접 비례, 커넥션 수 고려 | 2 | 15 |
| Media SFU | 저화질 다대다, 동시 방 수 비례 | 2 | 30 |
| AI Server | LLM 외부 호출 대기, CPU 부하 낮음 | 2 | 8 |
| Redis | Replication 최소 | 3 | — |
| Kafka | Broker 최소 | 3 | — |

> **전체**: 기본 16개 Pod + DaemonSet 16개 = 총 32개. HPA 최대 시 69개
> 

> **MinReplicas 산정근거**: 가용성 기반으로 전 서비스 min 2로 통일한다. pod1개 장애시 나머지 1개가 limit 버스트로 ca복수(2~5분)까지 버틸수있고, 채팅의 경우 Kafka에 버퍼링되어 메시지 유실이 없다. 초기트래픽은 소규모이고, 스케일아웃으로 대응할수 있기때문에 TPS기반 min산정은 불필요하다.
> 

> **MaxReplicas 산정근거**: max는 ceil(피크 TPS / Pod 1개 처리 TPS) + 여유분로 계산한다. 부하테스트 미실시 상태이므로 서비스의 특성별 경험치를 적용하였다.
> 

### 3.4 Node 스펙 연산

워크로드 특성에 따라 Node Pool을 분리하였다. 

| Node Pool | 워크로드 |
| --- | --- |
| API/L7 | FE, API, AI |
| Media/L4 | LiveKit |
| Data | Kafka, Redis |

> API/L7 워크로드(FE, Task, Chat, AI)와 미디어/L4 워크로드(LiveKit)는 네트워크 특성이 다르므로 노드 그룹을 분리한다. 각 그룹은 최소 2대로 구성하여 고가용성을 확보하며, 노드 1대가 장애 나더라도 나머지 1대가 해당 그룹의 전체 min Pod를 수용할 수 있어야 한다. 따라서 아래 표는 **노드 1대당 필요한 자원**, 즉 모든 서비스의 min Pod를 1대에 몰아 넣었을 때의 request 합산이다.
> 

**API/L7노드(worker 1, worker2)**

| 구성 요소 | CPU Request | Memory Request |
| --- | --- | --- |
| FE Pod | 100m | 128Mi |
| Task Pod (Signaling 포함) | 250m | 512Mi |
| Chat Pod | 250m | 768Mi |
| AI Pod | 100m | 300Mi |
| **Pod 합계** | **700m** | **1708Mi** |
| 시스템 예약 (kubelet, DaemonSet 등) | 500m | 1Gi |
| **총 필요 자원** | **1200m** | **약 2.7Gi** |

> 
> 
> 
> **EC2 인스턴스: t3.medium (2vCPU / 4GiB) → 할당 가능 약 1.5C / 3Gi**
> 

**미디어/L4노드(worker3, worker4)**

| 구성 요소 | CPU Request | Memory Request |
| --- | --- | --- |
| LiveKit Pod ×2 | 500m (250m × 2) | 512Mi (256Mi × 2) |
| 시스템 예약 (kubelet, DaemonSet 등) | 500m | 1Gi |
| **총 필요 자원** | **1C** | **약 1.5Gi** |

> 
> 
> 
> **산정근거:** 독서실 감시용 저화질(320×240, 10~15fps, 100~200kbps) 
> 다대다이므로 LiveKit 부하가 매우 낮음. 
> 단, 노드 1대 장애 시 통화가 즉시 끊기므로 (Kafka 같은 버퍼 없음)
> 노드 1대가 전체 min Pod를 수용할 수 있어야 함.
> 
> **EC2 인스턴스: t3.medium (2vCPU / 4GiB) → 할당 가능 약 1.5C / 3Gi**
> 
> 노드 1대가 전체 min Pod(livekit×2)를 수용 가능 → 노드 장애 시 무중단
> 

**데이터 노드(worker5, worker6, worker7)**

| 구성 | CPU | Memory |
| --- | --- | --- |
| Kafka | 500m | 1Gi |
| Redis | 200m | 512Mi |
| 합계 | 700m | 1.5Gi |
| 시스템 예약 | 500m | 1Gi |
| 총 필요 | 1.2C | 2.5Gi |

> **Stateful 서비스는 별도의 Node Pool에 배치:** 이는 Kafka와 Redis가 디스크 I/O와 네트워크 replication 트래픽을 지속적으로 발생시키는 특성을 가지기 때문이다. 일반 애플리케이션과 동일 노드에서 실행될 경우 디스크 및 네트워크 자원 경합이 발생할 수 있으므로 이를 방지하기 위해 워크로드를 분리하였다. 또한 Kafka Broker와 Redis Replica를 서로 다른 노드에 분산 배치하여 노드 장애 발생 시에도 데이터 가용성을 유지할 수 있도록 장애 도메인을 분리하였다.

**EC2 인스턴스: t3.small (2vCPU / 2GiB)**
> 

### 3.5 전체 노드 구성

| 노드 | IP | 스펙 | 역할 |
| --- | --- | --- | --- |
| Master 1 | 192.168.1.10 | 2 vCPU, 4GB RAM, 40GB SSD | Control Plane |
| Master 2 | 192.168.1.11 | 2 vCPU, 4GB RAM, 40GB SSD | Control Plane |
| Master 3 | 192.168.1.12 | 2 vCPU, 4GB RAM, 40GB SSD | Control Plane |
| VIP | 192.168.1.100 | — | kube-vip제공,kubectl/kubelet이 VIP로 apiserver접근 |
| Worker 1 | 192.168.1.21 | 2 vCPU, 4GB RAM, 20GB SSD | 일반 워크로드 |
| Worker 2 | 192.168.1.22 | 2 vCPU, 4GB RAM, 20GB SSD | 일반 워크로드 |
| Worker 3 | 192.168.1.23 | 2 vCPU, 4GB RAM, 20GB SSD | 미디어서버 관리 노드 |
| Worker 4 | 192.168.1.24 | 2 vCPU, 4GB RAM, 20GB SSD | 미디어서버 관리 노드 |
| Worker 5 | 192.168.1.25 | 2 vCPU, 2GB RAM, 20GB SSD | 데이터 관리 노드 |
| Worker 6 | 192.168.1.26 | 2 vCPU, 2GB RAM, 20GB SSD | 데이터 관리 노드 |
| Worker 7 | 192.168.1.27 | 2 vCPU, 2GB RAM, 20GB SSD | 데이터 관리 노드 |

> **Master Node 3대 근거:** etcd는 Raft합의 알고리즘을 사용하며, 과반수(quorum)가 유지되어야 쓰기가 가능하기때문에 3대중 1대가 죽어도 과반수(2/3)가 유지되어 클러스터가 정상 동작한다. 2대면 1대 죽으면 과반수 실패(1/2), 4대면 2대 죽어야 실패인데 3대와 내결함성이 같아 비용대비 효율이 낮다.
> 

> **kube-vip를 사용한 VIP**: kubectl, kubelet등은 apiserver에 요청을 보내야하는데 master가 3개인경우 어디로 보내야하는지 모른다. kube-vip가 vip(192.168.1.100)을 제공하고 vip는 항상 현재 leader master를 가리키고 있는다. leader가 죽으면 kube-vip가 VIP를 다른 master로 자동이전(2~3초)하기때문에 kubectl, kubelet입장에서는 항상 같은 ip로 접근가능하다.
> 

> **Master Node 스펙 근거**: Control Plane 컴포넌트(apiserver, etcd, scheduler, controller-manager, kube-proxy, calico-node) 합산 CPU ~1 vCPU, MEM ~2Gi. 2 vCPU / 4GB는 2배 여유를 확보한 수준이다. etcd는 디스크 I/O가 병목이므로 SSD를 사용한다.
> 

> **Worker Node 7대 근거**:
> 
> 
> Worker 노드는 서비스 특성에 따라 API/L7 워크로드, Media/L4 워크로드, Stateful Data 워크로드로 역할을 분리하여 구성하였다. 워크로드별로 요구되는 리소스 특성이 다르기 때문에 노드를 분리함으로써 CPU, 네트워크, 디스크 자원 간섭을 최소화하고 안정적인 성능을 확보할 수 있다.
> 
> Worker 1, 2는 일반 애플리케이션(API/L7) 전용 노드로 FE, API, AI 서비스가 실행된다. 두 노*를 최소 단위로 구성하여 노드 1대 장애 발생 시에도 나머지 노드가 모든 최소 Pod를 수용할 수 있도록 하여 기본적인 고가용성을 확보하였다.
> 
> Worker 3, 4는 미디어 처리(L4) 전용 노드로 LiveKit SFU가 실행된다. 미디어 서버는 WebRTC 트래픽 처리 특성상 네트워크 대역폭 사용량이 높고 UDP 패킷 처리량에 영향을 받기 때문에 일반 API 워크로드와 분리하였다. 두 노드에 SFU를 분산 배치하여 노드 1대 장애 발생 시에도 다른 노드가 전체 최소 SFU Pod를 수용할 수 있도록 설계하여 통화 중단 가능성을 최소화하였다.
> 
> Worker 5, 6, 7은 Stateful Data 전용 노드로 Kafka와 Redis를 배치하였다. 이러한 상태 저장 서비스는 디스크 I/O와 네트워크 replication 트래픽이 발생하므로 일반 워크로드와 분리하여 운영하는 것이 안정적이다. 특히 로컬 스토리지를 사용하는 경우 디스크 I/O 경쟁이 발생할 수 있기 때문에 전용 노드에 배치하여 다른 서비스에 미치는 영향을 최소화하였다. 또한 Kafka Broker와 Redis Replica를 서로 다른 노드에 분산 배치하여 노드 장애 발생 시에도 데이터 가용성을 유지할 수 있도록 설계하였다.
> 
> 결과적으로 Worker 노드는 API 2대, Media 2대, Data 3대로*구성하여 각 워크로드의 특성에 맞는 리소스 격리와 최소 고가용성을 동시에 확보하였다.
> 

### 3.6 Pod Affinity / PDB / TopologySpread 정책

| 규칙 | 대상 | 효과 |
| --- | --- | --- |
| Anti-Affinity (soft) | FE, Task, Chat, AI, Media | 동일 서비스 Pod가 가능한 한 다른 노드에 분산 배치되어 노드 장애 시 서비스 중단 확률 감소, hard(required)가 아닌 soft(preferred)를 사용하는 이유는 maxReplicas가 노드 수를 초과할 수 있기 때문. |
| DisruptionBudget | 전 서비스 | 노드 드레이닝, 롤링 업데이트 중에도 최소 1개의 Pod 가용성 유지 |
| Topology Spread Constraints | 전 서비스 | HPA 스케일아웃 시 Pod가 특정 노드에 몰리지 않고 노드 간 균등 분산 |

---

## 4. 스케일링 및 자원 관리(CA추가)

### 4.1 HPA 설정

| 서비스 | target CPU | min | max | 근거 |
| --- | --- | --- | --- | --- |
| fe | 70% | 2 | 4 | 일반 웹서버 |
| be-default | 70% | 2 | 12 | 일반 API, DB 쿼리 병목 시 확장 |
| be-chat | 60% | 2 | 15 | WebSocket 커넥션 유지, 여유 필요 |
| ai | 80% | 2 | 8 | I/O 대기 위주, CPU 여유 큼 |
| livekit | 60% (CPU) + Custom Metrics | 2 | 30 | 미디어 처리, 방 수 기반 스케일링 병행 |

### 4.2 서비스별 HPA target

| 서비스 | target CPU | 근거 |
| --- | --- | --- |
| fe | 70% | 일반 웹서버 |
| be-task | 70% | 일반 API |
| be-chat | 60% | WebSocket 커넥션 유지, 여유 필요 |
| ai | 80% | I/O 대기 위주, CPU 여유 큼 |
| signaling | 70% | 일반 API |
| livekit | 60% (CPU) + Custom Metrics | 미디어 처리, 방 수 기반 스케일링 병행 |

### 4.3 Cluster AutoScaler 설정

Data Node는 Stateful 서비스 안정성을 위해 **autoscale 대상에서 제외**하였다.

| 노드 그룹 | 스펙 | min | max | 용도 |
| --- | --- | --- | --- | --- |
| API/L7 | 2C/4G (t3.medium) | 2 | 10 | fe, task, chat, ai, signaling |
| 미디어/L4 | 2C/4G (t3.medium) | 2 | 30 | livekit |
| 데이터 | 2C/2G (t3.samll) | 3 | - | redis, kafka |

> **CA 동작흐름**
> 
> 1. HPA가 Pod 추가 결정
> 2. 노드에 자리 없으면 Pod → Pending 상태
> 3. CA가 Pending 감지 → 새 EC2 인스턴스 프로비저닝 (2~5분)
> 4. 새 노드 Ready → Pod 스케줄링
> 5. 트래픽 감소 → HPA가 Pod 축소 → 노드 사용률 하락
> 6. 노드 사용률 50% 이하 10분 유지 → CA가 노드 제거

---

## 5. 네트워크 및 서비스 디스커버리

### 5.1 네트워크 구성

| 설정 | 값 |
| --- | --- |
| Pod CIDR | 10.244.0.0/16 |
| Service CIDR | 10.96.0.0/12 |
| CNI | Calico v3.27 (NetworkPolicy 지원) |

### 5.2 네트워크 Calico 선택 근거

| 항목 | Flannel | Calico (iptables dataplane) | Cilium (eBPF dataplane) |
| --- | --- | --- | --- |
| 네트워크 방식 | VXLAN 기반 Overlay | L3 Routing + 필요 시 VXLAN/IPIP | eBPF 기반 dataplane |
| NetworkPolicy | 기본 미지원 | L3/L4 NetworkPolicy 지원 | L3~L7 Policy 지원 |
| Service Routing | kube-proxy (iptables) | kube-proxy (iptables) | eBPF Load Balancer (kube-proxy 제거 가능) |
| 성능 | 보통 (overlay encapsulation 오버헤드) | 높음 (direct routing 가능) | 매우 높음 (iptables bypass) |
| Latency | overlay로 인한 추가 latency | 낮음 | 매우 낮음 |
| 확장성 | 중간 | 높음 | 매우 높음 |
| Observability | 거의 없음 | 제한적 | Hubble 등 강력한 observability |
| 운영 안정성 | 높음 (단순 구조) | 매우 높음 (production 검증) | 비교적 최신 기술 |
| 기능 수준 | 최소 기능 | 균형 잡힌 기능 | 고급 기능 (L7 policy, tracing 등) |
| 적용 환경 | 테스트 / 소규모 cluster | 일반적인 production cluster | 대규모 / 고성능 cluster |

> **Calico 선정 이유:**
> 
> 
> 우리 서비스는 API, Chat, Media 등 여러 서비스로 구성되어 있어 서비스 간 통신 제어를 위한 NetworkPolicy 적용이 필요하다. Flannel은 VXLAN 기반 overlay 네트워크로 구조가 단순하다는 장점이 있지만 NetworkPolicy 지원이 제한적이기 때문에 서비스 환경에는 적합하지 않다고 판단하였다. Cilium은 eBPF 기반 dataplane을 통해 높은 네트워크 성능과 observability를 제공하지만, 현재 서비스 규모에서는 kube-proxy의 iptables rule 수가 병목이 될 정도로 많지 않아 eBPF 도입에 따른 성능 이점이 제한적이다. 따라서 NetworkPolicy 지원, 운영 안정성, 그리고 현재 서비스 규모에 적합한 구조를 고려하여 Calico를 선택하였다.
> 
> 특히 Media SFU는 hostNetwork를 사용하여 외부 UDP 트래픽을 직접 수신하는 구조이기 때문에, 네트워크 보안 측면에서 media 네임스페이스에만 외부 UDP 접근을 허용하고 나머지 네임스페이스는 `deny-all` 정책으로 제한하는 것이 중요한 요구사항있다.
> 
> Calico는 L3/L4 기반 NetworkPolicy를 네이티브로 지원하여 네임스페이스 단위의 세밀한 트래픽 제어가 가능하며, 필요 시 HostEndpoint 정책을 통해 hostNetwork 기반 서비스에도 네트워크 정책을 적용할 수 있다. 또한 Calico는 L3 라우팅 기반 네트워크 구성을 지원하여 overlay 의존도를 줄이고 안정적인 네트워크 성능을 유지할 수 있다.
> 

### 5.3 네트워크 CIDR 할당

```bash
Pod CIDR: 10.244.0.0/16
  ├─ Node 1: 10.244.0.0/24
  ├─ Node 2: 10.244.1.0/24
  ├─ Node 3: 10.244.2.0/24
  └─ Node 4: 10.244.3.0/24

Service CIDR: 10.96.0.0/12
```

### 5.4 트래픽 흐름

<img width="768" height="418" alt="인그레스" src="https://github.com/user-attachments/assets/749b9ca9-546c-4af3-a5e5-ae7e2b3aa7b0" />

> **ALB 선정 근거:** ALB는 HTTP/HTTPS 기반 L7 로드밸런싱을 제공하며, Path 기반 라우팅과 TLS 종료 기능을 지원한다. 우리 서비스에서는 FE, API, Chat Signaling 등 대부분의 트래픽이 HTTP/WebSocket 기반이므로 ALB를 통해 Ingress 역할을 수행하도록 설계하였다. 또한 AWS Managed Load Balancer를 사용함으로써 별도의 Ingress Controller나 L7 Proxy를 직접 운영하지 않아도 되어 운영 복잡도를 줄이고 안정적인 트래픽 처리가 가능하다.
> 

> **NLB 선정 근거:** WebRTC 미디어 트래픽은 UDP 기반 RTP 패킷으로 전달되며 L4 레벨에서 처리되어야 한다. ALB는 UDP 트래픽을 처리할 수 없기 때문에 미디어 서버(SFU) 트래픽은 NLB를 통해 전달하도록 구성하였다. NLB는 L4 로드밸런서로 TCP/UDP 패킷을 그대로 전달하기 때문에 WebRTC 미디어 트래픽 처리에 적합하며 높은 네트워크 처리량과 낮은 지연을 제공한다.
> 

### 5.6. 네임스페이스 구성

| Namespace | 포함 리소스 | 목적 |
| --- | --- | --- |
| `frontend` | Next.js Deployment, Service | 프론트엔드 격리 |
| `backend` | Task/Chat API Deployment, Service | REST/WS 백엔드 |
| `media` | SFU Deployment, TURN DaemonSet, Service | WebRTC 미디어 계층 격리 |
| `ai` | AI Inference Deployment, Service | LLM 프록시 격리 |
| `middleware` | Redis StatefulSet, Kafka StatefulSet | 데이터 레이어 |
| `ingress` | Ingress Controller DaemonSet | HTTP 트래픽 진입점 |
| `monitoring` | Prometheus, Grafana, Loki | 모니터링 |
| `argocd` | ArgoCD Server | GitOps CD |

### 5.5 Service 구성

| Service 이름 | 타입 | 포트 | 대상 |
| --- | --- | --- | --- |
| nextjs-fe-svc | ClusterIP | 80→3000 | FE Deployment |
| task-api-svc | ClusterIP | 80→8080 | Task Deployment |
| chat-api-svc | ClusterIP | 80→8081 | Chat Deployment |
| media-signaling-svc | ClusterIP | 80→3443 | SFU Signaling (TCP만) |
| ai-svc | ClusterIP | 80→8000 | AI Deployment |
| redis-svc | Headless | 6379 | Redis StatefulSet |
| kafka-svc | Headless | 5672 | Kafka StatefulSet |
| rds-external | ExternalName | — | RDS 외부 도메인 |

> Media SFU의 UDP 포트는 Service를 사용하지 않는다. hostNetwork 모드에서 SFU Pod가 노드의 물리 IP로 직접 통신하므로, K8s Service의 ClusterIP 추상화가 불필요하며 오히려 UDP 성능에 불리하다.
> 

### 5.7 Ingress 라우팅

| 도메인 | 경로 | 대상 |
| --- | --- | --- |
| molip.today | /* | nextjs-fe-svc |
| molip.today | /api/task/* | task-api-svc |
| molip.today | /api/chat/* | chat-api-svc |
| molip.today | /api/media/signal/* | media-signaling-svc |
| molip.today | /api/ai/* | ai-svc |

### 5.7 NetworkPolicy

| 규칙 | 설명 |
| --- | --- |
| 기본 | deny all (모든 네임스페이스) |
| frontend ← ingress만 허용 | Ingress에서만 FE 접근 |
| backend-chat ← ingress + frontend + media 허용 | Ingress + FE + SFU Signaling 접근 |
| backend-task ← frontend +media허용 | FE + SFU Signaling 접근 |
| ai ← backend만 허용 | BE에서만 추론 요청 |
| middleware ← backend + media 허용 | BE와 SFU 모두 Redis/Kafka 사용 |
| media ← ingress + 외부 UDP 허용 | Signaling(Ingress) + RTP(외부 UDP) |

> SSR 기반 프론트서버에서 백엔드 호출시 외부도메인인 https://molip.today/api를 호출 하지 않고, 내부 DNS인 http://task-api-svc.backend:8080/api 를 호출하여 불필요한 비용, 레이턴시 증가를 줄인다.
> 

---

# 6. StatefulSet 상세설계

```jsx
cluster
 ├ api-node-pool
 │   ├ worker1
 │   ├ worker2
 │
 ├ media-node-pool
 │   ├ worker3
 │   ├ worker4
 │
 └ data-node-pool
     ├ worker5
     ├ worker6
     └ worker7
  
```

Stateful 서비스(Kafka, Redis 등)는 Pod 재시작 시에도 데이터가 유지되어야 하므로 **스토리지 전략과 데이터 복제 전략을 함께 고려해야 한다.** 일반적으로 Kubernetes 환경에서는 다음 두 가지 접근 방식이 사용된다.

1. **공유 스토리지 기반 방식 (Shared Storage)**
2. **데이터 복제 기반 방식 (Replication)**

아래에서 두 방식을 비교하고, 본 설계에서 선택한 방식과 장애 복구 절차를 설명한다.

---

## 6.1. Stateful 데이터 저장 방식 비교

| 구분 | 공유 스토리지 방식 | 데이터 복제 방식 |
| --- | --- | --- |
| 개념 | Pod가 동일한 네트워크 스토리지를 사용 | 각 노드가 데이터를 복제하여 보관 |
| 대표 기술 | EBS CSI, Ceph, OpenEBS | Kafka replication, Redis replica |
| 데이터 위치 | 외부 스토리지에 저장 | 각 노드의 로컬 디스크에 저장 |
| 장애 시 처리 | Pod를 다른 노드에서 실행 후 기존 볼륨 attach | 복제본 중 하나가 leader/master로 승격 |
| 복구 방식 | 기존 디스크를 재사용 | 데이터 재동기화(replication) |

## 6.2. 공유 스토리지 방식

장점

1. **데이터 이동이 쉬움 :** Pod가 다른 노드에서 바로 실행 가능
2. **복구 과정 단순 :** Pod 재시작 후 기존 데이터 사용
3. **운영 구조 단순**

단점

1. **네트워크 스토리지 성능 문제 :** 로컬 디스크보다 I/O 성능이 낮음
2. **비용 증가 :** 네트워크 스토리지 비용 발생
3. **스토리지 운영 복잡성 :** 스토리지 클러스터 관리 필요

---

## 6.3. 데이터 복제 방식

장점

1. **높은 디스크 성능:** 로컬 SSD 사용 가능
2. **서비스 가용성 확보:** 노드 장애 시 복제본으로 즉시 failover 가능
3. **분산 시스템 구조에 적합:** Kafka, Redis 같은 시스템은 기본적으로 replication 기반

단점

1. **네트워크 replication 트래픽 발생**
2. **디스크 사용량 증가** (replication factor만큼 데이터 증가)
3. **복구 시 재동기화 필요**

---

### 6.3.1. 데이터 복제 방식 선택한 이유

**데이터 복제 기반 방식을 선택하였다.** 선택 이유는 다음과 같다.

**1. 성능 확보**

- Kafka와 Redis는 디스크 I/O 성능이 중요하다.
- Kafka는 로그 기반 append 구조
- Redis는 persistence 시 디스크 I/O 발생
- 네트워크 스토리지보다 **로컬 SSD가 훨씬 높은 IOPS를 제공**한다.

**2. 시스템 특성**

- Kafka와 Redis는 기본적으로 **Replication 기반 분산 시스템**이다.
- Kafka → partition replication
- Redis → master-replica 구조
- 따라서 공유 스토리지보다 **애플리케이션 레벨 복제 구조가 더 자연스럽다.**

**3. 노드 풀 분리 구조와 적합**

- 본 설계에서는 다음과 같이 노드 풀을 분리하였다.
    
    ```
    general nodes  → API
    media nodes    → WebRTC
    data nodes     → Kafka / Redis
    ```
    
- data node에서 로컬 스토리지를 사용하면
    - 디스크 I/O 간섭 감소
    - 네트워크 부하 분산
    - 데이터 서비스 안정성 증가

---

## 6.4. Stateful 클러스터 구성 개요

Stateful 워크로드는 일반 Deployment와 달리 고정된 Pod 이름, 안정적인 네트워크 식별자, Pod별 개별 PVC가 필요하다.

Redis와 Kafka는 각각 복제본 간 역할이 구분되고, 재시작 이후에도 동일한 식별성과 저장소를 유지해야 하므로 Deployment가 아닌 StatefulSet으로 구성한다.

또한 두 서비스 모두 데이터 영속성이 중요하므로, 각 Pod는 삭제·재생성되더라도 기존 볼륨을 다시 마운트하여 이전 상태를 최대한 유지할 수 있어야 한다. 이를 위해 StorageClass는 gp3-stateful, PVC reclaimPolicy는 Retain 기준으로 설계한다.

## 6.5 클러스터 구성 원칙

Stateful 계층은 Kafka 3개, Zookeeper 3개, Redis 3개, Sentinel 3개로 구성하며, 이들 워크로드는 모두 data-node-pool(worker5~7) 에 분산 배치한다.

핵심 목적은 다음과 같다.

- 상태 저장 서비스와 일반 API 워크로드를 분리하여 자원 경합 방지
- 동일 서비스의 복제본을 서로 다른 노드에 배치하여 장애 도메인 분리
- 노드 1대 장애 시에도 quorum 또는 replica 구조를 유지하도록 설계
- Pod 재생성 시 동일 PVC를 다시 연결하여 빠르게 클러스터에 재합류

이상적인 배치 예시는 다음과 같다.

```bash
worker5: kafka-0, zookeeper-0, redis-0, sentinel-0
worker6: kafka-1, zookeeper-1, redis-1, sentinel-1
worker7: kafka-2, zookeeper-2, redis-2, sentinel-2
```

이 구조는 “각 노드에 정확히 번호를 맞춘다”는 의미라기보다는,

각 서비스의 복제본이 서로 다른 노드에 분산되도록 배치한다는 설계 원칙을 의미한다.

이를 위해 StatefulSet에는 anti-affinity를 적용하고, data-node-pool에는 nodeSelector 및 taint/toleration을 적용한다.

## 6.6 Kafka Stateful Set

Kafka는 채팅 메시지와 이벤트성 데이터를 버퍼링하는 메시지 브로커 역할을 한다.

Kafka는 브로커별 ID가 고정되어야 하고, 각 브로커가 자신의 로그 디렉터리를 지속적으로 유지해야 하므로 StatefulSet이 필수적이다.

구성은 Kafka Broker 3개 + Zookeeper 3개로 한다.

Zookeeper 는 Kafka 클러스터의 메타데이터를 관리하는 주체다.

| 서비스 | replica | request | limit | PVC |
| --- | --- | --- | --- | --- |
| zookeeper | 3 | 500m / 512Mi | 1C / 1Gi | gp3 10Gi |
| kafka | 3 | 1C / 2Gi | 2C / 4Gi | gp3 50Gi |

Kafka를 StatefulSet으로 구성하는 이유는 다음과 같다.

- 브로커 ID와 네트워크 식별자가 고정되어야 한다.
- 각 브로커가 자신의 로그 데이터를 담은 PVC를 지속적으로 사용해야 한다.
- 브로커 재시작 이후에도 동일한 identity로 클러스터에 재합류해야 한다.

Kafka는 Redis보다 디스크 의존도가 높고, 메시지 유실 방지가 더 중요하다.

따라서 토픽 기본 정책은 다음과 같이 설정한다.

- replication.factor=3
    - 브로커 1대 장애 시에도 나머지 2대에 데이터가 유지된다.
- min.insync.replicas=2
    - 최소 2개의 replica가 동기화되지 않으면 쓰기를 허용하지 않는다.
- Producer acks=all
    - 복제본까지 안전하게 기록된 뒤 응답

### 6.6.1. Kafka 클러스터 동작 방식

Kafka 계층은 Broker 3대 + Zookeeper 3대로 구성되며, Broker는 각자 독립적인 PVC를 가진다.

채팅 메시지는 Topic의 Partition에 기록되며, 각 Partition은 leader 1개와 follower replica들로 구성된다.

예시: chat-messages 토픽을 partition=6, replication-factor=3으로 생성하면:

- 각 메시지는 특정 partition에 기록됨
- 각 partition은 broker 3대에 복제됨
- producer는 leader partition에 기록
- follower들은 leader를 따라 복제
- consumer group은 partition을 나누어 읽음

이때 roomId를 partition key로 사용하면, 같은 채팅방의 메시지는 항상 같은 partition으로 들어가므로 **방 단위 메시지 순서 보장**이 가능하다.

### 6.6.2. Kafka 장애 시나리오 및 복구 흐름

**1) Kafka Broker 1대 장애**

예: kafka-1 이 실행 중인 worker6 장애

1. worker6 또는 kafka-1 장애 발생
2. 해당 broker가 leader인 partition에 대해 follower 중 하나가 새 leader로 승격
3. producer/consumer가 metadata 갱신 후 다른 broker로 재연결
4. kubelet/controller가 pod 상태 확인
5. kafka-1 pod 재생성
6. 기존 PV 재마운트 → broker가 클러스터 재합류 → replica 재동기화

이 경우 서비스 영향은 보통 짧은 재연결 지연 수준에 머문다.

replication.factor=3, min.insync.replicas=2 이므로 broker 1대 장애 시에도 쓰기 가능 상태를 유지한다.
**2) Broker 2대 이상 동시 장애**

1. broker 2대 이상 장애
2. 일부 partition이 ISR 부족 상태
3. min.insync.replicas=2 조건 미충족 → producer write 실패 가능
4. 살아남은 broker 기준으로 cluster 유지, 복구된 broker가 재합류 후 replica 재구성

이 경우 읽기는 일부 가능할 수 있으나 쓰기는 보호를 위해 차단될 수 있다.

이는 데이터 유실을 막기 위한 의도된 동작이다.

**3) Zookeeper 1대 장애**

1. zookeeper-1 장애
2. 나머지 2대가 quorum 유지
3. Kafka 메타데이터 계층 정상 유지
4. zookeeper-1 재생성 및 재합류

Zookeeper는 3대 중 2대가 살아 있으면 quorum을 유지하므로, 1대 장애 시 서비스는 계속 동작한다.

### 6.6.3. Kafka 대응 전략

Kafka 계층은 “빠른 재시작”보다 데이터 정합성과 로그 보존을 우선한다.

따라서 장애 발생 시 대응 방향은 다음과 같다.

- broker 1대 장애: 자동 leader election + PVC 재사용 기반 재합류
- Zookeeper 1대 장애: quorum 유지로 즉시 서비스 지속
- broker 2대 이상 장애: 쓰기를 제한하여 데이터 유실 방지
- Pod 재생성 시 기존 PVC를 재마운트하여 로그 복구 비용 최소화

즉 Kafka는 장애를 완전히 피하는 구조가 아니라,

장애가 발생해도 메시지 유실 없이 클러스터를 유지하고 복구할 수 있는 구조로 설계하였다.

## 6.7. Redis Stateful Set

Redis는 실시간 세션/캐시/방 상태 공유를 담당하므로 낮은 지연시간과 빠른 장애 복구가 중요하다.

구성은 Redis 3개 + Sentinel 3개로 하며, Redis Pod는 StatefulSet으로, Sentinel은 별도 Deployment로 구성한다.

| 서비스 | replica | request | limit | PVC |
| --- | --- | --- | --- | --- |
| redis | 3 | 500m / 1Gi | 1C / 2Gi | gp3 10Gi |
| sentinel | 3 | 100m / 128Mi | 200m / 256Mi | 없음 |

Redis를 StatefulSet으로 두는 이유는 다음과 같다.

- 각 Redis 인스턴스가 redis-0, redis-1, redis-2처럼 고정된 이름을 가져야 한다.
- 각 인스턴스가 자신의 PVC를 지속적으로 사용해야 한다.
- Master / Replica 재구성 시에도 노드 식별성과 복구 절차가 단순해진다.

기본 구성은 다음과 같다.

- redis-0: 초기 Master
- redis-1, redis-2: Replica
- sentinel-0, sentinel-1, sentinel-2: Master 감시 및 failover 담당

Redis 설정의 핵심은 메모리 기반 고속 처리와 최소한의 영속성 확보 사이의 균형이다.

이를 위해 appendonly yes, appendfsync everysec를 적용하여 장애 시 최근 1초 이내 데이터 손실 가능성만 허용하고, 동시에 RDB 스냅샷도 유지한다.

### 6.7.1. Redis 클러스터 동작 방식

Redis 계층은 Master 1대 + Replica 2대 + Sentinel 3대 구조로 동작한다.

- 클라이언트는 Master에 쓰기 요청
- Replica들은 Master 데이터를 비동기 복제
- Sentinel은 현재 Master 상태를 지속적으로 감시
- Master 장애 시 Sentinel 다수결로 새 Master를 선출
- 기존 Replica는 새 Master를 기준으로 재구성

즉 Redis는 Kafka처럼 메시지 로그를 강하게 보존하는 구조라기보다,

빠른 failover와 서비스 지속성을 우선하는 구조이다.

### 6.7.2. Redis 장애 시나리오

**1) Redis Master 1대 장애**

예: redis-0 장애

1. redis-0 장애 발생
2. Sentinel이 down-after-miliseconds 기준으로 장애 감지
3. Sentinel 다수결로 redis-1 또는 redis-2를 새 Master로 승격
4. 애플리케이션이 새 Master 정보 갱신 후 재연결
5. 기존 redis-0 Pod 재생성 → Replica로 재합류

이 경우 Redis 계층은 보통 5~10초 내 failover가 가능하다.

캐시/세션 계층 특성상 아주 짧은 쓰기 지연은 발생할 수 있지만 전체 서비스 중단으로 이어지지는 않는다.

**2) Redis Replica 1대 장애**

1. redis-1 장애
2. Master는 계속 서비스
3. 나머지 Replica 1대 유지
4. redis-1이 PVC 재사용 또는 초기 동기화 후 Replica로 재합류

Replica 1대 장애는 서비스 영향이 거의 없고, 복제 redundancy만 일시적으로 감소한다

**3) Sentinel 1대 장애**

1. Sentinel-1 장애
2. sentinel 2대가 계속 감시 수행
3. quorom 유지 가능
4. sentinel-1 재기동 후 감시 계층 재합류

Sentinel은 3개 중 2개가 살아 있으면 failover 판단이 가능하므로 1대 장애 시에도 감시 체계는 유지된다

**4) Redis가 올라간 노드 자체 장애**

1. worker5 장애 → redis-0, sentinel-0 동시 손실
2. 남은 sentinel들이 master 장애 감지
3. redis-1 또는 redis-2 승격
4. redis-0 Pod는 다른 node에서 재생성되거나 기존 node 복구 후 재합류

Redis와 Sentinel이 같은 노드에 함께 있었다 하더라도, 전체적으로는 3개 노드에 분산되어 있으므로 남은 2개 Sentinel + 2개 Redis로 failover가 가능하다.

### 6.7.3. Redis 대응 전략

Redis 계층의 목표는 완전 무손실보다는 빠른 장애 복구와 서비스 지속성 확보이다.

따라서 대응 전략은 다음과 같다.

- Master 장애: Sentinel 자동 승격
- Replica 장애: 서비스 지속 후 자동 재합류
- Sentinel 장애: quorum 유지로 감시 지속
- AOF everysec + RDB snapshot으로 최소 영속성 확보

즉 Redis는 세션/캐시/방 상태를 빠르게 복구하는 구조로 설계하며,

데이터베이스처럼 강한 정합성보다 낮은 지연과 짧은 failover 시간을 우선한다.

## 6.8. 공통 배치 원칙

Redis와 Kafka는 모두 상태 저장형 서비스이므로, 일반 API 파드와 동일한 노드에 혼재시키지 않고 stateful 전용 노드 그룹에 배치한다.

또한 동일 서비스 복제본이 한 노드에 몰리지 않도록 anti-affinity를 적용한다.

이 원칙의 목적은 다음과 같다.

- 단일 노드 장애 시 복제본 동시 손실 방지
- 디스크 I/O, 메모리 사용량이 큰 워크로드의 자원 경합 방지
- Stateful Pod 재스케줄링 시 영향 범위 최소화

특히 EBS 기반 PVC는 AZ 종속성과 attach/detach 시간이 존재하므로,

StatefulSet은 빠른 재시작 자체보다 안정적인 재합류와 데이터 보존을 우선하는 방향으로 운영한다.

---

## 7. 배포 전략 및 GitOps 파이프라인

### 7.1 배포 전략

| 서비스 | 전략 | maxUnavailable | maxSurge | 근거 |
| --- | --- | --- | --- | --- |
| FE, Task-BE | RollingUpdate | 25% | 25% | 표준 무중단 |
| Chat-BE, Media Signaling | RollingUpdate | 0% | 1 | WebSocket 끊김 최소화, 미디어 시그널링 끊김 최소화 |
| Media SFU | RollingUpdate | 0% | 1 | 활성 룸 보호. 새 Pod Ready 후에만 기존 종료 |
| AI Server | Recreate | — | — | RUNPOD 대채용 LLM서버 |
| Redis, Kafka | OrderedReady | — | — | 데이터 정합성 |

### 7.2 Probe 설정

| 서비스 | Liveness | Readiness | Startup |
| --- | --- | --- | --- |
| FE | HTTP /health (10s) | HTTP /health (5s) | — |
| BE (Spring) | HTTP /actuator/health (10s) | HTTP /actuator/health (5s) | — |
| Media SFU | HTTP /healthz (15s) | HTTP /ready (5s) — room-count < max일 때만 Ready | HTTP /healthz (60s) |
| AI Server | HTTP /health (15s) | HTTP /health (10s) | HTTP /health (120s) |
| Redis | TCP 6379 (10s) | TCP 6379 (5s) | — |
| Kafka | TCP 5672 (10s) | TCP 5672 (5s) | — |

> SFU의 Readiness Probe가 특별한 이유: SFU Pod가 처리 가능한 룸 수 상한(10룸)에 도달하면, `/ready`가 `false`를 반환하여 새 룸 생성 요청이 이 Pod로 오지 않도록 한다. 이를 통해 개별 Pod의 과부하를 방지한다.
> 

### 7.3 GitOps CI/CD 파이프라인

<img width="1008" height="434" alt="알고시디" src="https://github.com/user-attachments/assets/ab036959-d420-47ff-9f7b-df3c4800944f" />


## 8. SPOF 분석 및 고가용성

### 8.1 SPOF가 아닌 것

| 구성 요소 | 이중화 방식 | 장애 시 동작 |
| --- | --- | --- |
| Master (3대 HA) | kube-vip VIP + etcd 3노드 | 1대 죽어도 과반수(2/3)유지. |
| FE (2 Pod) | Anti-Affinity 2노드 분산 | 1개 죽어도 2개가 유지 |
| Task (2 Pod) | Anti-Affinity 2노드 분산 | 1개 죽어도 유지 |
| Chat (2 Pod) | Anti-Affinity 2노드 분산 | WS 재연결 |
| AI (2 Pod) | Anti-Affinity 2노드분산 | 1개 죽어도 유지 |
| Media SFU (2 Pod) | Anti-Affinity 2노드 분산 | 1 Pod 장애 = 해당 Pod의 2룸만 영향. 나머지 4 Pod의 8룸은 정상 |
| Redis (3 Pod) | Cluster 과반수 | 1개 죽어도 2/3 유지 |
| Kafka (3 Pod) | Zookeper | 메시지 유실 없음 |
| Ingress (DaemonSet 4개) | 모든 노드 | 어떤 노드 죽어도 수신 가능 |

---

## 10. Helm Chart 상세 설계

### 10.1 Chart 디렉토리 구조

```
helm-charts/
├── charts/
│   ├── spring-boot-app/        # 공통 BE Chart (Task/Chat)
│   │   ├── Chart.yaml
│   │   ├── values.yaml         # 기본값
│   │   ├── values-task.yaml
│   │   ├── values-chat.yaml
│   │   └── templates/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       ├── hpa.yaml
│   │       ├── pdb.yaml
│   │       └── networkpolicy.yaml
│   ├── nextjs-app/             # FE 전용
│   ├── media-sfu/              # SFU 전용 (hostNetwork, preStop drain)
│   ├── ai-server/              # AI 전용 (GPU)
│   ├── redis-cluster/          # Redis StatefulSet
│   └── kafka/               # Kafka StatefulSet
└── environments/
    ├── values-dev.yaml
    ├── values-staging.yaml
    └── values-prod.yaml
```

### 10.2 공통 BE Chart — values.yaml (기본값)

```yaml
replicaCount:1
image:
repository: registry/service
tag: latest

service:
port:80
targetPort:8080

resources:
requests:{cpu: 500m,memory: 1Gi}
limits:{cpu: 1500m,memory: 2Gi}

hpa:
enabled:true
minReplicas:1
maxReplicas:3
targetCPUUtilization:70

pdb:
enabled:false
minAvailable:1

probes:
liveness:{path: /actuator/health,initialDelay:30,period:10}
readiness:{path: /actuator/health,initialDelay:20,period:5}

affinity:
antiAffinity:true
redisAffinity:false

configMapRef:""
secretRef:""
```

### 10.3 values-chat.yaml (Chat API 오버라이드)

```yaml
replicaCount:2
image:
repository: registry/chat-api
service:
targetPort:8081
hpa:
minReplicas:2
maxReplicas:5
pdb:
enabled:true
minAvailable:1
affinity:
antiAffinity:true
redisAffinity:true
configMapRef: backend-config
secretRef: db-secret
```

### 10.4 Media SFU Chart — values.yaml

```yaml

replicaCount:5
image:
repository: registry/mediasoup-sfu
tag: latest

hostNetwork:true
dnsPolicy: ClusterFirstWithHostNet

resources:
requests:{cpu: 2000m,memory: 1Gi}
limits:{cpu: 3000m,memory: 2Gi}

hpa:
enabled:true
minReplicas:5
maxReplicas:10
targetCPUUtilization:70
customMetric:
name: sfu_active_rooms
averageValue:"2"

pdb:
enabled:true
minAvailable:3

terminationGracePeriodSeconds:300

ports:
signaling:3443
rtpMin:10000
rtpMax:10100
maxRoomsPerPod:2
```

### 10.5 Helm 배포 명령

```bash

# Chat API 배포
helm install chat-api ./charts/spring-boot-app \
  -n backend -f ./charts/spring-boot-app/values-chat.yaml \
  -f ./environments/values-prod.yaml --set image.tag=v2.1.0

# Media SFU 배포
helm install media-sfu ./charts/media-sfu \
  -n media -f ./environments/values-prod.yaml --set image.tag=v1.5.0

# 롤백
helm rollback chat-api 1 -n backend
```

---

## 11. ArgoCD GitOps 상세 설계

### 11.1 CI/CD 전체 파이프라인

<img width="656" height="622" alt="cicid" src="https://github.com/user-attachments/assets/5b14d67c-f898-464b-ada0-4aa4029cfe7b" />

### 11.2 ArgoCD Application 예시

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
name: media-sfu
namespace: argocd
spec:
project: default
source:
repoURL: https://github.com/our-team/helm-charts.git
targetRevision: main
path: charts/media-sfu
helm:
valueFiles:
- ../../environments/values-prod.yaml
destination:
server: https://kubernetes.default.svc
namespace: media
syncPolicy:
automated:
prune:true
selfHeal:true
```

### 11.3 서비스별 Sync 정책

| Application | Sync | 근거 |
| --- | --- | --- |
| nextjs-fe, task-api, chat-api, ai | Automated | Stateless, 빠른 롤백 가능 |
| media-sfu | Automated (+ PDB 보호) | Stateless이지만 PDB/preStop으로 활성 룸 보호 |
| redis, kafka | Manual | Stateful, 데이터 안전 확인 후 |
| ingress, monitoring | Manual | 인프라 변경은 수동 검증 |

### 11.4 롤백 절차

```bash
# 방법 1 (권장): Git Revert → ArgoCD 자동 반영
git revert HEAD && git push

# 방법 2: ArgoCD UI에서 이전 Revision Sync

# 방법 3: Helm 직접 롤백 (긴급 시)
helm rollback media-sfu 1 -n media
```

---

## 13. 운영 시나리오

### 시나리오 1: 평상시 → 피크 (점진적 증가)

```
[T+0min]  평상시: 노드 2대, 전 서비스 min Pod 가동
          노드 사용률 약 55%

[T+5min]  트래픽 증가 시작
          be-task CPU 70% 도달 → HPA 트리거
          be-task 2 → 4 Pod (15초 내)
          노드 여유 있으므로 즉시 배치

[T+8min]  트래픽 계속 증가
          be-chat CPU 60% 도달 → HPA 트리거
          be-chat 2 → 4 Pod
          be-task 4 → 6 Pod
          노드 2대 request 포화 → 신규 Pod Pending

[T+8min]  CA 발동 → 노드 3대째 프로비저닝 시작

[T+11min] 노드 3대 Ready → Pending Pod 배치 완료

[T+15min] 피크 도달
          be-task 8 Pod / be-chat 6 Pod / signaling 4 Pod
          노드 4~5대 운영 중
          전 서비스 정상 응답
```

### 13.2 시나리오 2: 스파이크 (급격한 트래픽 폭증)

```
[T+0min]  평상시: 노드 2대, min Pod 가동

[T+0min]  이벤트 알림 발송 → 트래픽 10배 급증
          전 서비스 CPU 급등

[T+0.5min] HPA scaleUp (stabilization 0초, 15초마다 4개)
           be-task 2 → 6 Pod
           be-chat 2 → 6 Pod
           대부분 Pending (노드 부족)

[T+1min]  CA 발동 → 노드 3~4대 동시 프로비저닝
          기존 노드의 Pod들은 limit 버스트로 트래픽 처리
          응답 지연 발생하나 서비스 유지

[T+4min]  새 노드 Ready → Pending Pod 일괄 배치

[T+5min]  HPA 추가 스케일업
          be-task 10 Pod / be-chat 10 Pod
          노드 5~6대 운영
          정상화
```

### 13.3 시나리오 3: 노드 장애 (min 상태에서 1대 사망)

```
[T+0min]  평상시: 노드 2대, min Pod 가동
          노드A 장애 발생 → 위의 Pod 전부 종료

[T+0min]  노드B에 남은 Pod들이 전체 트래픽 수용
          request 초과하나 limit 범위 내 버스트
          일부 Pod는 Pending (노드B에 자리 부족)

[T+0.5min] CA 발동 → 새 노드 프로비저닝

[T+3min]  새 노드 Ready → Pending Pod 배치
          min Pod 복원 완료
          Kafka 버퍼의 미처리 채팅 메시지 컨슈밍

[T+5min]  완전 정상화
          사용자 체감: 2~3분간 일부 API 지연, 채팅 메시지 유실 없음
```

---

## 14. Kubeadm의 한계 및 전제 조건

### 14.1 한계

**Control Plane 수동 관리:** etcd 백업, 인증서 갱신, 버전 업그레이드를 운영자가 직접 수행해야 한다.

**스토리지 볼륨 제약:** 온프레미스에서는 NFS 또는 Longhorn 등 별도 스토리지 솔루션이 필요하다.

**로드밸런서 제약:** MetalLB L2 모드는 단일 노드 수신 제약이 있다.

**MAU 1,000만 규모 확장 시**: Worker Node가 50대 이상 필요하며, 이 규모에서는 EKS 전환이 권장된다. Kubeadm으로 50대+ 노드를 운영하려면 Master 3대 HA + 전담 운영 인력이 필수적이다.

### 14.2 전제 조건

- 모든 노드: Ubuntu 22.04, containerd 런타임, swap off
- 방화벽: 6443, 2379-2380, 10250 포트 + UDP 10000-10100 (WebRTC RTP) + UDP 3478, 49152-65535 (TURN)
- GPU 노드 필요 없음 → AI 추론은 별도로 runpod 서버 구동

### 14.3 확장 경로 (Kubeadm → EKS)

| 단계 | 규모 | 인프라 | 독서실 룸 | SFU Pod |
| --- | --- | --- | --- | --- |
| 초기 (현재) | DAU 7.5만 | Kubeadm 4 Worker | 10개 (기본) | 5~10개 |
| 성장기 | DAU 45만 | Kubeadm 15 Worker + Master HA | ~225개 | ~113개 |
| **목표** | **DAU 150만** | **EKS + Karpenter 자동 노드 확장** | **~750개** | **~375개** |

### 14.4 예상 비용 산정

| 서버 | 스펙 | AWS 환산 (월) |
| --- | --- | --- |
| Master 3대 | 각 2 vCPU, 4GB RAM | t3.medium ×3 ~$112 |
| Worker 4대 | 각 2 vCPU, 1GB RAM | t3.small ×4 ~$37 |
| Worker 3대 | 각 2 vCPU, 4GB RAM | t3.medium x3 ~ $112 |
| **합계** | **10대** | **~$261/월 (약 39만원)** + RDS, S3 별도 |