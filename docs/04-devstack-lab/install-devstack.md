---
type: lab-guide
title: DevStack 설치
category: 04-devstack-lab
tags: [devstack, installation]
status: draft
source_note: "대분류 2. DevStack 실습 (0518~0524)"
last_updated: 2026-07-18
---

# DevStack 설치

## 목표

`stack.sh`로 단일 노드 OpenStack(DevStack)을 설치하고, CLI로 정상
동작을 확인한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | Ubuntu 22.04 LTS ([실습 환경 구성](environment.md) 완료) |
| 버전/branch | `stable/2023.1` (Antelope) — 브랜치 선택 이유는 [자주 겪는 오류](common-errors.md) 참고 |
| 리소스(CPU/RAM/Disk) | CPU 4코어 이상, RAM 8GB 이상, 디스크 40GB 이상 |
| 네트워크 모드 | 외부 인터넷 연결 필요 |

## 단계별 절차

### 1. stack 전용 사용자 생성

DevStack은 root로 실행할 수 없고, 전용 사용자로 실행해야 한다.

```bash
sudo useradd -s /bin/bash -d /opt/stack -m stack
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
sudo su - stack
```

### 2. DevStack 소스 클론

```bash
git clone https://opendev.org/openstack/devstack
cd devstack
# 반드시 stable 브랜치로 체크아웃 (이유는 common-errors.md 참고)
git checkout stable/2023.1
```

### 3. local.conf 작성

```bash
cat > local.conf << 'EOF'
[[local|localrc]]
ADMIN_PASSWORD=secret
DATABASE_PASSWORD=secret
RABBIT_PASSWORD=secret
SERVICE_PASSWORD=secret

# Self-Service Network 활성화
enable_plugin neutron https://opendev.org/openstack/neutron stable/2023.1

# 실습용 최소 서비스
ENABLED_SERVICES=g-api,g-reg,key,n-api,n-cond,n-cpu,n-novnc,n-sch,placement-api,q-svc,q-agt,q-dhcp,q-l3,q-meta,horizon,mysql,rabbit,tempest

HOST_IP=$(hostname -I | awk '{print $1}')
EOF
```

> 여기서 `secret`은 DevStack 공식 예제에서 쓰는 데모용 비밀번호다.
> 실습 환경 밖(외부에 노출되는 환경)에서는 반드시 다른 값으로
> 바꿔야 한다.

### 4. 설치 실행

```bash
./stack.sh
# 완료까지 약 20~40분 소요
```

### 5. 설치 확인

```bash
source openrc admin admin

openstack service list
openstack network list
openstack image list
```

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | `stack.sh` 완료 후 `openstack service list`에 모든 핵심 서비스가 뜨고, Horizon(`http://<HOST_IP>/dashboard`) 접속 성공 |
| Partial success | 설치는 끝났지만 일부 서비스가 비정상(예: 특정 서비스 상태 down) |
| Valid failure | 스펙 부족(RAM 등)으로 설치 중 OOM 발생 — [자주 겪는 오류](common-errors.md) 참고 |
| Invalid result | 잘못된 브랜치 선택 등으로 설치 자체가 시작되지 않음 |

## 관련 문서

- [자주 겪는 오류](common-errors.md)
- [첫 VM과 네트워크 구성](first-vm-and-network.md)
