---
type: lab-guide
title: Kolla-Ansible 배포 절차
category: 07-kolla-ansible-lab
tags: [kolla-ansible, ovn]
status: draft
source_note: "대분류 5. Proxmox + Kolla-Ansible 배포 (0622~0628)"
last_updated: 2026-07-18
---

# Kolla-Ansible 배포 절차

## 목표

`globals.yml`과 인벤토리 파일을 작성하고, `kolla-ansible deploy`로
멀티 노드 OpenStack을 실제로 배포한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | [노드 준비](prepare-nodes.md) 완료 상태 |
| 버전/branch | Kolla-Ansible 22.0.0, OpenStack 2026.1 계열 |
| 리소스(CPU/RAM/Disk) | - |
| 네트워크 모드 | OVN + Geneve |

## 단계별 절차

### 1. globals.yml 설정

```yaml
# /etc/kolla/globals.yml 핵심 항목
kolla_base_distro: "ubuntu"
openstack_release: "2026.1"
kolla_internal_vip_address: "<VIP_IP>"
network_interface: "ens18"
neutron_external_interface: "ens19"

# 네트워크 백엔드
neutron_plugin_agent: "ovn"
enable_neutron_provider_networks: "yes"

# 스토리지
enable_cinder: "yes"
cinder_volume_group: "cinder-volumes"

# 고급 서비스
enable_swift: "yes"
enable_octavia: "yes"
enable_haproxy: "yes"
```

> `<VIP_IP>`는 관리망 안에서 아직 쓰이지 않는 IP를 하나 정해서
> 넣는다 — HAProxy/Keepalived가 이 IP를 관리한다. 관련 개념은
> [네트워크·HA 심화](../08-network-ha-deep-dive/index.md) 참고.

### 2. multinode 인벤토리 작성

```ini
# /etc/kolla/multinode
[control]
controller-1 ansible_host=<CONTROLLER_1_IP>
controller-2 ansible_host=<CONTROLLER_2_IP>
controller-3 ansible_host=<CONTROLLER_3_IP>

[network]
controller-1
controller-2
controller-3

[compute]
compute-1 ansible_host=<COMPUTE_1_IP>
compute-2 ansible_host=<COMPUTE_2_IP>

[storage]
storage-1 ansible_host=<STORAGE_1_IP>

[monitoring]
controller-1

[deployment]
localhost       ansible_connection=local
```

### 3. 배포 실행

```bash
source /opt/kolla-venv/bin/activate

# 비밀번호 생성
kolla-genpwd

# 의존성 설치
kolla-ansible -i /etc/kolla/multinode install-deps

# 서버 초기화
kolla-ansible -i /etc/kolla/multinode bootstrap-servers

# 사전 검사 (테스트 이미지 사용)
kolla-ansible -i /etc/kolla/multinode prechecks --use-test-images

# 이미지 선반입 (선택, 타임아웃 방지)
kolla-ansible -i /etc/kolla/multinode pull

# 배포
kolla-ansible -i /etc/kolla/multinode deploy
```

> VIP가 안 붙는 경우가 있다 — [자주 겪는 오류](common-errors.md)의
> keepalived 순환 의존 항목 참고.

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | `deploy`가 에러 없이 끝나고 모든 서비스 컨테이너가 기동 |
| Partial success | 대부분 서비스는 뜨지만 일부(Octavia 등 고급 서비스)에서 실패 |
| Valid failure | install-deps/prechecks 단계에서 버전 조합 문제로 막힘 |
| Invalid result | 인벤토리/네트워크 설정 오류로 deploy 자체가 시작 안 됨 |

## 관련 문서

- [배포 검증](verify-deployment.md)
- [자주 겪는 오류](common-errors.md)
