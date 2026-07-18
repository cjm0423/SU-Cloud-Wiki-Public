---
type: lab-guide
title: 배포 검증
category: 07-kolla-ansible-lab
tags: [kolla-ansible]
status: draft
source_note: "대분류 5. Proxmox + Kolla-Ansible 배포 (0622~0628)"
last_updated: 2026-07-18
---

# 배포 검증

## 목표

`kolla-ansible deploy` 완료 후, Horizon/CLI로 실제 서비스가 정상
동작하는지 확인하고 테스트 VM을 하나 띄워본다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | [배포 절차](deploy-walkthrough.md) 완료 상태 |
| 버전/branch | - |
| 리소스(CPU/RAM/Disk) | - |
| 네트워크 모드 | - |

## 단계별 절차

### 1. post-deploy 및 인증 정보 로드

```bash
kolla-ansible -i /etc/kolla/multinode post-deploy
source /etc/kolla/admin-openrc.sh
```

### 2. 기본 자원 생성

```bash
# External network (provider flat)
openstack network create --external \
  --provider-physical-network physnet1 \
  --provider-network-type flat external-net
openstack subnet create --network external-net \
  --allocation-pool start=<POOL_START>,end=<POOL_END> \
  --no-dhcp --gateway <GATEWAY_IP> \
  --subnet-range <PROVIDER_CIDR> external-subnet
```

### 3. 테스트 VM 생성 및 접속 확인

```bash
openstack server create --image cirros \
  --flavor m1.tiny --network internal-net test-vm

openstack floating ip create external-net
openstack server add floating ip test-vm <FIP>

# 외부에서
ping <FIP>
ssh cirros@<FIP>
```

### 4. Horizon 접속 확인

VIP 주소로 Horizon 대시보드(`https://<VIP_IP>/`)에 접속해서 로그인이
되는지 확인한다.

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | 테스트 VM 생성, FIP 연결, ping/SSH 모두 성공, Horizon 접속 성공 |
| Partial success | VM은 뜨지만 외부 접속(FIP)에서 막힘 |
| Valid failure | 특정 고급 서비스(Octavia 등)만 검증 실패, 핵심 서비스는 정상 |
| Invalid result | 기본 네트워크/이미지 자원 생성부터 실패 |

## 관련 문서

- [배포 절차](deploy-walkthrough.md)
- [자주 겪는 오류](common-errors.md)
