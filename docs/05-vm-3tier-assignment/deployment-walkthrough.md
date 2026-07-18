---
type: lab-guide
title: 3-tier 배포 절차
category: 05-vm-3tier-assignment
tags: [devstack, docker]
status: draft
source_note: "대분류 3. VM 위 Docker 3-tier 배포 (0525~0531)"
last_updated: 2026-07-18
---

# 3-tier 배포 절차

## 목표

OpenStack VM 위에 Nginx(Web) + WAS + DB 구조의 3-tier 앱을 Docker로
배포하고, 외부에서 브라우저로 접속되는 것까지 확인한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | Ubuntu 22.04 이미지로 생성한 OpenStack VM |
| 버전/branch | [DevStack 실습](../04-devstack-lab/index.md) 완료 상태 |
| 리소스(CPU/RAM/Disk) | Flavor `m1.small` (1 vCPU, 2GB RAM) 이상 |
| 네트워크 모드 | Self-Service Network + Floating IP |

## 단계별 절차

### 1. Ubuntu VM 생성 (Horizon)

Compute → Instances → Launch Instance

- Source: Ubuntu 22.04 이미지
- Flavor: `m1.small` (1 vCPU, 2GB RAM) 이상
- Networks: self-service network

### 2. Security Group 규칙 추가

Network → Security Groups → default → Add Rule:

| 방향 | 프로토콜 | 포트 | CIDR |
| --- | --- | --- | --- |
| Ingress | TCP | 22 | 0.0.0.0/0 |
| Ingress | TCP | 80 | 0.0.0.0/0 |

### 3. Floating IP 연결

```bash
openstack floating ip create provider
openstack server add floating ip <vm-name> <FIP>

ssh ubuntu@<FIP>
```

### 4. VM 안에 Docker 설치

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker ubuntu
newgrp docker

sudo apt install -y docker-compose-plugin
docker compose version
```

### 5. 3-tier 앱 배포

권장 기술 스택:

| 계층 | 권장 | 이유 |
| --- | --- | --- |
| Web | Nginx | HTTP 요청 진입점을 명확히 볼 수 있음 |
| WAS | FastAPI / Flask / Express | 익숙한 언어로 선택 가능 |
| DB | PostgreSQL / MySQL | 기존 Docker 경험과 연결 |

`docker-compose.yaml` 예시는 [docker run에서 docker-compose로](docker-compose-guide.md)
참고.

### 6. 외부 접속 확인

```bash
curl http://<FIP>/
```

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | 브라우저/curl로 앱 접속 성공, `브라우저 → FIP → VM → nginx → app → db` 흐름 설명 가능 |
| Partial success | 컨테이너는 뜨지만 외부 접속이 안 됨 (Security Group/네트워크 확인 필요) |
| Valid failure | 리소스 부족 등으로 컨테이너가 정상 기동하지 않음 |
| Invalid result | VM 자체를 준비하지 못함 |

제출물은 완전 성공이 아니어도 된다 — 접속 확인 스크린샷(또는 curl
출력), 흐름 설명, 막힌 경우 에러 메시지와 시도한 것을 기록하면
제출로 인정한다.

## 관련 문서

- [docker run에서 docker-compose로](docker-compose-guide.md)
- [자주 겪는 오류](common-errors.md)
- [Provider vs Self-Service 네트워크](../03-network-basics/provider-vs-selfservice.md)
