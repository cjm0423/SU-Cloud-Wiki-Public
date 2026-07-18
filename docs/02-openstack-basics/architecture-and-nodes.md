---
type: concept
title: 아키텍처와 노드 구성
category: 02-openstack-basics
tags: [openstack, architecture, nova]
status: draft
source_note: "대분류 1. OpenStack 개념 (0511~0517) / 대분류 3. VM 위 Docker 3-tier 배포 (0525~0531)"
last_updated: 2026-07-18
---

# 아키텍처와 노드 구성

## 한줄 정의

OpenStack 배포는 보통 API·DB·스케줄러가 올라가는 **Controller Node**와,
실제 VM이 구동되는 **Compute Node**로 역할이 나뉜다.

## 왜 필요한가

VM을 실행하는 것과, "어느 VM을 어디에 만들지" 결정·기록하는 것은
성격이 다른 작업이다. 이 둘을 같은 노드에서 처리하면 VM이 많아질수록
API 응답이 느려지고, 반대로 컨트롤 영역만 따로 떼어두면 Compute
Node를 몇 대든 자유롭게 늘릴 수 있다.

## 핵심 개념

### 노드 역할

```
Controller Node              Compute Node
──────────────                ─────────────
Keystone                      Nova-Compute
Nova-API / Scheduler          Neutron-Agent
Neutron-Server                KVM/QEMU (하이퍼바이저)
Glance
Horizon
DB(MariaDB), 메시지 큐(RabbitMQ)
```

- **Controller**: API 엔드포인트, 상태 저장(DB), 서비스 간 비동기
  통신(메시지 큐), "어디에 배치할지" 결정하는 스케줄러가 모여 있다
- **Compute**: 실제로 VM이 떠서 동작하는 노드. KVM/QEMU가 하이퍼바이저
  역할을 하고, libvirt가 그 위를 추상화한다

가용성이 중요한 환경에서는 Controller를 여러 대(보통 3대) 묶어서
하나가 죽어도 서비스가 유지되게 구성한다 — 관련 내용은
[네트워크·HA 심화](../08-network-ha-deep-dive/index.md)에서 다룬다.

### Nova의 VM 생성 흐름 (내부 상세)

```
nova-api (요청 수신·토큰 검증)
    ↓
nova-conductor (DB 접근 중계)
    ↓
nova-scheduler (Filter/Weigh 알고리즘으로 배치 노드 선택)
    ↓
nova-compute (실제 VM 생성 및 실행)
    ↓
libvirt (virsh define / virsh start → VM XML 정의)
    ↓
QEMU/KVM (실제 VM 프로세스 실행, CPU 가상화)
```

Nova는 이 과정에서 Glance(이미지), Neutron(네트워크 포트),
Cinder(볼륨) 같은 다른 서비스와 **RabbitMQ를 통한 비동기 메시지**로
통신한다. 예를 들어 스케줄러가 "이 Compute Node에 VM 만들어"라는
메시지를 큐에 넣으면, 해당 노드의 nova-compute가 그 메시지를 받아서
처리한다 — 서비스들이 서로를 직접 호출하지 않고 메시지 큐를 거치기
때문에, 한 서비스가 잠깐 느려져도 전체가 멈추지 않는다.

### libvirt — 하이퍼바이저 추상화 계층

KVM, QEMU, Xen 등 서로 다른 하이퍼바이저를 동일한 API/명령어로 다룰
수 있게 해주는 계층이다.

```bash
virsh list --all          # 모든 VM 목록
virsh define vm.xml       # XML로 VM 정의
virsh start vm-name       # VM 시작
```

## 관련 문서

- [핵심 컴포넌트](core-components.md)
- [네트워크·HA 심화](../08-network-ha-deep-dive/index.md)
- [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md)
