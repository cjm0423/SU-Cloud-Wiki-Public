---
type: concept
title: 핵심 컴포넌트 (Nova/Neutron/Glance 등)
category: 02-openstack-basics
tags: [openstack, architecture]
status: draft
source_note: "대분류 1. OpenStack 개념 (0511~0517)"
last_updated: 2026-07-18
---

# 핵심 컴포넌트

## 한줄 정의

OpenStack은 컴퓨트·네트워킹·스토리지·인증 등 역할별로 나뉜 여러
서비스(컴포넌트)가 API로 협업해서 동작하는 분산 시스템이다.

## 왜 필요한가

기능을 하나의 거대한 프로그램으로 만들지 않고 컴포넌트별로 분리하면,
필요한 서비스만 골라 배포할 수 있고 각 컴포넌트를 독립적으로
확장·교체할 수 있다. 예를 들어 네트워킹 구현체를 바꾸고 싶으면
Neutron의 백엔드 드라이버만 바꾸면 되고, Nova나 Keystone은 건드릴
필요가 없다.

## 핵심 개념

가장 자주 쓰이는 핵심 컴포넌트는 다음과 같다.

| 컴포넌트 | 역할 |
| --- | --- |
| **Keystone** | 인증/인가 — 사용자, 프로젝트, 토큰 관리. 다른 모든 서비스가 요청을 처리하기 전에 Keystone에 토큰을 검증한다 |
| **Nova** | 컴퓨트 — VM 생성·시작·중지·삭제를 담당 |
| **Neutron** | 네트워킹 — 가상 네트워크, 라우터, 보안 규칙, Floating IP |
| **Glance** | 이미지 서비스 — VM을 부팅할 OS 이미지를 저장·배포 |
| **Cinder** | 블록 스토리지 — VM에 붙이는 가상 디스크(볼륨) 관리 |
| **Swift** | 오브젝트 스토리지 — 파일 단위 저장소 (S3와 유사) |
| **Horizon** | 대시보드 — 위 기능들을 쓸 수 있는 웹 UI |

## VM 하나가 만들어지는 흐름 (요약)

```
사용자 요청
  → Keystone 인증 (토큰 확인)
    → Nova API가 요청 수신
      → Nova Scheduler가 어느 Compute Node에 배치할지 결정
        → Nova Compute가 실제 VM 생성
          → Glance에서 이미지 다운로드
          → Neutron이 네트워크 포트 연결
            → VM 부팅 완료
```

이 흐름은 서비스 간 동기 호출과, RabbitMQ를 통한 비동기 메시지가
섞여서 이루어진다. 좀 더 상세한 내부 흐름은
[아키텍처와 노드 구성](architecture-and-nodes.md)에서 다룬다.

## 관련 문서

- [아키텍처와 노드 구성](architecture-and-nodes.md)
- [네트워크 기초](../03-network-basics/index.md)
