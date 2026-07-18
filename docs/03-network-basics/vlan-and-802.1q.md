---
type: concept
title: VLAN과 802.1Q
category: 03-network-basics
tags: [network-theory, vlan]
status: draft
source_note: "여러 대분류에서 추출한 네트워크 개념 통합"
last_updated: 2026-07-18
---

# VLAN과 802.1Q

## 한줄 정의

VLAN(Virtual LAN)은 물리적으로 같은 스위치에 꽂혀 있어도, 논리적으로
서로 다른 브로드캐스트 도메인으로 나누는 기술이다.

## 왜 필요한가

물리 스위치 하나를 여러 용도(예: 관리망, 서비스망)로 나눠 쓰고
싶을 때, 스위치를 물리적으로 여러 대 사서 나누는 대신 하나의
스위치를 소프트웨어적으로 분할할 수 있다. VLAN이 없으면 스위치에
꽂힌 모든 장비가 같은 브로드캐스트 도메인을 공유해서, 트래픽이
서로 섞이고 격리가 안 된다.

## 핵심 개념

### 포트 모드

| 포트 모드 | 태그 | 의미 |
| --- | --- | --- |
| **Access** | 없음 | 단 하나의 VLAN만 전달. 일반 PC/서버 포트에서 사용 |
| **Trunk** | 802.1Q | 여러 VLAN을 한 케이블로 동시에 전달 |

여러 VLAN의 트래픽(예: 관리 트래픽 + VM 트래픽)을 케이블 한 가닥으로
받으려면 그 포트가 **trunk**로 설정되어 있어야 한다.

### 802.1Q 태그

트렁크 포트를 지나는 프레임에는 어느 VLAN에 속하는지 나타내는
4바이트 태그(802.1Q)가 붙는다. 스위치는 이 태그를 보고 프레임을
올바른 VLAN으로만 전달한다.

```
[일반 이더넷 프레임]
[Dst MAC][Src MAC][EtherType][Payload]

[802.1Q 태그가 붙은 프레임]
[Dst MAC][Src MAC][802.1Q Tag(VLAN ID)][EtherType][Payload]
```

VLAN ID는 12bit라 최대 4096개까지 나눌 수 있다. 이 한계 때문에
데이터센터 규모에서는 VLAN 대신 VXLAN 같은 오버레이 기술을 쓴다 —
[VXLAN과 오버레이 네트워크](vxlan-and-overlay.md) 참고.

## 관련 문서

- [VXLAN과 오버레이 네트워크](vxlan-and-overlay.md)
- [네트워크·HA 심화 — 패킷 흐름 추적](../08-network-ha-deep-dive/packet-flow-tcpdump.md)
