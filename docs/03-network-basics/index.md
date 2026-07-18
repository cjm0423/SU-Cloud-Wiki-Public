---
type: overview
title: 네트워크 기초
category: 03-network-basics
tags: []
status: draft
source_note: "여러 대분류에서 추출한 네트워크 개념 통합"
last_updated: 2026-07-18
---

# 네트워크 기초

## 이 장에서 배우는 것

OpenStack 실습(DevStack, 수동 설치, Kolla-Ansible)에서 반복적으로
등장하는 네트워크 개념을 한곳에 모았다. 같은 개념이 여러 실습에
흩어져 있으면 하나를 고치면 나머지가 틀어지기 때문에, 개념은 이
챕터에 모으고 각 실습 문서에서는 여기로 링크만 건다.

- VLAN으로 하나의 스위치를 논리적으로 나누는 방법
- VXLAN으로 서로 다른 서버의 VM을 같은 네트워크처럼 묶는 방법
- OVS 브릿지가 실제로 패킷을 어떻게 스위칭하는지
- OVN이 그 위에서 논리 네트워크를 어떻게 관리하는지
- Provider Network와 Self-Service Network의 차이

## 사전 조건

- [OpenStack 개념](../02-openstack-basics/index.md) 완독

## 문서 목록

1. [VLAN과 802.1Q](vlan-and-802.1q.md)
2. [VXLAN과 오버레이 네트워크](vxlan-and-overlay.md)
3. [OVS 브릿지](ovs-bridges.md)
4. [OVN 구조와 Geneve 캡슐화](ovn-and-geneve.md)
5. [Provider vs Self-Service 네트워크](provider-vs-selfservice.md)
