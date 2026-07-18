---
type: concept
title: Kolla-Ansible이란
category: 07-kolla-ansible-lab
tags: [kolla-ansible, iac, docker]
status: draft
source_note: "대분류 5. Proxmox + Kolla-Ansible 배포 (0622~0628)"
last_updated: 2026-07-18
---

# Kolla-Ansible이란

## 한줄 정의

Kolla-Ansible은 OpenStack의 모든 서비스를 Docker 컨테이너로
패키징하고, Ansible로 여러 노드에 자동 배포해주는 OpenStack 공식
배포 도구다.

## 왜 필요한가

OpenStack은 서비스가 매우 많다(Keystone, Nova, Neutron, Glance,
Cinder, Swift, Octavia, RabbitMQ, MariaDB, Memcached...). 수동 설치
시 노드마다 패키지 설치 → 설정 파일 수정 → DB 초기화 → 서비스 시작 →
의존성 문제 해결 과정을 반복해야 한다(→
[수동 설치 절차](../06-manual-openstack-install/manual-openstack-install.md)에서
직접 겪어본 과정). Kolla-Ansible은 이 전 과정을 자동화한다 —
`globals.yml`에 NIC 이름 등 핵심 설정만 적고 `kolla-ansible deploy`를
실행하면 30~60분 안에 배포가 끝난다.

## 핵심 개념

### Kolla vs Ansible — 역할 분리

**Kolla — 이미지 담당**

OpenStack 각 서비스를 Docker 이미지로 미리 패키징해두는 프로젝트.
컨테이너 단위로 버전을 관리하고 의존성 충돌을 격리한다.

```
quay.io/openstack.kolla/keystone
quay.io/openstack.kolla/nova-api
quay.io/openstack.kolla/neutron-server
...
```

**Ansible — 배포 담당**

각 노드에 SSH로 접속해서 위 이미지들을 실행하는 자동화 도구.

```
deploy host
  │ SSH
  ├── Controller 노드들 → keystone, nova-api, neutron-server 컨테이너 실행
  ├── Compute 노드들   → nova-compute, ovs-agent 컨테이너 실행
  └── Storage 노드      → cinder-volume, swift 컨테이너 실행
```

### Ansible 핵심 개념

- **Inventory**: 어느 호스트에 무엇을 배포할지 정의하는 목록 파일
- **Playbook**: 실행할 작업 목록(YAML) — 어느 호스트에서 어떤 모듈을
  어떤 순서로 실행할지
- **Role**: Playbook을 기능별로 묶은 단위 (예: `nova`, `neutron`,
  `keystone`)
- **globals.yml**: Kolla-Ansible의 핵심 설정 파일 — 어떤 서비스를
  활성화할지, NIC는 무엇인지, VIP는 무엇인지 정의

### IaC(Infrastructure as Code) 관점

Kolla-Ansible은 IaC 도구의 한 종류다.

- **Terraform** 같은 도구: 인프라 자원 자체(VM, 네트워크, 스토리지)를
  만드는 도구
- **Ansible** 같은 도구: 이미 존재하는 서버 안에 들어가서 설정을
  자동화하는 도구 (Kolla-Ansible이 이 방식)

## 관련 문서

- [노드 준비](prepare-nodes.md)
- [배포 절차](deploy-walkthrough.md)
- [OVN 구조와 Geneve 캡슐화](../03-network-basics/ovn-and-geneve.md)
