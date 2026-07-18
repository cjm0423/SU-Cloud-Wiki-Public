---
type: overview
title: 네트워크·HA 심화 검증
category: 08-network-ha-deep-dive
tags: []
status: draft
source_note: "대분류 6. 네트워크·HA 심화 검증 (0629~0705)"
last_updated: 2026-07-18
---

# 네트워크·HA 심화 검증

## 소개

[Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md)까지 마쳤다면
"배포하는 법"은 익힌 셈이다. 이 챕터는 **배포한 걸 직접 뜯어보고,
심지어 부숴보면서** 네트워크 흐름과 고가용성(HA) 구성이 실제로
어떻게 동작하는지 확인하는 심화 단계다.

배포 실습(Kolla-Ansible 등)과 목적이 다르기 때문에 별도 챕터로
분리했다 — 처음 배우는 사람이 배포 챕터에서 장애 주입 같은 내용까지
함께 보면 정보량에 압도되기 쉽다. 이 챕터의 내용은 특정 배포 방식에
종속되지 않고 독립적으로 읽어도 가치가 있다.

## 참여 방법

- 선행 조건: [네트워크 기초](../03-network-basics/index.md),
  [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md) 완독
- `tcpdump`, `mtr`, `traceroute` 등 네트워크 진단 도구에 대한 기초
  이해가 있으면 좋다

## 문서 지도

1. [패킷 흐름 추적](packet-flow-tcpdump.md)
2. [OVN 흐름 분석](ovn-flow-analysis.md)
3. [카오스 엔지니어링](chaos-engineering.md)
