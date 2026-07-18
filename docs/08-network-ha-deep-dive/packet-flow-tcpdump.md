---
type: lab-guide
title: tcpdump로 패킷 흐름 추적
category: 08-network-ha-deep-dive
tags: [network-theory, troubleshooting]
status: draft
source_note: "대분류 6. 네트워크·HA 심화 검증 (0629~0705)"
last_updated: 2026-07-18
---

# tcpdump로 패킷 흐름 추적

## 목표

L2/L3 도구를 구분해서 쓰는 방법론을 익히고, `tcpdump`로 실제 패킷을
캡처해가며 네트워크 경로 문제를 진단하는 감각을 기른다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | Linux (Proxmox 호스트 또는 OpenStack 노드) |
| 버전/branch | - |
| 리소스(CPU/RAM/Disk) | - |
| 네트워크 모드 | 진단 대상 네트워크에 접근 가능한 노드 |

## 단계별 절차

### 1. 핵심 원칙: L2 vs L3 구분

모든 진단 도구의 분기점은 "이 도구가 L2를 보는가 L3를 보는가"다.

| 계층 | 주소 체계 | 다루는 장비 | 진단 도구 |
| --- | --- | --- | --- |
| L2 (Data Link) | MAC 주소 | 스위치, 브리지 | `ip neigh`, `arp-scan`, `lldpctl`, `tcpdump` |
| L3 (Network) | IP 주소 | 라우터, L3 스위치 | `traceroute`, `mtr`, `ip route`, `ping` |

> 스위치(L2 장비)는 IP를 라우팅하지 않으므로 **L3 도구(traceroute)에는
> 안 보인다.** 순수 L2 스위치는 TTL을 건드리지 않고 그대로 전달하기
> 때문이다. 중간 L2 구간은 `lldpctl`이나 ARP로 별도 확인해야 한다.

### 2. traceroute 동작 원리 (TTL 트릭)

1. IP 헤더의 TTL 값이 라우터를 지날 때마다 1씩 감소한다
2. TTL이 0이 되면 라우터가 패킷을 버리고 "ICMP Time Exceeded"를
   응답한다
3. traceroute는 TTL=1부터 1씩 늘려가며 이 응답을 이용해 경로를
   한 hop씩 그려낸다

```bash
traceroute -n 8.8.8.8          # IP로만 표시 (DNS lookup 스킵)
traceroute -I 8.8.8.8          # ICMP 모드 (방화벽 환경에서 UDP 대신)
mtr 8.8.8.8                    # 연속 모니터링 (실시간 패킷 손실·지연)
```

> `* * *`는 그 자체로 장애가 아닐 수 있다. 목적지까지 도달하기만
> 하면 정상이다. 그 hop이 ICMP 응답을 안 보내도록 설정됐을 뿐일 수
> 있다. 목적지 포함 이후 전부 `*`이면 그때가 진짜 차단 의심 구간이다.

### 3. L2 도구로 스위치 구간 확인

```bash
# ARP 테이블 (알려진 L2 이웃)
ip neigh show
arp -n

# 같은 L2 세그먼트 스캔
arp-scan -l
arp-scan <subnet>/24

# 직접 연결된 스위치 식별
lldpctl

# 패킷 레벨 분석
tcpdump -ni <iface> arp                 # ARP 패킷만 캡처
tcpdump -ni <iface> icmp -e             # ICMP + L2 헤더(MAC) 표시
tcpdump -ni <iface> udp port 6081 -vv   # Geneve 터널 패킷
```

### 4. 진단 체크리스트

| 확인 항목 | 도구 |
| --- | --- |
| 외부 L3 경로 | `traceroute -n`, `mtr` |
| 바로 위 L2 스위치 식별 | `lldpctl` |
| 같은 L2 이웃 목록 | `arp-scan -l`, `ip neigh` |
| 호스트 NAT 경로 | `conntrack`, `iptables -t nat -L` |
| 로컬 방화벽 확인 | `ufw status`, `iptables -L`, `nft list ruleset` |
| MTU 불일치 | `ping -M do -s 1400 8.8.8.8` |

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | L2/L3 도구를 구분해서 경로 전체(스위치 구간 + 라우팅 구간)를 설명할 수 있음 |
| Partial success | L3 경로는 추적했지만 L2 구간 식별에서 막힘 |
| Valid failure | 관리 권한 밖의 네트워크 구간이라 진단 도구 접근 자체가 불가 |
| Invalid result | 도구 사용법 오류로 의미 있는 결과를 못 얻음 |

## 관련 문서

- [OVN 흐름 분석](ovn-flow-analysis.md)
- [VXLAN과 오버레이 네트워크](../03-network-basics/vxlan-and-overlay.md)
