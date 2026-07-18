---
type: concept
title: OVS 브릿지 (br-int/br-tun/br-ex)
category: 03-network-basics
tags: [network-theory, ovs]
status: draft
source_note: "여러 대분류에서 추출한 네트워크 개념 통합"
last_updated: 2026-07-18
---

# OVS 브릿지

## 한줄 정의

OVS(Open vSwitch)는 실제로 패킷을 스위칭하는 소프트웨어 스위치
엔진이며, 역할에 따라 br-int/br-ex 같은 이름을 가진 여러 브릿지를
구성해서 네트워크 경로를 만든다.

## 왜 필요한가

Linux Bridge는 단순한 L2 스위칭만 가능하고 OpenFlow 같은 프로그래머블
제어를 지원하지 않는다. 노드 수가 늘어날수록 이 한계가 운영
복잡도로 이어진다. OVS는 OpenFlow 기반으로 flow(패킷 처리 규칙)를
프로그래밍 방식으로 제어할 수 있어, 복잡한 논리 네트워크를 물리
네트워크 위에 유연하게 구현할 수 있다.

## 핵심 개념

### br-int (Integration Bridge)

- **모든 노드**(compute + gateway)에 존재
- VM NIC(tap), 논리 포트, DHCP 포트 등이 전부 이 브릿지에 붙는다
- 논리 스위치/라우터의 flow가 실제로 프로그래밍되는 곳

### br-ex (External Bridge)

- **게이트웨이 역할을 하는 노드에만** 존재
- br-int와 patch port 쌍으로 연결됨
- 실제 외부 물리 NIC와 연결되어 외부망으로 나가는 통로 역할을 한다

```
[VM] → tap → br-int → (내부 노드 간 터널) → br-int(게이트웨이 노드)
                                                  │
                                                 br-ex
                                                  │
                                              외부 물리 NIC
```

### OVS와 OVN의 관계

OVS는 "실제로 패킷을 스위칭하는 손발"이고, 이 flow를 어떻게 짤지
결정하는 "두뇌" 역할은 OVN이 담당한다 — 자세한 구조는
[OVN 구조와 Geneve 캡슐화](ovn-and-geneve.md)에서 다룬다.

### 구형 방식(LinuxBridge)과의 차이

| 항목 | LinuxBridge (구형) | OVS/OVN |
| --- | --- | --- |
| 가상 스위치 | Linux bridge (`brq-...`) | OVS 브릿지 |
| 터널 | 노드 쌍마다 별도 인터페이스 직결 | br-int에 논리적으로 통합 |
| 제어 방식 | 정적 설정 | OpenFlow 기반 프로그래밍 |
| 노드 증가 시 | 관리 복잡도 선형 증가 | OVN이 자동으로 flow 관리 |

## 관련 문서

- [VXLAN과 오버레이 네트워크](vxlan-and-overlay.md)
- [OVN 구조와 Geneve 캡슐화](ovn-and-geneve.md)
