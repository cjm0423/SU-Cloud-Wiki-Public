---
type: overview
title: Proxmox + Kolla-Ansible 배포
category: 07-kolla-ansible-lab
tags: []
status: draft
source_note: "대분류 5. Proxmox + Kolla-Ansible 배포 (0622~0628)"
last_updated: 2026-07-18
---

# Proxmox + Kolla-Ansible 배포

## 소개

[수동 설치](../06-manual-openstack-install/index.md)로 OpenStack의
내부 구조를 손으로 이해했다면, 이 챕터는 **Kolla-Ansible**로 같은
멀티 노드 구성을 자동화 배포하는 실습이다. Kolla-Ansible은
OpenStack 공식 배포 도구로, 각 서비스를 Docker 컨테이너로 패키징하고
Ansible로 여러 노드에 자동 배포한다.

## 참여 방법

- 선행 조건: [수동 설치](../06-manual-openstack-install/index.md) 완독
  (자동화가 대체하는 과정을 알아야 무엇이 자동화됐는지 체감할 수 있다)
- Proxmox 위에 여러 대의 VM을 만들 수 있는 환경이 필요하다

## 문서 지도

1. [Kolla-Ansible이란](what-is-kolla-ansible.md)
2. [노드 준비](prepare-nodes.md)
3. [배포 절차](deploy-walkthrough.md)
4. [배포 검증](verify-deployment.md)
5. [자주 겪는 오류](common-errors.md)
