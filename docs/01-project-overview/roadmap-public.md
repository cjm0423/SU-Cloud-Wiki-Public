---
type: overview
title: 공개용 로드맵
category: 01-project-overview
tags: []
status: draft
source_note: "내부 로드맵 문서를 일반화 (내부 일정/인원 세부사항 제거)"
last_updated: 2026-07-18
---

# 공개용 로드맵

## 소개

SU-Cloud는 학습 단계부터 서비스 오픈까지 여러 Phase로 나눠
진행한다. 이 문서는 내부 일정·인원 배치 대신 **각 Phase가 무엇을
목표로 하는지**를 공개용으로 정리한 것이다.

## 참여 방법

지금 이 핸드북이 다루는 실습(챕터 02~08)은 주로 Phase 0~1(학습 &
기반 세팅) 단계의 결과물이다. 뒤 Phase로 갈수록 실제 사용자에게
서비스를 여는 방향으로 확장된다.

## 문서 지도

### Phase 0 — 학습 & 기반 세팅

- 하이퍼바이저 위에 OpenStack을 수동 설치해 Horizon 로그인까지
  완료 (학습 목적)
- 원격 접근 환경 구성
- 학교 네트워크 여건 파악

### Phase 1 — 개발계 구축

- 베어메탈/가상화 환경에서 Horizon → VM 생성 → Floating IP 할당 →
  SSH 접속까지 전체 흐름 동작 확인
- Kolla-Ansible 멀티노드 배포로 전환

### Phase 2 — 운영계 구축 & 흐름 검증

- 사용자가 VM을 발급받아 3-tier 앱을 배포하고, 외부에서 접근 가능한
  상태까지 E2E 흐름 검증
- 모니터링 기초 세팅

### Phase 3 — Self-Service Portal MVP

- 사용자가 VM을 신청 → 승인 → 자동 생성까지 이어지는 흐름 최소
  수준 구현
- 사용자 시나리오(교수/연구실/학생) 정의

### Phase 4 — 소수 서비스 오픈

- 베타 사용자 온보딩
- 장애 대응 Runbook, 이슈 트래킹 등 운영 체계 수립
- 프로젝트 회고 및 다음 로드맵 문서화

## 관련 문서

- [전체 아키텍처 큰 그림](architecture-big-picture.md)
- [SU-Cloud는 어떤 프로젝트인가](what-is-su-cloud.md)
