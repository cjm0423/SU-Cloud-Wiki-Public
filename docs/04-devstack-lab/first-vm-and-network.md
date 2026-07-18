---
type: lab-guide
title: 첫 VM과 네트워크 구성
category: 04-devstack-lab
tags: [devstack, neutron]
status: draft
source_note: "대분류 2. DevStack 실습 (0518~0524)"
last_updated: 2026-07-18
---

# 첫 VM과 네트워크 구성

## 목표

DevStack 설치 후 Horizon에서 VM을 생성하고, Self-Service Network +
Router를 구성해서 Floating IP로 외부 접속까지 확인한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | [DevStack 설치](install-devstack.md) 완료 상태 |
| 버전/branch | stable/2023.1 |
| 리소스(CPU/RAM/Disk) | - |
| 네트워크 모드 | Provider Network(기본 제공) + Self-Service Network 신규 생성 |

## 단계별 절차

1. Horizon(`http://<HOST_IP>/dashboard`) 접속, `admin`/`secret`으로 로그인
2. Provider Network가 기본으로 생성돼 있는지 확인
3. Self-Service Network + Subnet 생성 (Network → Networks → Create Network)
4. Router 생성 후 Self-Service Network를 서브넷으로, Provider
   Network를 외부 게이트웨이로 연결
5. Compute → Instances → Launch Instance로 VM 생성 (Self-Service
   Network에 배치)
6. Security Group에서 22번 포트(SSH) Ingress 허용
7. VM에 Floating IP 연결
8. `ssh`로 Floating IP를 통해 VM 접속 확인
9. `ip netns` 명령으로 `qrouter`, `qdhcp` 네임스페이스가 생성됐는지 확인

```bash
ip netns
# qrouter-xxxxxxxx, qdhcp-xxxxxxxx 형태의 네임스페이스가 보여야 함
```

이 네임스페이스들이 각각 라우팅(NAT)과 DHCP를 담당한다 — 개념은
[Provider vs Self-Service 네트워크](../03-network-basics/provider-vs-selfservice.md)
참고.

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | VM 생성, Floating IP 연결, SSH 접속까지 전부 성공 |
| Partial success | VM은 만들었지만 Floating IP/SSH 접속에서 막힘 (Security Group 등 확인 필요) |
| Valid failure | Provider Network 설정이 환경상 불가능해 외부 연결 자체가 안 되는 경우 |
| Invalid result | VM 생성 자체가 실패 |

## 관련 문서

- [Provider vs Self-Service 네트워크](../03-network-basics/provider-vs-selfservice.md)
- [VM 3-tier 과제](../05-vm-3tier-assignment/index.md) — 이 VM 위에 앱을 배포하는 다음 단계
