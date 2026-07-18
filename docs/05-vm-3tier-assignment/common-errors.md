---
type: troubleshooting
title: 3-tier 배포 자주 겪는 오류
category: 05-vm-3tier-assignment
tags: [docker, troubleshooting]
status: draft
source_note: "대분류 3. VM 위 Docker 3-tier 배포 (0525~0531)"
last_updated: 2026-07-18
---

# 3-tier 배포 자주 겪는 오류

## 증상: Floating IP로 접속은 되는데 앱 응답이 없음

## 원인

Security Group에서 80번 포트를 열지 않았거나, nginx 컨테이너가
호스트의 80포트에 바인딩되지 않은 경우가 대부분이다. Floating
IP/네트워크 경로가 정상이어도, VM 내부 Security Group 설정과
컨테이너 포트 매핑(`ports: ["80:80"]`)이 둘 다 맞아야 외부에서
접속된다.

## 해결

```bash
# VM 안에서 nginx 컨테이너가 80을 리슨 중인지 확인
docker compose ps
ss -tlnp | grep :80

# Security Group Ingress 규칙(TCP/80) 재확인 (Horizon 또는 CLI)
openstack security group rule list default
```

---

## 증상: `app` 컨테이너가 DB 연결에 실패하며 재시작 반복

## 원인

`depends_on`만 쓰고 `condition: service_healthy`를 빼먹으면, DB
컨테이너가 "시작"만 됐지 "쿼리를 받을 준비"는 안 된 상태에서 `app`이
먼저 연결을 시도해 실패한다.

## 해결

`docker-compose.yaml`에서 DB 서비스에 `healthcheck`를 정의하고,
`app` 서비스가 `depends_on.db.condition: service_healthy`를 쓰도록
한다 — [docker run에서 docker-compose로](docker-compose-guide.md) 예시 참고.

---

## 증상: 이미지 pull이 느리거나 실패함

## 원인

VM의 아웃바운드 네트워크 경로(라우터, NAT)에 문제가 있거나, 일시적인
레지스트리 쪽 이슈일 수 있다.

## 해결

```bash
# VM에서 외부 연결 자체가 되는지 먼저 확인
curl -I https://registry-1.docker.io

# 안 되면 라우터의 외부 게이트웨이 연결 확인
openstack router show <router-name>
```

경로 확인 방법은 [네트워크·HA 심화 — 패킷 흐름 추적](../08-network-ha-deep-dive/packet-flow-tcpdump.md)에서
더 자세히 다룬다.

## 관련 문서

- [3-tier 배포 절차](deployment-walkthrough.md)
- [docker run에서 docker-compose로](docker-compose-guide.md)
