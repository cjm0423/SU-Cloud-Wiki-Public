---
type: concept
title: Provider vs Self-Service 네트워크
category: 03-network-basics
tags: [network-theory, neutron, floating-ip]
status: draft
source_note: "여러 대분류에서 추출한 네트워크 개념 통합"
last_updated: 2026-07-18
---

# Provider vs Self-Service 네트워크

## 한줄 정의

OpenStack에는 두 가지 네트워크 모델이 있다. Provider는 물리
네트워크에 직접 연결되고, Self-Service는 가상 라우터를 통해 격리된
테넌트 네트워크를 구성한다.

## 왜 필요한가

여러 사용자(테넌트)가 하나의 클라우드를 공유할 때, 각자의 네트워크가
서로 섞이면 안 된다. 동시에 관리자가 미리 정해둔 "외부로 나가는
문(gateway)"도 필요하다. 이 두 가지 요구를 각각 Provider Network와
Self-Service Network가 나눠서 담당한다.

## 핵심 개념

### Provider Network

```
물리 네트워크 (스위치/라우터)
        │
  외부 브릿지(br-ex)
        │
     VM NIC
```

- 물리 네트워크와 **직접** 연결된 flat/VLAN 네트워크
- 보통 관리자만 생성 가능
- 구성이 단순하지만 테넌트 간 격리가 어려움

### Self-Service Network

```
VM
 │
내부 브릿지(br-int) ── 오버레이 터널 ── 다른 Compute Node의 VM
 │
가상 라우터
 │
외부 브릿지(br-ex)
 │
물리 네트워크
```

- 테넌트가 직접 생성하는 가상 네트워크 (사설 IP 대역 사용)
- 가상 라우터가 SNAT/DNAT 처리
- **Floating IP**로 외부에서 VM에 접근 가능
- VXLAN/Geneve로 Compute Node 간 트래픽을 터널링 → [VXLAN과 오버레이 네트워크](vxlan-and-overlay.md)

### 비교

| 항목 | Provider | Self-Service |
| --- | --- | --- |
| 생성 권한 | 관리자 | 테넌트(일반 사용자) |
| 격리 | 물리 VLAN 의존 | 오버레이 터널로 논리 격리 |
| IP 할당 | 물리망 IP 직접 사용 | 사설 IP + Floating IP |
| 복잡도 | 낮음 | 높음 (라우터, NAT) |

### Floating IP

Self-Service Network의 VM은 사설 IP만 가지고 있어서 외부에서 직접
접근할 수 없다. **Floating IP**는 이 VM에 외부에서 접근 가능한 공인
IP를 동적으로 매핑해주는 기능이다.

```
외부 요청 → Floating IP (예: 203.0.113.10)
                  │
          가상 라우터에서 DNAT
                  │
          VM Private IP (예: 192.168.1.5)
```

- VM 자체의 사설 IP는 바뀌지 않는다
- 가상 라우터의 NAT 규칙으로 IP가 변환된다
- Floating IP는 필요에 따라 다른 VM에 재할당할 수 있다 (AWS의
  Elastic IP와 유사한 개념)

> Floating IP를 붙여도 **Security Group**에서 해당 포트(예: 22, 80)를
> 열어두지 않으면 외부 접근이 안 된다. 두 설정은 독립적이라 항상
> 같이 확인해야 한다. Security Group은 VM의 포트 단위로 적용되는
> 상태 기반(stateful) 가상 방화벽으로, ingress/egress 트래픽을
> 프로토콜·포트·CIDR 기준으로 허용·차단한다.

## 패킷 흐름 (Self-Service, 개념도)

외부 → VM 방향:
```
인터넷 → 물리 NIC → 외부 브릿지 → 가상 라우터(DNAT: Floating IP → Private IP)
       → 오버레이 터널 → 내부 브릿지 → VM
```

VM → 외부 방향:
```
VM → 내부 브릿지 → 오버레이 터널 → 가상 라우터(SNAT) → 외부 브릿지
   → 물리 NIC → 인터넷
```

## 관련 문서

- [VXLAN과 오버레이 네트워크](vxlan-and-overlay.md)
- [OVS 브릿지](ovs-bridges.md)
- [VM 3-tier 과제 — Security Group 설정](../05-vm-3tier-assignment/deployment-walkthrough.md)
