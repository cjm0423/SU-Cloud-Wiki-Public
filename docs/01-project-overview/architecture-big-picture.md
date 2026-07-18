---
type: overview
title: 전체 아키텍처 큰 그림
category: 01-project-overview
tags: []
status: draft
source_note: "내부 프로젝트 개요 문서를 일반화 (인프라 세부사항 제거)"
last_updated: 2026-07-18
---

# 전체 아키텍처 큰 그림

## 소개

SU-Cloud 스택은 실습을 거치며 단계적으로 발전했다. 이 문서는 세부
인프라 정보(서버 사양, IP, 내부 호스트명 등) 없이 **레이어 구조**만
소개한다. 각 레이어의 기술적 상세는 해당 챕터에서 다룬다.

## 참여 방법

레이어 순서대로 읽으면 전체 스택이 어떻게 쌓이는지 이해할 수 있다.

## 문서 지도

### 레이어 구조

```
하이퍼바이저 (Proxmox VE)
        │
클라우드 플랫폼 (OpenStack)
        │
네트워킹 (Neutron + OVN + Geneve)
        │
사용자가 만드는 VM / 애플리케이션
```

- **하이퍼바이저 계층**: 학교 서버 위에 Proxmox VE를 올려서, 여러
  VM으로 Controller/Compute/Storage 역할을 나눌 수 있는 기반을
  만든다 → [Proxmox + OpenStack 수동 설치](../06-manual-openstack-install/index.md)
- **클라우드 플랫폼 계층**: OpenStack이 컴퓨트·네트워킹·스토리지를
  API로 관리 가능하게 추상화한다 → [OpenStack 개념](../02-openstack-basics/index.md)
- **네트워킹 계층**: 처음엔 Neutron + Linux Bridge + VXLAN으로
  시작했고, 이후 Neutron + OVN + Geneve로 전환했다 →
  [네트워크 기초](../03-network-basics/index.md)
- **배포 자동화**: 초기엔 전 계층을 수동 설치로 학습했고, 이후
  Kolla-Ansible로 자동화했다 → [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md)

### 스택 변화 요약

| 레이어 | 초기 (학습 단계) | 이후 (Kolla-Ansible 도입 후) |
| --- | --- | --- |
| 하이퍼바이저 | Proxmox VE | Proxmox VE / 베어메탈 Ubuntu 혼용 |
| 클라우드 플랫폼 | OpenStack 수동 설치 실습 | Kolla-Ansible 자동 배포 |
| 네트워킹 | Neutron + Linux Bridge + VXLAN | Neutron + OVN + Geneve |
| 개발 실습 | DevStack | DevStack (사전학습용으로 유지) |

이 전환의 배경(왜 LinuxBridge에서 OVN으로 옮겼는지)은
[OVN 구조와 Geneve 캡슐화](../03-network-basics/ovn-and-geneve.md)에서
다룬다.

## 관련 문서

- [공개용 로드맵](roadmap-public.md)
- [OpenStack 개념](../02-openstack-basics/index.md)
