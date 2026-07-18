---
type: concept
title: 확장 컴포넌트 (Heat/Magnum/Ironic 등)
category: 02-openstack-basics
tags: [openstack, architecture]
status: draft
source_note: ""
last_updated: 2026-07-18
---

# 확장 컴포넌트

## 한줄 정의

[핵심 컴포넌트](core-components.md) 7종 외에도, OpenStack은 필요에
따라 선택적으로 붙이는 확장 프로젝트를 여러 개 제공한다.

## 왜 필요한가

모든 배포가 동일한 기능을 필요로 하지는 않는다. 오케스트레이션,
베어메탈 프로비저닝, 컨테이너 클러스터 관리 같은 기능은 규모가 커지고
요구사항이 늘어날 때 선택적으로 추가하는 것이 일반적이다. 이 문서는
필수 학습 대상이 아니라 나중에 필요할 때 찾아보는 **레퍼런스**다.

## 핵심 개념

| 프로젝트 | 역할 |
| --- | --- |
| **Heat** | 오케스트레이션 — 템플릿(YAML)으로 여러 자원(VM, 네트워크, 볼륨)을 한 번에 생성/관리 |
| **Octavia** | Load Balancer as a Service — VM(Amphora)을 이용한 로드밸런서 자동 프로비저닝 |
| **Magnum** | 컨테이너 오케스트레이션 — Kubernetes 클러스터를 OpenStack 자원 위에 자동 구성 |
| **Ironic** | 베어메탈 프로비저닝 — VM이 아닌 물리 서버 자체를 OpenStack API로 관리 |
| **Manila** | 파일 공유 서비스 — NFS/CIFS 같은 공유 파일 시스템을 서비스로 제공 |
| **Designate** | DNS as a Service |

이 중 Octavia처럼 실제 배포 경험이 쌓인 컴포넌트는
[Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md) 챕터에서 실습
맥락과 함께 더 자세히 다룬다.

## 관련 문서

- [핵심 컴포넌트](core-components.md)
- [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md)
