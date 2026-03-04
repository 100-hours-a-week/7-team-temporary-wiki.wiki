# 쿠버네티스 설계 5단계 - kubeadm
<img width="1036" height="794" alt="image" src="https://github.com/user-attachments/assets/7516b61d-e041-4d82-9c9f-759fe4bb91f1" />


## 1. Kubeadm 도입 배경 및 필요성

### 1.1 기존 AWS Docker 인프라 구조

현재 서비스는 AWS 환경에서 서비스별로 독립된 EC2 인스턴스에 Docker 컨테이너를 배포하고, ALB(Application Load Balancer)로 트래픽을 분배하는 구조로 운영 중이다.

| 구성 요소 | 현재 인프라 | 역할 |
| --- | --- | --- |
| Frontend | EC2 + ASG + Docker (Next.js) | SSR 렌더링, UI 서빙 |
| Task API | EC2 + ASG + Docker (Spring Boot) | 할일/프로젝트 CRUD |
| Chat API | EC2 + ASG + Docker (Spring Boot) | 실시간 채팅 (WebSocket) |
| AI Server | EC2 + Docker  | AI API 호출 |
| 미들웨어 | Redis + Kafka | 캐시, 메시지 큐 |
| DB | RDS MySQL | 데이터 저장 |
| 트래픽 | ALB → Target Group별 라우팅 | L7 로드밸런싱 |

### 1.2 기존 구조의 한계

> **트래픽 특성 변경:** 과거에는 짧은 장애가 발생해도 트래픽이 적은 시간대가 존재했으나, 현재는 상시 트래픽으로 인해 작은 장애도 즉시 사용자에게 영향이 발생한다.사용자가 일정 확인/생성이 불가능해지면, 서비스의 핵심 가치(더 나은 하루)를 제공할 수 없게 되므로 즉각 복구(Self-healing)가 필요하다.

>**다운타임 비용 증가:** 우리 서비스의 핵심은 Task Manager이며, 사용자는 언제든 일정/시간표를 조회·생성·수정할 수 있어야 한다. 일정 기능이 중단되면 “오늘의 계획” 자체가 깨지므로, 짧은 장애라도 서비스 신뢰도 하락으로 직결된다.

> **서비스별 개별 관리 부담:** 6개 서비스가 각각 독립된 EC2 + ASG + Target Group + ALB 규칙으로 구성되어 있어, 서비스 추가 시마다 인프라 리소스를 수동으로 생성해야 한다. 특히 Media Server(WebRTC SFU)는 UDP 트래픽을 처리해야 하므로 ALB가 아닌 NLB를 별도로 구성해야 하는 복잡성이 추가된다.

> **배포 파이프라인 분산:** 각 서비스마다 배포 스크립트/절차/권한/환경변수가 제각각이라 운영자가 관리해야 하는 포인트가 서비스 수만큼 늘어나고, 배포할 때마다 체크·검증·수동 작업이 누적된다. 이 구조는 실수 가능성을 키우며, 장애 시에도 동일한 기준으로 되돌리기/재배포하기가 어려워진다. MAU 1,000만 규모에서는 한 번의 배포 실수가 수십만 명에게 영향을 줄 수 있으므로, 배포 방식을 표준화해 관리 포인트를 줄이는 통합 배포 시스템이 필수적이다.

> **자원 낭비 및 스케일링 한계**: ASG는 EC2 인스턴스 단위로 스케일링하므로 확장에 1-3분이 소요된다. MAU 1,000만 서비스에서 피크 타임에 사용자가 급증하면, 인스턴스 단위의 느린 스케일링으로는 대응이 어렵다.

> **WebRTC 특유의 운영 복잡성**: Media Server(SFU)는 실시간 미디어 스트림을 중계하므로 CPU/네트워크 사용량이 높고, 룸 단위의 세션 상태를 가진다. ASG가 인스턴스를 갑자기 종료하면 해당 룸의 모든 참여자가 끊기는 문제가 있으며, 이를 Graceful하게 처리할 수단이 부족하다.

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

### 2.1 서비스 규모

| 지표 | 수치 | 산정 근거 |
| --- | --- | --- |
| MAU | 10,000,000명 | 목표 규모 |
| DAU | ~1,500,000명 | MAU의 약 15% (일반 서비스 기준) |
| 피크 동시접속 | ~150,000명 | DAU의 약 10%, 저녁 7~11시 집중 |
| 독서실 동시 이용자 | ~50,000명 | 피크 동시접속의 약 1/3이 독서실 사용 |
| 독서실 룸 수 | ~7,000개 | 룸당 평균 6~8명 |
| 평균 RPS | ~5,000 | REST API 기준 |
| 피크 RPS | ~15,000 | 피크 시 3배 |

### 2.2 서비스별 트래픽 분배 (피크 기준)

| 서비스 | 피크 트래픽 | 특성 |
| --- | --- | --- |
| Next.js FE (SSR) | ~6,000 RPS | 페이지 렌더링 주 부하. |
| Task API | ~3,000 RPS | CRUD 위주. DB 의존도 높음 |
| Chat API | ~2,000 RPS + WS 80,000연결 | WebSocket 상시 연결 유지가 핵심 부하 |
| Media Server (SFU) | 50,000명 동시 캠 | WebRTC SFU 중계. CPU/BW 극도로 높음 |
| AI Server | ~500 RPS | 추론 요청, Kafka 비동기 처리 |

### 2.3 Media Server (WebRTC SFU) 트래픽 상세 분석

**룸당 리소스 소모 산정 (최대 10명 룸, Simulcast 적용):**

| 항목 | 수치 | 근거 |
| --- | --- | --- |
| 참여자당 업스트림 | 1 video(300kbps) = 300kbps | 캠 |
| 룸 인바운드 합계 | 10명 × 300kbps = 3Mbps | 모든 참여자의 업스트림 |
| 룸 아웃바운드 합계 | 10명 × 1.07Mbps = 10.7Mbps | |
| 룸당 SFU 총 처리량 | 3 + 10.7 = ~13.7Mbps |  |
| 룸당 CPU (SFU) | 0.8 × 0.237 = ~0.19 vCPU/룸 vCPU | 10명 DTLS/SRTP + 패킷 포워딩 |

**SFU Pod 1개당 수용 능력:**

| 항목 | 수치 |
| --- | --- |
| Pod CPU 할당 | 2000m (2 vCPU) |
| SFU 가용 CPU | ~1.8 vCPU (시스템 오버헤드 제외) |
| 수용 룸 수 | 1.8 ÷ 0.19 ≈ 9룸 |
| 수용 참여자 | 9룸 × 10명 = ~90명 |
| 네트워크 대역폭 | 9룸 × 13.7Mbps = ~123Mbps |

> SFU의 패킷 포워딩 부하는 참가자 수에 따라 N×(N−1)에 비례한다. 예를 들어 20명 룸은 약 380개의 포워딩 경로(20×19)가 발생하지만, 10명 룸은 90개(10×9)로 감소한다. 이로 인해 동일한 SFU Pod에서 더 많은 룸을 처리할 수 있으며, 설계에서는 Pod 1개당 약 9개의 10명 룸을 수용 가능하도록 산정하였다.
> 

**MAU 1,000만 피크 시 확장 산정:**

| 항목 | 수치 |
| --- | --- |
| 피크 동시접속 | ~150,000명 |
| 독서실 동시 이용(추정 10%) | ~15,000명 |
| 필요 룸 수 | 15,000 ÷ 20 = 750룸 |
| 필요 SFU Pod | 750 ÷ 2 = 375개 |
| Worker Node (노드당 3 Pod) | 375 ÷ 3 ≈ 125대 |

> 본 Kubeadm 설계에서는 초기 서비스 구간(Worker 4대)으로 구현하되, 위 계산을 근거로 확장 경로를 명확히 제시한다.
> 

### 2.4 초기 구간 축소 설계 근거

MAU 1,000만을 목표로 하되, 초기에는 전체 트래픽의 5~10%에서 시작한다.

| 지표 | 초기 (5%) | 성장기 (30%) | 목표 (100%) |
| --- | --- | --- | --- |
| DAU | ~75,000 | ~450,000 | ~1,500,000 |
| 피크 동시접속 | ~7,500 | ~45,000 | ~150,000 |
| 독서실 동시 이용 | ~750 | ~4,500 | ~15,000 |
| 독서실 룸 수 | 10개 (기본) | ~225개 | ~750개 |
| SFU Pod | 5~6개 | ~113개 | ~375개 |
| Worker Node | 3대 | ~15대 | ~50대+ (EKS 전환) |

**초기 4대 Worker Node 기준 설계**

| 서비스 | 산정 근거 | 기본 Pod | HPA Max |
| --- | --- | --- | --- |
| Next.js FE | 300 RPS ÷ 100/Pod = 3 | 3 | 6 |
| Task API | 150 RPS ÷ 80/Pod = 1.9 | 2 | 4 |
| Chat API | WS 4,000연결 ÷ 2,000/Pod = 2 | 2 | 5 |
| Media SFU | 사용자생성 pod당 최대 9룸/Pod | 4 | 10 |
| AI Server | 25 RPS, GPU 고정 | 1 | 2 |
| Redis | Cluster 최소 | 3 | — |
| Kafka | 미러링 최소 | 2 | — |
| TURN Relay | NAT 통과 보조, 노드당1개 | 4 | — |

---

## 3. 클러스터 아키텍처 설계

### 3.1 노드 구성

| 노드 | IP | 스펙 | 역할 |
| --- | --- | --- | --- |
| Master 1 | 192.168.1.10 | 2 vCPU, 4GB RAM, 50GB SSD | Control Plane |
| Master 2 | 192.168.1.11 | 2 vCPU, 4GB RAM, 50GB SSD | Control Plane |
| Master 3 | 192.168.1.12 | 2 vCPU, 4GB RAM, 50GB SSD | Control Plane |
| VIP | 192.168.1.100 | — | kube-vip제공,kubectl/kubelet이 VIP로 apiserver접근 |
| Worker 1 | 192.168.1.21 | 4 vCPU, 16GB RAM, 200GB SSD | 일반 워크로드 + SFU |
| Worker 2 | 192.168.1.22 | 4 vCPU, 16GB RAM, 200GB SSD | 일반 워크로드 + SFU |
| Worker 3 | 192.168.1.23 | 4 vCPU, 16GB RAM, 200GB SSD | 일반 워크로드 + SFU |
| Worker 4 | 192.168.1.24 | 4 vCPU, 16GB RAM, 200GB SSD | 일반 워크로드 + SFU |

> **Master Node 3대 근거:** etcd는 Raft합의 알고리즘을 사용하며, 과반수(quorum)가 유지되어야 쓰기가 가능하기때문에 3대중 1대가 죽어도 과반수(2/3)가 유지되어 클러스터가 정상 동작한다. 2대면 1대 죽으면 과반수 실패(1/2), 4대면 2대 죽어야 실패인데 3대와 내결함성이 같아 비용대비 효율이 낮다.

> **kube-vip를 사용한 VIP**: kubectl, kubelet등은 apiserver에 요청을 보내야하는데 master가 3개인경우 어디로 보내야하는지 모른다. kube-vip가 vip(192.168.1.100)을 제공하고 vip는 항상 현재 leader master를 가리키고 있는다. leader가 죽으면 kube-vip가 VIP를 다른 master로 자동이전(2~3초)하기때문에 kubectl, kubelet입장에서는 항상 같은 ip로 접근가능하다. 

> **Master Node 스펙 근거**:  Control Plane 컴포넌트(apiserver, etcd, scheduler, controller-manager, kube-proxy, calico-node) 합산 CPU ~1 vCPU, MEM ~2Gi. 2 vCPU / 4GB는 2배 여유를 확보한 수준이다. etcd는 디스크 I/O가 병목이므로 SSD를 사용한다.

> **Worker Node 4대 근거**: SFU Pod가 hostNetwork를 사용하므로 노드당 1개만 배치 가능하다. 4대면 기본 SFU 4개로 룸 8개를 커버하며, 노드 1대 장애 시에도 전체의 25%만 손실된다. 4대(4 vCPU)가 비용 $280로 가성비를 챙길 수 있으며 가용성도 유지할수있다.
> 

### 3.2 노드별 Pod 분산 배치

<img width="900" height="601.7" alt="image" src="https://github.com/user-attachments/assets/c17868a1-124d-4007-9c47-40a1aa2b7cc5" />


|  | Worker 1 | Worker 2 | Worker 3 | Worker 4 |
| --- | --- | --- | --- | --- |
| Ingress (DaemonSet) | 기본 | 기본 | 기본 | 기본 |
| FE Pod | 1개 | 1개 | 1개 | — |
| Task Pod | 1개 | — | — | 1개 |
| Chat Pod | — | 1개 | — | 1개 |
| Media SFU Pod | 1개 | 1개 | 1개 | 1개 |
| AI Pod | — | — | 1개  |  |
| TURN Relay (DaemonSet) | 기본 | 기본 | 기본 | 기본 |
| Redis | redis-0 | redis-1 | redis-2 |  |
| Kafka | kafka-0 | — | — | kafka-1 |
| ArgoCD | 1개 |  |  |  |
| Prometheus + Grafana |  | 1개 |  |  |
| promtail (DaemonSet) | 기본 | 기본 | 기본 | 기본 |
| node-exporter (DaemonSet) | 기본 | 기본 | 기본 | 기본 |
| **CPU request 합계** | ~2.4 vCPU | ~2.4 vCPU | ~2..1vCPU | ~2.3 vCPU |
| **MEM request 합계** | ~1.9Gi | ~1.9Gi | ~1.5Gi | ~1.7Gi |

### 3.3 네임스페이스 구성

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

---

## 4. 서비스별 배포 설계

### 4.1 전체 리소스 명세

| 서비스 | K8s 리소스 | Pods | HPA Max | CPU Req/Lim | MEM Req/Lim | Port | 배포전략 | Probe |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Next.js FE | Deploy+ClusterIP | 3 | 6 | 100m/1000m | 128/1Gi | 3000 | Rolling | L+R |
| Task API | Deploy+ClusterIP | 2 | 4 | 500m/1500m | 512Mi/2Gi | 8080 | Rolling | L+R |
| Chat API | Deploy+ClusterIP | 2 | 4 | 200m/1500m | 512Mi/2Gi | 8081 | Rolling | L+R |
| Media SFU | Deploy+Headless+hostNetwork | 4 | 10 | 1500m/3000m | 512Mi/2Gi | UDP 10000-10100 | Rolling(maxUnavail:0) | custom |
| TURN Relay | DaemonSet+hostNetwork | 노드당1 | — | 100m/1000m | 128Mi/1Gi | UDP 3478, 49152-65535 | Rolling | L(UDP) |
| AI Server | Deploy+ClusterIP | 1 | 2 | 100m/500m |  64Mi/512Mi | 8000 | Recreate | Startup+L+R |
| Redis | STS+Headless | 3 | — | 100m/1000m | 128Mi/2Gi | 6379 | Ordered | L(tcp) |
| Kafka | STS+Headless | 2 | — | 100m/1000m | 256Mi/2Gi | 5672 | Ordered | L(tcp) |
| ArgoCD | STS+Headless | 1 | — | 100m/500m | 256Mi/512Mi | 8080 | Recreate | L+R |
| Prometheus+Grafana | STS+Headless | 1 | — | 200m/500m | 256Mi/1Gi | 9090,3000 | Recreate | L+R |
| Ingress | DaemonSet | 노드당1 | — | 200m/500m | 256Mi/512Mi | 80,443 | Rolling | L+R |

**전체**: 기본 19개 Pod + DaemonSet 16개 = 총 35개. HPA 최대 시 56개.

### 4.2 Pod 배치 규칙

| 규칙 | 대상 | 설정 | 효과 |
| --- | --- | --- | --- |
| Anti-Affinity (preferred) | FE, Task, Chat, AI | `topologyKey: hostname` | 같은 서비스 Pod 다른 노드 분산 |
| Anti-Affinity (required) | Redis, RabbitMQ | `topologyKey: hostname` | 반드시 다른 노드 |
| Anti-Affinity (preferred) | Media SFU | `topologyKey: hostname` | SFU Pod 노드 간 분산 |
| Affinity (preferred) | Task, Chat | Redis Pod와 같은 노드 | 캐시 latency 최소화 |
| DaemonSet | Ingress, TURN, promtail, exporter | — | 모든 Worker에 1개씩 |

---

## 5. 네트워크 및 서비스 디스커버리

### 5.1 네트워크 구성

| 설정 | 값 |
| --- | --- |
| Pod CIDR | 10.244.0.0/16 |
| Service CIDR | 10.96.0.0/12 |
| CNI | Calico v3.27 (NetworkPolicy 지원) |

### 5.2 네트워크 Calico 선택 근거

항목 | Flannel | Calico (iptables dataplane) | Cilium (eBPF dataplane)
-- | -- | -- | --
네트워크 방식 | VXLAN 기반 Overlay | L3 Routing + 필요 시 VXLAN/IPIP | eBPF 기반 dataplane
NetworkPolicy | 기본 미지원 | L3/L4 NetworkPolicy 지원 | L3~L7 Policy 지원
Service Routing | kube-proxy (iptables) | kube-proxy (iptables) | eBPF Load Balancer (kube-proxy 제거 가능)
성능 | 보통 (overlay encapsulation 오버헤드) | 높음 (direct routing 가능) | 매우 높음 (iptables bypass)
Latency | overlay로 인한 추가 latency | 낮음 | 매우 낮음
확장성 | 중간 | 높음 | 매우 높음
Observability | 거의 없음 | 제한적 | Hubble 등 강력한 observability
운영 안정성 | 높음 (단순 구조) | 매우 높음 (production 검증) | 비교적 최신 기술
기능 수준 | 최소 기능 | 균형 잡힌 기능 | 고급 기능 (L7 policy, tracing 등)
적용 환경 | 테스트 / 소규모 cluster | 일반적인 production cluster | 대규모 / 고성능 cluster

> **Calico 선정 이유:**
> 
> 
> 우리 서비스는 API, Chat, Media 등 여러 서비스로 구성되어 있어 서비스 간 통신 제어를 위한 NetworkPolicy 적용이 필요하다. Flannel은 VXLAN 기반 overlay 네트워크로 구조가 단순하다는 장점이 있지만 NetworkPolicy 지원이 제한적이기 때문에 서비스 환경에는 적합하지 않다고 판단하였다. Cilium은 eBPF 기반 dataplane을 통해 높은 네트워크 성능과 observability를 제공하지만, 현재 서비스 규모에서는 kube-proxy의 iptables rule 수가 병목이 될 정도로 많지 않아 eBPF 도입에 따른 성능 이점이 제한적이다. 따라서 NetworkPolicy 지원, 운영 안정성, 그리고 현재 서비스 규모에 적합한 구조를 고려하여 Calico를 선택하였다.
> 
> 특히 Media SFU는 hostNetwork를 사용하여 외부 UDP 트래픽을 직접 수신하는 구조이기 때문에, 네트워크 보안 측면에서 media 네임스페이스에만 외부 UDP 접근을 허용하고 나머지 네임스페이스는 `deny-all` 정책으로 제한하는 것이 중요한 요구사항있다. 
> 
> Calico는 L3/L4 기반 NetworkPolicy를 네이티브로 지원하여 네임스페이스 단위의 세밀한 트래픽 제어가 가능하며, 필요 시 HostEndpoint 정책을 통해 hostNetwork 기반 서비스에도 네트워크 정책을 적용할 수 있다. 또한 Calico는 L3 라우팅 기반 네트워크 구성을 지원하여 overlay 의존도를 줄이고 안정적인 네트워크 성능을 유지할 수 있다.
>

### 5.3 네트워크 구성

```bash
Pod CIDR: 10.244.0.0/16
  ├─ Node 1: 10.244.0.0/24
  ├─ Node 2: 10.244.1.0/24
  ├─ Node 3: 10.244.2.0/24
  └─ Node 4: 10.244.3.0/24

Service CIDR: 10.96.0.0/12
```

### 5.4 트래픽 흐름

<img width="595" height="285" alt="image" src="https://github.com/user-attachments/assets/8df84414-ef06-431d-ae56-e4468fab362d" />

> 핵심은 HTTP 트래픽과 WebRTC 미디어 트래픽이 다른 경로를 탄다는 것이다. HTTP는 Ingress를 통해 L7 라우팅되지만, WebRTC의 UDP 미디어 패킷은 hostNetwork를 통해 SFU Pod에 직접 도달한다. Signaling(룸 입장, 미디어 협상)만 Ingress를 경유한다.
> 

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

### 5.6 Ingress 라우팅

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
| backend-chat ← ingress + frontend +  media 허용 | Ingress + FE + SFU Signaling 접근 |
| backend-task ← frontend +media허용 | FE + SFU Signaling 접근 |
| ai ← backend만 허용 | BE에서만 추론 요청 |
| middleware ← backend + media 허용 | BE와 SFU 모두 Redis/Kafka 사용 |
| media ← ingress + 외부 UDP 허용 | Signaling(Ingress) + RTP(외부 UDP) |

> SSR 기반 프론트서버에서 백엔드 호출시 외부도메인인 https://molip.today/api를 호출 하지 않고, 내부 DNS인 http://task-api-svc.backend:8080/api 를 호출하여 불필요한 비용, 레이턴시 증가를 줄인다.
> 

---

## 6. 스케일링 및 자원 관리

### 6.1 HPA 설정

| 서비스 | 메트릭 | 임계값 | min | max | 비고 |
| --- | --- | --- | --- | --- | --- |
| FE | CPU | 70% | 3 | 6 | SSR 부하 기준 |
| AI | CPU | 70% | 1 | 2 | LLM호출 증가시 확장 |
| Task API | CPU | 70% | 2 | 4 | DB 쿼리 병목 시 확장 |
| Chat API | CPU + connections | 70% / 2000conn | 2 | 5 | WebSocket 연결 기반 |
| Media SFU | CPU + room count | 70% / 2rooms | 5 | 10 | 커스텀 메트릭: Pod당 활성 룸 수 기반 확장 |

### 6.3 PDB (Pod Disruption Budget)

| 서비스 | minAvailable | 효과 |
| --- | --- | --- |
| FE | 1 | 3개 중 1개 항상 유지 |
| Task | 1 | 2개 중 1개 유지 |
| Chat | 1 | 2개 중 1개 유지 |
| AI | 1 | 1개 유지 |
| Media SFU | 3 | 5개 중 3개 유지 / 기본 10룸 중 6룸 이상 보호 |
| Redis | 1 | 1개 유지 |
| Kafka | 1 | 1개 유지 |

---

## 7. 배포 전략 및 GitOps 파이프라인

### 7.1 배포 전략

| 서비스 | 전략 | maxUnavailable | maxSurge | 근거 |
| --- | --- | --- | --- | --- |
| FE, Task | RollingUpdate | 25% | 25% | 표준 무중단 |
| Chat API | RollingUpdate | 0% | 1 | WebSocket 끊김 최소화 |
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

<img width="504" height="217" alt="image 2" src="https://github.com/user-attachments/assets/fdd5050b-954f-4e04-a90a-e10df976bbab" />

---

## 8. SPOF 분석 및 고가용성

### 8.1 SPOF가 아닌 것

| 구성 요소 | 이중화 방식 | 장애 시 동작 |
| --- | --- | --- |
| Master (3대 HA) | kube-vip VIP + etcd 3노드 | 1대 죽어도 과반수(2/3)유지. |
| FE (3 Pod) | Anti-Affinity 3노드 분산 | 1개 죽어도 2개가 유지 |
| Task (2 Pod) | Anti-Affinity 분산 | 1개 죽어도 유지 |
| Chat (2 Pod) | Anti-Affinity 분산 | WS 재연결 |
| AI (2 Pod) | Anti-Affinity 분산 | 1개 죽어도 유지 |
| Media SFU (5 Pod) | Anti-Affinity 3노드 분산 | 1 Pod 장애 = 해당 Pod의 2룸만 영향. 나머지 4 Pod의 8룸은 정상 |
| TURN (DaemonSet 4개) | 모든 노드 배치 | 1노드 죽어도 나머지가 릴레이 |
| Redis (3 Pod) | Cluster 과반수 | 1개 죽어도 2/3 유지 |
| Kafka (2 Pod) | 미러링 | 메시지 유실 없음 |
| Ingress (DaemonSet 4개) | 모든 노드 | 어떤 노드 죽어도 수신 가능 |

### 8.2 잔여 SPOF

| 구성 요소 | 위험 | 완화 방안 | 허용 근거 |
| --- | --- | --- | --- |
| SFU Pod 장애 | 해당 Pod의 룸만 끊김 | 클라이언트 자동 재연결 → 다른 SFU Pod에 새 룸 생성. PDB로 동시 종료 제한 | 전체 서비스 장애가 아닌 부분 영향 |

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
replicaCount: 1
image:
  repository: registry/service
  tag: latest

service:
  port: 80
  targetPort: 8080

resources:
  requests: { cpu: 500m, memory: 1Gi }
  limits: { cpu: 1500m, memory: 2Gi }

hpa:
  enabled: true
  minReplicas: 1
  maxReplicas: 3
  targetCPUUtilization: 70

pdb:
  enabled: false
  minAvailable: 1

probes:
  liveness: { path: /actuator/health, initialDelay: 30, period: 10 }
  readiness: { path: /actuator/health, initialDelay: 20, period: 5 }

affinity:
  antiAffinity: true
  redisAffinity: false

configMapRef: ""
secretRef: ""
```

### 10.3 values-chat.yaml (Chat API 오버라이드)

```yaml
replicaCount: 2
image:
  repository: registry/chat-api
service:
  targetPort: 8081
hpa:
  minReplicas: 2
  maxReplicas: 5
pdb:
  enabled: true
  minAvailable: 1
affinity:
  antiAffinity: true
  redisAffinity: true
configMapRef: backend-config
secretRef: db-secret
```

### 10.4 Media SFU Chart — values.yaml

```yaml
replicaCount: 5
image:
  repository: registry/mediasoup-sfu
  tag: latest

hostNetwork: true
dnsPolicy: ClusterFirstWithHostNet

resources:
  requests: { cpu: 2000m, memory: 1Gi }
  limits: { cpu: 3000m, memory: 2Gi }

hpa:
  enabled: true
  minReplicas: 5
  maxReplicas: 10
  targetCPUUtilization: 70
  customMetric:
    name: sfu_active_rooms
    averageValue: "2"

pdb:
  enabled: true
  minAvailable: 3

terminationGracePeriodSeconds: 300

ports:
  signaling: 3443
  rtpMin: 10000
  rtpMax: 10100
  maxRoomsPerPod: 2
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

<img width="328" height="311" alt="image 3" src="https://github.com/user-attachments/assets/28337f3c-0b2a-4cbf-8760-149d0975016a" />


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
      prune: true
      selfHeal: true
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

## 12. 핵심 매니페스트(YAML) 예시

### 12.1 Media SFU Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: media-sfu
  namespace: media
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0     # 기존 Pod를 먼저 죽이지 않음
      maxSurge: 1
  selector:
    matchLabels:
      app: media-sfu
  template:
    metadata:
      labels:
        app: media-sfu
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "3443"
    spec:
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet
      terminationGracePeriodSeconds: 300
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: media-sfu
                topologyKey: "kubernetes.io/hostname"
      containers:
        - name: mediasoup-sfu
          image: registry/mediasoup-sfu:latest
          ports:
            - containerPort: 3443
              protocol: TCP
          resources:
            requests:
              cpu: "2000m"
              memory: "1Gi"
            limits:
              cpu: "3000m"
              memory: "2Gi"
          env:
            - name: RTP_MIN_PORT
              value: "10000"
            - name: RTP_MAX_PORT
              value: "10100"
            - name: ANNOUNCED_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.hostIP    # 노드의 공인 IP를 SFU에 전달
            - name: REDIS_URL
              valueFrom:
                configMapKeyRef:
                  name: media-config
                  key: REDIS_URL
          startupProbe:
            httpGet:
              path: /healthz
              port: 3443
            failureThreshold: 12
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3443
            periodSeconds: 15
          readinessProbe:
            httpGet:
              path: /ready      # room-count < max일 때만 200
              port: 3443
            periodSeconds: 5
          lifecycle:
            preStop:
              exec:
                command:
                  - /bin/sh
                  - -c
                  - |
                    curl -X POST http://localhost:3443/admin/drain
                    while [ $(curl -s http://localhost:3443/admin/room-count) -gt 0 ]; do
                      sleep 10
                    done
```

### 12.2 Chat API Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chat-api
  namespace: backend
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: chat-api
  template:
    spec:
      terminationGracePeriodSeconds: 60
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: chat-api
                topologyKey: "kubernetes.io/hostname"
        podAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 50
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: redis
                topologyKey: "kubernetes.io/hostname"
      containers:
        - name: chat-api
          image: registry/chat-api:latest
          ports:
            - containerPort: 8081
          resources:
            requests: { cpu: "500m", memory: "1Gi" }
            limits: { cpu: "1500m", memory: "2Gi" }
          envFrom:
            - configMapRef: { name: backend-config }
            - secretRef: { name: db-secret }
          livenessProbe:
            httpGet: { path: /actuator/health, port: 8081 }
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /actuator/health, port: 8081 }
            initialDelaySeconds: 20
            periodSeconds: 5
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 5 && kill -SIGTERM 1"]
```

### 12.3 Redis StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: middleware
spec:
  serviceName: redis-svc
  replicas: 3
  podManagementPolicy: OrderedReady
  selector:
    matchLabels:
      app: redis
  template:
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: redis
              topologyKey: "kubernetes.io/hostname"
      containers:
        - name: redis
          image: redis:7-alpine
          ports: [{ containerPort: 6379 }]
          resources:
            requests: { cpu: "500m", memory: "1Gi" }
            limits: { cpu: "1000m", memory: "2Gi" }
          livenessProbe:
            tcpSocket: { port: 6379 }
            periodSeconds: 10
          volumeMounts:
            - name: redis-data
              mountPath: /data
  volumeClaimTemplates:
    - metadata: { name: redis-data }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests: { storage: 10Gi }
```

### 12.4 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
  namespace: ingress
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"    # WebSocket 유지
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: nextjs-fe-svc, port: { number: 80 } } }
    - host: api.example.com
      http:
        paths:
          - path: /task
            pathType: Prefix
            backend: { service: { name: task-api-svc, port: { number: 80 } } }
          - path: /chat
            pathType: Prefix
            backend: { service: { name: chat-api-svc, port: { number: 80 } } }
          - path: /media/signal
            pathType: Prefix
            backend: { service: { name: media-signaling-svc, port: { number: 80 } } }
          - path: /ai
            pathType: Prefix
            backend: { service: { name: ai-svc, port: { number: 80 } } }
```

---

## 13. 운영 시나리오

### 13.1 시나리오 1: Worker Node 2 다운

**죽는 Pod**: FE-2, Chat-1, SFU-3, SFU-4(각각 활성 2룸), Redis-1, Kafka-1, TURN, Ingress, promtail

**즉시 유지:**

- FE-1(N1) + FE-3(N3) → FE 서비스 유지
- Task-1(N1) → Task 유지
- Chat-2(N1) → WebSocket 재연결 대기
- SFU-1, SFU-2(N1) + SFU-5(N3) → 나머지 6룸 정상
- SFU-3, SFU-4의 4룸(최대 80명) 참여자는 끊김 → 클라이언트 자동 재연결 → 나머지 SFU에 새 룸 생성
- Redis-0(N1) + Redis-2(N3) → 과반수 유지
- Ingress(N1, N3) → 트래픽 유지

**자동 복구 (~1분):**

- Scheduler가 남은 노드에 Chat, SFU, FE Pod 재생성
- SFU 장애 룸 참여자: 약 10~15초 내 다른 SFU에서 새 룸 합류

### 13.2 시나리오 3: 독서실 피크 (룸 자동 확장 + SFU HPA 연동)

**상황**: 시험기간, 독서실 입실 폭주

```
시점 0 (평상시):
  [룸1: 12명] [룸2: 8명] ... [룸10: 0명]
  SFU Pod 5개 (각 2룸씩) → 여유 있음

시점 1 (입실 급증):
  [룸1: 20명] [룸2: 20명] ... [룸9: 18명] [룸10: 10명 ← 50% 도달!]
  → 백엔드 Room Manager가 룸11 생성
  → SFU Pod-3에 룸11 배정 (아직 2룸 미만 Pod가 있으면 거기로)

시점 2 (계속 입실):
  모든 5 Pod가 2룸씩 꽉 참 (10룸 + 추가 1~2룸)
  → HPA 감지: sfu_active_rooms 평균 > 2
  → SFU Pod 5 → 6개로 확장

시점 3 (피크):
  총 16룸 운영, SFU 8 Pod
  [룸1~16: 평균 17명] = 동시 약 270명 캠 공유
  → 모든 확장이 자동 (백엔드 룸 생성 + K8s HPA Pod 확장)

시점 4 (시험 종료 후):
  퇴실 증가 → 빈 룸 발생 → 빈 룸 2개 이상이면 축소
  → 기본 10룸으로 복귀
  → SFU Pod의 룸 수 감소 → HPA가 5분 대기 후 축소
  → drain: 해당 Pod의 룸 자연 종료 후 Pod 삭제
  → 기본 5 Pod로 복귀
```

**핵심**: 룸 생성은 백엔드 로직이 담당하고, SFU Pod 확장은 K8s HPA가 담당한다. 두 계층이 `sfu_active_rooms` 메트릭으로 자연스럽게 연동된다.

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
| Master 3대 | 각 2 vCPU, 4GB RAM | t3.medium ×3 ~$90 |
| Worker 4대 | 각 4 vCPU, 16GB RAM | m5.large ×4 ~$280 |
| **합계** | **7대** | **~$370/월 (약 49만원)** + RDS, S3 별도 |