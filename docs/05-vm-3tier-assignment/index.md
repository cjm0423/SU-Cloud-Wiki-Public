---
type: overview
title: VM 위 Docker 3-tier 과제
category: 05-vm-3tier-assignment
tags: []
status: draft
source_note: "대분류 3. VM 위 Docker 3-tier 배포 (0525~0531)"
last_updated: 2026-07-18
---

# VM 위 Docker 3-tier 과제

## 소개

DevStack 설치 후 다음 단계로, OpenStack VM 위에 Docker Compose로
Web/WAS/DB 3-tier 앱을 배포해서 "OpenStack이 실제 앱 실행 환경을
제공하는 계층"이라는 감각을 연결하는 과제다.

```
OpenStack VM 생성 → VM 접속 → Docker Compose 앱 배포 → 외부 접속 확인
```

## 참여 방법

- 선행 조건: [DevStack 실습](../04-devstack-lab/index.md) 완료
  (Horizon 접속, VM 생성·Floating IP·SSH 접속 흐름까지)
- 완전 성공 여부와 무관하게 **마지막 에러/진행 단계를 기록하면
  제출로 인정**한다. 막힌 지점과 시도한 것을 정리해서 남기는 것
  자체가 학습 기록이 된다.

### 필수 범위

- [ ] DevStack에서 Ubuntu 계열 VM 인스턴스 생성
- [ ] Security Group에서 SSH(22)와 HTTP(80) 접근 허용
- [ ] Floating IP 연결 후 SSH 접속
- [ ] VM 안에 Docker와 Docker Compose 설치
- [ ] Web/WAS/DB 3-tier 예제 앱을 Docker Compose로 실행
- [ ] 브라우저에서 앱 접속 확인
- [ ] `브라우저 → OpenStack 네트워크 → VM → 컨테이너 → DB` 흐름 설명

### 비범위 (다음 단계로 미룸)

- Kubernetes 클러스터 구성
- 여러 VM에 Web/WAS/DB 분산 배치
- 상용 수준 HA, 모니터링, CI/CD
- 복잡한 인증, 도메인, TLS 설정

## 문서 지도

1. [배포 절차](deployment-walkthrough.md)
2. [docker run에서 docker-compose로](docker-compose-guide.md)
3. [자주 겪는 오류](common-errors.md)
