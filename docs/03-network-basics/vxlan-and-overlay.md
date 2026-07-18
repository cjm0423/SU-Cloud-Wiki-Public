---
type: concept
title: VXLAN과 오버레이 네트워크
category: 03-network-basics
tags: [network-theory, vxlan, overlay]
status: draft
source_note: "여러 대분류에서 추출한 네트워크 개념 통합"
last_updated: 2026-07-18
---

# VXLAN과 오버레이 네트워크

## 한줄 정의

VXLAN(Virtual Extensible LAN)은 L3 네트워크 위에 L2 네트워크를 터널로
확장하는 오버레이 기술로, 물리적으로 다른 서버에 있는 VM들이 같은
네트워크에 있는 것처럼 통신하게 해준다.

## 왜 필요한가

OpenStack 같은 클라우드 환경에서는 같은 가상 네트워크에 속한 VM이
서로 다른 Compute Node에 떠 있는 경우가 흔하다. 물리적으로 분리된
두 서버의 VM을 논리적으로 같은 L2 네트워크로 묶으려면 터널링이
필요하다. 기존 VLAN은 태그가 12bit라 최대 4096개 네트워크로
제한되지만, VXLAN은 24bit VNI를 써서 최대 1600만 개의 논리
네트워크를 지원한다 — 테넌트가 많은 클라우드 환경에 훨씬 적합하다.

## 핵심 개념

```
Compute Node A                    Compute Node B
┌─────────────┐                  ┌─────────────┐
│   VM-1      │                  │   VM-2      │
└──────┬──────┘                  └──────┬──────┘
       │ br-int                         │ br-int
       │                                │
  VXLAN 터널 ──────────────────── VXLAN 터널
  (UDP 4789)    물리 네트워크      (UDP 4789)
```

- **VNI (VXLAN Network Identifier)**: 논리 네트워크 ID (24bit, 최대
  약 1600만 개)
- **VTEP (VXLAN Tunnel Endpoint)**: 터널의 양 끝점. 각 Compute Node의
  가상 스위치에 바인딩된다
- **UDP 4789**: VXLAN 기본 포트. 원본 L2 프레임을 UDP로 캡슐화해서
  전송한다

### 패킷 구조

```
[ 외부 IP 헤더 ] [ UDP 헤더 ] [ VXLAN 헤더 (VNI) ] [ 원본 L2 이더넷 프레임 ]
```

원본 프레임 전체가 UDP 패킷 안에 그대로 들어가기 때문에, VM 입장에서는
자신이 터널을 타고 있다는 사실을 전혀 모른 채 동작한다.

### 트래픽 흐름 (개념)

1. VM-1이 VM-2로 패킷 전송
2. Compute Node A의 가상 스위치가 패킷 수신
3. VXLAN 에이전트가 VM-2가 어느 VTEP(어느 노드)에 있는지 조회
4. UDP/VXLAN으로 캡슐화하여 Compute Node B로 전송
5. Compute Node B가 디캡슐화 후 VM-2에 전달

VXLAN의 발전형인 Geneve는 헤더에 더 많은 메타데이터를 실을 수 있어
OVN 환경에서 사용된다 — [OVN 구조와 Geneve 캡슐화](ovn-and-geneve.md) 참고.

## 관련 문서

- [OVS 브릿지](ovs-bridges.md)
- [OVN 구조와 Geneve 캡슐화](ovn-and-geneve.md)
- [Provider vs Self-Service 네트워크](provider-vs-selfservice.md)
