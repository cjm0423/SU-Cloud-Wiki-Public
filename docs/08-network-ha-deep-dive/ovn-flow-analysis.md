---
type: lab-guide
title: OVN 흐름 분석 (Geneve 실측)
category: 08-network-ha-deep-dive
tags: [ovn, geneve]
status: draft
source_note: "대분류 6. 네트워크·HA 심화 검증 (0629~0705)"
last_updated: 2026-07-18
---

# OVN 흐름 분석 (Geneve 실측)

## 목표

OVN 환경에서 VM 패킷이 실제로 어떤 경로를 거쳐 인터넷까지 나가는지,
`tcpdump`로 Geneve 캡슐화 패킷을 직접 캡처해서 눈으로 확인한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md) 완료 상태 (OVN + Geneve) |
| 버전/branch | - |
| 리소스(CPU/RAM/Disk) | - |
| 네트워크 모드 | OVN + Geneve, Gateway Chassis 구성 |

## 단계별 절차

### 1. 트래픽 유형 구분

관리 접속(SSH, 대시보드 접속 등)과 VM의 인터넷 아웃바운드 트래픽은
서로 다른 경로를 탄다.

```
[관리 접속]  사용자 → (원격 접속 경로, 관리망) → 하이퍼바이저 → VM/대시보드

[VM 인터넷 아웃바운드]  VM → br-int → Geneve 터널
                          → Gateway Chassis
                          → br-ex → 하이퍼바이저 NAT → 인터넷
```

두 경로는 서로 독립적으로 동작한다 — 관리 접속 경로에 문제가 있어도
VM의 인터넷 아웃바운드는 별개로 정상일 수 있다(그 반대도 마찬가지).

### 2. 전체 흐름 (VM → 인터넷)

```
[Compute Node] VM (사설 IP)
  │ eth0
  ▼ tap 인터페이스
[Compute Node] br-int (OVS)
  │ Geneve 캡슐화 (UDP/6081)
  │ (Compute 노드 관리 IP → Gateway Chassis 관리 IP)
  ▼
[Gateway Chassis] br-int (OVS)
  │ Geneve 디캡슐화
  ▼ OVN logical router
  │ SNAT①: VM 사설 IP → Floating IP
  │ SNAT②: Floating IP → 라우터 외부 IP
  ▼ br-ex → 외부망 NIC
[하이퍼바이저] NAT (MASQUERADE)
  │ 사설 대역 → 공인 IP
  ▼ 물리 NIC
인터넷
```

### 3. Geneve 캡슐화 구조

```
[Outer Header]
  src IP: Compute 노드 관리 IP
  dst IP: Gateway Chassis 관리 IP
  proto: UDP / port 6081

[Geneve Header]
  vni: flow key (OVN 자동 관리)
  가변 길이 옵션: OVN 포트/정책 메타데이터

[Inner Payload]
  src IP: VM 사설 IP
  dst IP: 목적지 IP (예: 8.8.8.8)
```

### 4. tcpdump로 실측

Gateway Chassis의 외부망 인터페이스에서 캡처하면, 이미 디캡슐화되고
SNAT까지 끝난 순수 IP 패킷이 보인다.

```bash
tcpdump -ni <ext-iface> icmp -e
# 예: <router-external-mac> > <upstream-gateway-mac>
#     <floating-ip> > 8.8.8.8: ICMP echo request
```

Compute 노드 쪽에서 캡처하면 Geneve로 캡슐화된 상태의 패킷을 볼 수
있다.

```bash
tcpdump -ni <mgmt-iface> udp port 6081 -vv
```

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | Compute 노드와 Gateway Chassis 양쪽에서 캡처해 캡슐화 전/후 패킷을 비교 설명할 수 있음 |
| Partial success | 한쪽 구간에서만 캡처 성공 |
| Valid failure | Gateway Chassis 접근 권한이 없어 한쪽 캡처가 불가능한 환경 |
| Invalid result | 캡처 필터 설정 오류로 의미 있는 패킷을 못 잡음 |

## 관련 문서

- [OVN 구조와 Geneve 캡슐화](../03-network-basics/ovn-and-geneve.md)
- [패킷 흐름 추적](packet-flow-tcpdump.md)
