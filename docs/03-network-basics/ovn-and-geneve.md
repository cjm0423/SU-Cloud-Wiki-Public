---
type: concept
title: OVN 구조와 Geneve 캡슐화
category: 03-network-basics
tags: [network-theory, ovn, geneve]
status: draft
source_note: "여러 대분류에서 추출한 네트워크 개념 통합"
last_updated: 2026-07-18
---

# OVN 구조와 Geneve 캡슐화

## 한줄 정의

OVN(Open Virtual Network)은 논리 네트워크를 정의하는 컨트롤 플레인이고,
OVS는 실제 패킷을 스위칭하는 데이터 플레인이다 — **OVN은 두뇌, OVS는
손발**에 해당한다.

## 왜 필요한가

OVS만으로 큰 환경을 운영하려면 각 노드의 flow table을 관리자가 직접
관리해야 해서, 노드가 늘수록 운영 복잡도가 급격히 증가한다. OVN은
"논리 스위치/논리 라우터"라는 추상화 계층을 제공해서, 관리자는 논리
토폴로지만 선언하면 OVN이 이를 물리 OVS flow로 자동 변환해준다.

## 핵심 개념

### 핵심 컴포넌트 5개

| 컴포넌트 | 역할 |
| --- | --- |
| **NB DB** (Northbound DB) | 논리 토폴로지 저장 (Logical Switch, Logical Router, ACL 등) |
| **SB DB** (Southbound DB) | 물리 배치 정보 저장 (Logical Flow, Port Binding, Chassis) |
| **ovn-northd** | NB DB → SB DB 변환(컴파일) 담당 |
| **ovn-controller** | SB DB를 구독해서 자기 노드가 담당할 flow를 로컬 OVS에 프로그래밍 (모든 노드에서 실행) |
| **ovs-vswitchd** | 실제 OVS 브릿지, flow table을 관리 |

OVN 자체는 패킷을 스위칭하지 않는다 — OVS에게 "이렇게 스위칭해라"라는
flow만 넘긴다.

### NB DB에 저장되는 논리 객체

| 객체 | 의미 |
| --- | --- |
| Logical Switch | 가상 네트워크 1개에 대응 |
| Logical Switch Port | VM NIC, 라우터 포트, DHCP 포트 등 |
| Logical Router | 가상 라우터 1개에 대응, flow 집합으로 구현 |
| NAT 규칙 | Floating IP용 dnat_and_snat, 테넌트 공용 출구용 snat |
| ACL | Security Group이 여기로 컴파일됨 |

### Gateway Chassis

논리 네트워크가 외부망으로 나가는 지점(N-S 트래픽 처리)을 맡는
노드를 **Gateway Chassis**라고 부른다. br-ex를 가진 노드가 이 역할을
맡는다 — [OVS 브릿지](ovs-bridges.md) 참고.

### VXLAN vs Geneve

| 항목 | VXLAN | Geneve |
| --- | --- | --- |
| 표준 | RFC 7348 | RFC 8926 |
| 헤더 크기 | 고정 8바이트 | 가변 길이(옵션 필드) |
| 메타데이터 | VNI(24bit)만 | 논리 포트/정책 정보를 헤더에 담을 수 있음 |
| UDP 포트 | 4789 | 6081 |
| 사용 환경 | LinuxBridge, OVS ML2(구형) | OVN |

OVN은 Geneve의 가변 길이 옵션 필드를 활용해 논리 포트 정보를 캡슐화
헤더에 함께 실어 보낼 수 있어, VXLAN보다 유연하게 동작한다.

## 관련 문서

- [OVS 브릿지](ovs-bridges.md)
- [VXLAN과 오버레이 네트워크](vxlan-and-overlay.md)
- [네트워크·HA 심화 — OVN 흐름 분석](../08-network-ha-deep-dive/ovn-flow-analysis.md)
