---
type: lab-guide
title: docker run에서 docker-compose로
category: 05-vm-3tier-assignment
tags: [docker]
status: draft
source_note: "대분류 3. VM 위 Docker 3-tier 배포 (0525~0531)"
last_updated: 2026-07-18
---

# docker run에서 docker-compose로

## 목표

컨테이너 여러 개를 `docker run`으로 하나씩 띄우는 대신, Docker
Compose로 3-tier 앱 전체를 한 번에 정의·실행한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | [3-tier 배포 절차](deployment-walkthrough.md)의 Docker 설치 완료 상태 |
| 버전/branch | Docker Compose v2 (`docker compose` 서브커맨드) |
| 리소스(CPU/RAM/Disk) | - |
| 네트워크 모드 | - |

## 단계별 절차

### 1. 왜 Compose로 전환하는가

`docker run`을 컨테이너 개수만큼 반복하면 네트워크 연결, 환경변수,
헬스체크, 실행 순서를 전부 손으로 맞춰야 한다. Compose는 이걸
`docker-compose.yaml` 한 파일로 선언하고, `docker compose up` 한
번으로 전체 스택을 띄운다.

### 2. 최소 docker-compose.yaml 작성

```yaml
version: "3.8"
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
    healthcheck:
      test: ["CMD", "pg_isready"]

  app:
    build: ./app
    depends_on:
      db:
        condition: service_healthy
    environment:
      DB_HOST: db

  nginx:
    image: nginx:alpine
    ports: ["80:80"]
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf"]
    depends_on: [app]
```

핵심 포인트:

- `depends_on` + `condition: service_healthy`로 DB가 준비된 뒤에만
  `app`이 뜨게 한다 (단순 `depends_on`만 쓰면 시작 순서만 보장되고
  "준비 완료"는 보장하지 않는다)
- 서비스 이름(`db`, `app`)이 Compose 내부 DNS 역할을 해서, 컨테이너
  간에는 IP 대신 서비스 이름으로 통신한다 (`DB_HOST: db`)

### 3. 실행

```bash
docker compose up -d
docker compose ps
docker compose logs -f
```

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | `docker compose ps`에서 모든 서비스가 healthy/running, nginx를 통해 앱 접속 성공 |
| Partial success | 컨테이너는 뜨지만 서비스 간 연결(DB_HOST 등) 오류로 앱이 정상 응답하지 않음 |
| Valid failure | 리소스 부족으로 일부 컨테이너가 기동 실패 |
| Invalid result | `docker-compose.yaml` 문법 오류 등으로 실행 자체가 안 됨 |

## 관련 문서

- [3-tier 배포 절차](deployment-walkthrough.md)
- [자주 겪는 오류](common-errors.md)
