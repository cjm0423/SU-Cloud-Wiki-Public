---
type: concept
title: 클라우드와 IaaS
category: 02-openstack-basics
tags: [openstack, architecture]
status: draft
source_note: "대분류 1. OpenStack 개념 (0511~0517)"
last_updated: 2026-07-18
---

# 클라우드와 IaaS

## 한줄 정의

OpenStack은 서버, 네트워크, 스토리지 같은 물리 자원을 소프트웨어로 추상화해서
API/대시보드로 관리할 수 있게 해주는 오픈소스 **IaaS(Infrastructure as
a Service)** 클라우드 플랫폼이다.

## 왜 필요한가

물리 서버를 직접 세팅해서 쓰면 서버 한 대 = VM 한 대 수준의 활용밖에
안 된다. 클라우드 플랫폼은 여러 물리 서버의 자원(CPU/RAM/디스크/네트워크)을
하나의 풀로 묶고, 그 위에서 필요한 만큼 VM을 즉시 만들고 없앨 수 있게
해준다. AWS/GCP/Azure가 이 역할을 상용으로 제공한다면, OpenStack은
자체 인프라(온프레미스) 위에서 같은 경험을 만들 수 있는 오픈소스
소프트웨어다.

## 핵심 개념

클라우드 서비스 모델은 보통 3단계로 나눈다.

| 모델 | 사용자가 다루는 범위 | 예시 |
| --- | --- | --- |
| IaaS | 서버, 네트워크, 스토리지 (인프라 자체) | OpenStack, AWS EC2 |
| PaaS | 애플리케이션 실행 환경 (인프라는 안 보임) | Heroku, Cloud Run |
| SaaS | 완성된 소프트웨어 | Gmail, Notion |

OpenStack은 이 중 **IaaS 계층**을 담당한다. 사용자가 "VM 하나 줘,
네트워크는 이렇게 연결해줘"라고 요청하면, OpenStack이 물리 자원 위에
실제로 그 VM을 만들어준다.

OpenStack 자체는 단일 프로그램이 아니라, 각자 역할이 다른 여러
서비스(Nova, Neutron, Glance...)가 API로 통신하며 협업하는
**분산 시스템**이다. 각 컴포넌트의 역할은 [핵심 컴포넌트](core-components.md)에서 다룬다.

## 관련 문서

- [핵심 컴포넌트](core-components.md)
- [아키텍처와 노드 구성](architecture-and-nodes.md)
