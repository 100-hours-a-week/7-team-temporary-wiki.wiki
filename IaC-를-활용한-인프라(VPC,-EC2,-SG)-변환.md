# 1. IaC 툴 조사

## 1.1. IaC 사용이유

IaC(Infrastructure as Code)는 인프라 구축 및 관리를 코드로 자동화하여 일관성, 효율성, 속도, 안정성을 높이고, 휴먼 에러를 줄이며 비용을 절감한다.

현재 단계에서는 단일 인스턴스 구조로 IaC를 사용하지 않아도 즉시 문제가 발생하지 않을 수 있다. 하지만 추후 인프라가 확장되면 네트워크, 보안, 배포 환경이 복잡해질 가능성이 높기 때문에, 사전에 IaC 경험을 확보하고 운영 체계를 표준화하기 위해 IaC 도입을 결정했다.

특히 우리 서비스는 멀티 클라우드(AWS + GCP) 환경을 전제로 운영해야 하므로 IaC의 필요성이 더 크다. 멀티 클라우드 환경에서는 클라우드별 콘솔(GUI)에서 수동으로 인프라를 구성할 경우 다음 문제가 쉽게 발생한다.


설정 불일치 | 동일한 의도의 인프라라도 클라우드별로 설정 방식이 달라, 네트워크/보안 규칙이 서로 다르게 구성될 수 있다.
-- | --
변경 이력 추적 어려움 | 누가 언제 어떤 설정을 바꿨는지 기록이 남기 어렵고, 장애 발생 시 원인 분석과 롤백이 느려진다.
재현성 부족 | 동일한 환경을 재구축하거나 스테이징/운영 환경을 맞추는 과정에서 반복 작업과 실수가 누적된다


IaC를 사용하면 이러한 문제를 코드 기반으로 통제하여, 클라우드가 달라도 인프라 구성을 동일한 기준으로 재현할 수 있다.

## 1.2. IaC 툴 선정

IaC 툴을 선정하기 위해 웹 서칭을 한 결과 다음과 같은 후보군이 나왔다:

- Terraform
- Red Hat Ansible
- AWS CloudFormation
- Chef
- Puppet
- SaltStack
- Azure Resource Manager
- Google Cloud Deployment Manager

우리 서비스는 멀티 클라우드(AWS + GCP) 환경을 전제로 인프라를 운영해야 한다. 따라서 특정 벤더에 종속되는 IaC는 제외했다.

예를 들어 AWS CloudFormation(AWS 전용), Google Cloud Deployment Manager(GCP 전용), Azure Resource Manager(Azure 전용) 는 클라우드가 달라질 때마다 IaC와 운영 방식이 분리되어, 문서/자동화/유지보수 비용이 증가한다.

따라서 최종 IaC 도구는 Terraform으로 선정했다.

Terraform은 VPC, Subnet, Route, Security Group/Firewall, VM 등 클라우드 리소스를 상태(state) 기반으로 관리하며, plan → apply 흐름을 통해 변경사항을 사전에 확인할 수 있다. 또한 AWS와 GCP를 동일한 워크플로로 통합 관리할 수 있어, 멀티 클라우드 운영에 가장 적합하다.

반면 Chef / Puppet / SaltStack 계열은 인스턴스 생성 기능도 존재하지만, 본래 목적은 서버 내부 구성 관리(패키지 설치, 설정파일 배포, 서비스 기동 등)에 가깝다. 멀티 클라우드에서 네트워크/보안/IAM 같은 리소스 수명주기를 이 도구들로 주력 관리하면, 절차 중심 스크립트가 복잡해져 운영 리스크가 커질 수 있다.

Ansible도 IaC에 활용되지만, 접근 방식과 강점이 Terraform과 다르다.

- Ansible: 절차형(Procedural)
    - “어떻게” 만들 것인지를 순서대로 실행한다.
    - 예: VM 생성 → 포트 오픈 → Load Balancer 구성 처럼 작업 절차를 플레이북에 직접 기술한다.
- **T**erraform: 선언형(Declarative)
    - “무엇을” 원하는지만 선언하면, Terraform이 의존성과 적용 순서를 계산해 리소스를 구성한다.
    - 예: VM 3개, Subnet 2개, Load Balancer 1개 같은 목표 상태를 정의하면 된다.

따라서 멀티 클라우드처럼 리소스 의존성이 많고 구성이 복잡해지는 환경에서는, 절차를 사람이 직접 관리해야 하는 Ansible 방식이 플레이북이 비대해지고 운영 리스크가 커질 수 있다. 반면 Terraform은 상태(state) 기반으로 변경을 추적하므로 구성이 단순하고 오류 가능성이 낮다고 판단했다.

또한 Ansible은 많은 리소스를 순차적으로 처리하는 형태가 되기 쉬워, 대규모 인프라 구성 시 실행 시간이 증가할 수 있다. 이런 이유로 “클라우드 리소스 수명주기 관리” 목적의 IaC 도구로는 Terraform이 더 적합했다.

# 2. 코드 결과

```yaml

# provider

provider "google" {
  project = "absolute-surf-484800-i8"
  region  = "asia-northeast3"
  zone    = "asia-northeast3-a"
}

# 회고

```

```yaml

# vm

resource "google_compute_instance" "vm" {
  name         = "molip-big-bang-vm"
  machine_type = "e2-medium"
  zone         = "asia-northeast3-a"

  boot_disk {
    initialize_params {
      image = "ubuntu-os-cloud/ubuntu-2204-lts"
    }
  }

  network_interface {
    subnetwork = google_compute_subnetwork.public.id
    access_config {}
  }

  tags = ["molip-web"]
  
}


```

```yaml

# vpc

resource "google_compute_network" "vpc" {
    name                    = "molip-vpc"
    auto_create_subnetworks = false       # True 면 auto mode(GCP가 각 리전에 기본 서브넷들 자동 생성)
}

```

```yaml

# subnet

variable "region" {
    type    = string
    default = "asia-northeast3"
}

resource "google_compute_subnetwork" "public" {
    name = "molip-subnet-public"
    region = var.region
    network = google_compute_network.vpc.id
    ip_cidr_range = "10.0.0.0/16"
}

```

```yaml

# sg

variable "ssh_source_ranges" {
    type = list(string)
    default = ["0.0.0.0/0"]
}

resource "google_compute_firewall" "allow_web" {
    name    = "molip-allow-web"
    network = google_compute_network.vpc.name
    direction = "INGRESS"
    priority  = 1000

    allow {
        protocol = "tcp"
        ports    = ["80", "443"]
    }
    source_ranges = ["0.0.0.0/0"]
    target_tags   = ["molip-web"]
}

resource "google_compute_firewall" "allow_ssh" {
    name    = "molip-allow-ssh"
    network = google_compute_network.vpc.name

    direction = "INGRESS"
    priority = 1000

    allow {
        protocol = "tcp"
        ports = ["22"]
    }
    source_ranges = var.ssh_source_ranges
    target_tags = ["molip-web"]
}


```
