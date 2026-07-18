---
type: lab-guide
title: OpenStack 서비스 수동 설치 절차
category: 06-manual-openstack-install
tags: [proxmox, ha, manual-install]
status: draft
source_note: "대분류 4. Proxmox + OpenStack 수동설치 (0615~0621)"
last_updated: 2026-07-18
---

# OpenStack 서비스 수동 설치 절차

## 목표

Proxmox 위에 여러 VM을 만들어 Controller/Compute/Storage/LB 역할을
나누고, 핵심 OpenStack 서비스를 수동으로 설치해서 멀티 노드 HA
구조를 손으로 이해한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | Proxmox VE (하이퍼바이저) + Ubuntu 22.04 LTS (게스트 VM) |
| 버전/branch | 학습/PoC용 경량 구성 |
| 리소스(CPU/RAM/Disk) | 예시: 총 8 Cores, RAM 24GB, Storage 300GB (제한된 자원 기준 설계) |
| 네트워크 모드 | 2-NIC 구성: 관리망(API/DB/MQ/오버레이) + 외부망(Neutron external) |

## 단계별 절차

### 1. Proxmox 설치

1. Proxmox VE 공식 ISO로 부팅 USB 준비 (Windows는 Rufus, Linux는 `dd`)
2. 설치 마법사에서 대상 디스크(단일 디스크면 ext4, 여러 디스크면
   ZFS), 타임존, 관리자 계정을 설정
3. 설치 완료 후 `https://<서버IP>:8006`으로 웹 UI 접속

```bash
# 중첩 가상화 활성화 (OpenStack KVM 실습에 필수)
echo "options kvm-intel nested=1" > /etc/modprobe.d/kvm-intel.conf
# AMD CPU라면
echo "options kvm-amd nested=1" > /etc/modprobe.d/kvm-amd.conf
modprobe -r kvm-intel && modprobe kvm-intel
```

> Proxmox 버전은 최신이 항상 최선은 아니다. 특정 최신 버전에서
> 하드웨어 인식 충돌(부팅 실패)이 발생하는 사례가 있었고, 한 버전
> 이전으로 내리자 정상 설치됐다. 최신 버전에서 설치가 막히면
> 직전 stable 버전을 먼저 시도해볼 가치가 있다.

### 2. VM 역할 설계 (예시 아키텍처)

제한된 자원 안에서 3-Controller HA + Load Balancer 분리 구조를
구현하는 예시 설계다.

| VM 역할 | 수량 | CPU | RAM | 디스크 | 비고 |
| --- | --- | --- | --- | --- | --- |
| Load Balancer | 1대 | 1 | 1GB | 10GB | HAProxy, Keepalived (VIP 관리) |
| Controller | 3대 | 2 | 4GB | 40GB | Keystone, Glance, Nova-API, DB, MQ |
| Compute | 2대 | 2 | 3.5GB | 50GB | Nova-Compute — **CPU Type: host 필수**(중첩 가상화) |
| Storage | 1대 | 1 | 4GB | OS 20GB + 데이터용 추가 디스크 | Cinder LVM + Swift |

- Compute 노드는 CPU Type을 반드시 `host`로 설정해야 중첩 가상화가
  동작한다
- Storage 노드는 Cinder LVM용으로 빈 디스크를 추가 마운트한다
- 모든 VM에서 Memory Ballooning을 해제하는 것이 안전하다 (DB가
  메모리 부족으로 즉사하는 것을 방지)

### 3. 네트워크 구성 (2-NIC)

| NIC | 역할 |
| --- | --- |
| 관리망 NIC | API, DB, MQ, 오버레이 트래픽 |
| 외부망 NIC | Neutron external (br-ex), IP 없이 UP 상태로만 유지 |

```bash
# 외부망 NIC를 IP 없이 UP 상태로만 (예: ens19)
tee /etc/netplan/51-ens19.yaml << 'EOF'
network:
  version: 2
  ethernets:
    ens19:
      dhcp4: false
      dhcp6: false
EOF
netplan apply
```

### 4. 핵심 서비스 설치 순서

```
1. MariaDB Galera (Controller 노드들) — Quorum 구성
2. RabbitMQ 클러스터 (Controller 노드들)
3. Memcached (Controller 노드들)
4. Keystone (Controller 노드들)
5. Glance (Controller 노드들)
6. Nova (Controller + Compute 노드들)
7. Neutron (Controller + Compute 노드들)
8. Cinder (Controller + Storage 노드)
9. Horizon (Controller 대표 노드 1대)
10. HAProxy + Keepalived (LB 노드)
```

Galera, Keepalived/VIP, HAProxy 등 HA 구성요소의 원리는
[네트워크·HA 심화](../08-network-ha-deep-dive/index.md)에서 별도로
다룬다.

### 5. 네트워크 자원 생성

```bash
source /etc/openstack/admin-openrc.sh

# Provider network (flat)
openstack network create \
  --share --external \
  --provider-physical-network provider \
  --provider-network-type flat provider

openstack subnet create \
  --network provider \
  --allocation-pool start=<POOL_START>,end=<POOL_END> \
  --no-dhcp --gateway <GATEWAY_IP> \
  --subnet-range <PROVIDER_CIDR> provider-subnet

# Self-service network
openstack network create selfservice
openstack subnet create \
  --network selfservice \
  --gateway <SELFSERVICE_GATEWAY> \
  --subnet-range <SELFSERVICE_CIDR> selfservice-subnet

openstack router create router
openstack router add subnet router selfservice-subnet
openstack router set --external-gateway provider router
```

> `<...>` 표시는 실제 환경의 IP 대역으로 바꿔서 사용한다.

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | 모든 서비스가 정상 기동, VM 생성 및 Floating IP 접속까지 확인 |
| Partial success | Controller/Compute까지는 동작하지만 HA(VIP, Galera 등)에서 이슈 발생 |
| Valid failure | 자원 부족(RAM/CPU)으로 일부 서비스 기동 불가 |
| Invalid result | 네트워크 설정 오류로 노드 간 통신 자체가 안 됨 |

## 수동 설치 vs Kolla-Ansible 비교

| 항목 | 수동 설치 | Kolla-Ansible |
| --- | --- | --- |
| 학습 효과 | 높음 (내부 구조 파악) | 낮음 |
| 설치 시간 | 수 일~수 주 | 30~60분 |
| 안정성 | 실수 여지 많음 | 검증된 절차 |
| 권장 용도 | 학습/이해용 | 실제 배포용 |

실제 배포에는 [Kolla-Ansible](../07-kolla-ansible-lab/index.md) 사용을
권장한다.

## 관련 문서

- [자주 겪는 오류](common-errors.md)
- [네트워크·HA 심화](../08-network-ha-deep-dive/index.md)
- [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md)
