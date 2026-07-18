---
type: process
title: 학습 경로 안내
category: 00-start-here
tags: []
status: draft
source_note: ""
last_updated: 2026-07-18
---

# 학습 경로 안내

## 목적

이 핸드북의 챕터가 왜 이 순서로 배치됐는지 설명한다. 각 챕터는
독립적으로도 읽을 수 있지만, 순서대로 읽으면 실제 학습 흐름을
그대로 재현할 수 있다.

## 절차

```
프로젝트 소개(01)
  → OpenStack 개념(02)
    → 네트워크 기초(03)
      → DevStack으로 손에 익히기(04)
        → VM 위에 앱 올려보기(05)
          → Proxmox로 실전 환경 만들기(06)
            → 자동화 배포 배우기(07)
              → 심화 검증(08)
```

1. **[프로젝트 소개](../01-project-overview/index.md)** — SU-Cloud가
   무엇을 목표로 하는 프로젝트인지 먼저 파악한다
2. **[OpenStack 개념](../02-openstack-basics/index.md)** — 클라우드/IaaS,
   핵심 컴포넌트, 노드 구성 등 이후 모든 챕터에서 전제하는 배경 지식
3. **[네트워크 기초](../03-network-basics/index.md)** — VLAN/VXLAN/OVS/OVN
   등 실습에서 반복 등장하는 네트워크 개념을 미리 모아서 익힌다
4. **[DevStack 실습](../04-devstack-lab/index.md)** — 가장 가벼운
   단일 노드 환경에서 OpenStack을 직접 만져본다
5. **[VM 3-tier 과제](../05-vm-3tier-assignment/index.md)** —
   OpenStack이 실제 앱 실행 환경이라는 감각을 연결한다
6. **[Proxmox 수동 설치](../06-manual-openstack-install/index.md)** —
   멀티 노드 HA 구조를 자동화 없이 손으로 이해한다
7. **[Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md)** — 같은
   구조를 자동화 도구로 배포해보며 무엇이 자동화됐는지 체감한다
8. **[네트워크·HA 심화 검증](../08-network-ha-deep-dive/index.md)** —
   배포한 환경을 직접 뜯어보고 장애 상황까지 검증한다

## 체크리스트 / 주의사항

- [ ] 각 챕터의 "사전 조건"을 건너뛰지 않았는지 확인
- [ ] 실습 챕터는 `common-errors.md`를 먼저 훑어보면 시행착오를
      줄일 수 있다

## 관련 문서

- [기여 방법 요약](how-to-contribute.md)
- [트러블슈팅 색인](../10-troubleshooting-faq/index.md)
