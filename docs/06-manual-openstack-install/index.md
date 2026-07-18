---
type: overview
title: Proxmox + OpenStack 수동 설치
category: 06-manual-openstack-install
tags: []
status: draft
source_note: "대분류 4. Proxmox + OpenStack 수동설치 (0615~0621)"
last_updated: 2026-07-18
---

# Proxmox + OpenStack 수동 설치

## 소개

DevStack이 단일 노드용 학습 환경이었다면, 이 챕터는 Proxmox
하이퍼바이저 위에 여러 대의 VM을 만들어 **멀티 노드 OpenStack을
손으로 직접 설치**하는 실습이다. 자동화 도구(Kolla-Ansible) 없이
각 서비스를 하나씩 설치하면서, 실제로 OpenStack이 내부적으로 어떤
구조로 동작하는지 몸으로 이해하는 것이 목적이다.

## 참여 방법

- 선행 조건: [DevStack 실습](../04-devstack-lab/index.md),
  [OpenStack 개념](../02-openstack-basics/index.md) 완독
- 물리 서버(또는 리소스가 충분한 워크스테이션) 위에 Proxmox VE를
  설치할 수 있는 환경이 필요하다

## 문서 지도

1. [수동 설치 절차](manual-openstack-install.md)
2. [자주 겪는 오류](common-errors.md)
