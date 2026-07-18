---
type: lab-guide
title: 카오스 엔지니어링 (HAProxy/Galera/keepalived)
category: 08-network-ha-deep-dive
tags: [ha, haproxy, galera]
status: draft
source_note: "대분류 6. 네트워크·HA 심화 검증 (0629~0705)"
last_updated: 2026-07-18
---

# 카오스 엔지니어링 (HAProxy/Galera/keepalived)

## 목표

HA 구성(VIP, Keepalived, MariaDB Galera, HAProxy)이 문서대로
동작한다고 "믿는" 대신, 실제로 노드를 하나씩 죽여보면서 정말
장애를 견디는지 검증한다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md) 완료, Controller 3대 이상 |
| 버전/branch | MariaDB Galera, HAProxy, Keepalived(VRRP) 구성 |
| 리소스(CPU/RAM/Disk) | - |
| 네트워크 모드 | - |

## 단계별 절차

HA 개념(VIP, Galera, Quorum, HAProxy)은
[아키텍처와 노드 구성](../02-openstack-basics/architecture-and-nodes.md)과
아래 개념을 먼저 이해하고 진행한다.

### 배경 개념 요약

- **VIP(Virtual IP)**: 특정 서버에 고정되지 않고, 살아있는 서버가
  들고 있는 IP. Keepalived(VRRP)가 이를 관리해서, VIP를 들고 있던
  노드가 죽으면 다른 노드가 자동으로 이어받는다
- **MariaDB Galera**: 여러 DB를 동기 복제로 묶어 하나처럼 동작시키는
  클러스터. 한 노드에 쓰인 데이터가 즉시 나머지에도 반영된다
- **Quorum**: 분산 시스템에서 의사 결정에 필요한 최소 과반수 노드 수.
  Controller를 3대(홀수)로 구성하는 이유가 여기 있다 — 2대 중 1대가
  죽으면 남은 노드가 "내가 살아있다"고 확신할 수 없는 Split-Brain
  문제를 피하기 위함
- **HAProxy**: VIP로 들어온 요청을 여러 Controller에 분산하고,
  죽은 노드는 자동으로 제외하는 로드밸런서

### 시나리오 1 — VIP를 들고 있는 노드 강제 종료

1. 현재 VIP를 들고 있는 Controller 노드를 확인한다
2. 해당 노드의 Keepalived(또는 노드 자체)를 강제로 중지한다
3. VIP가 다른 노드로 넘어가는지, 넘어가는 데 걸리는 시간(failover
   time)을 측정한다
4. VIP를 통한 API 요청(예: `openstack service list`)이 끊기지 않고
   계속되는지 확인한다

### 시나리오 2 — Galera 노드 1대 강제 종료

1. Galera 클러스터 중 1개 노드의 MariaDB를 중지한다
2. 나머지 2개 노드로 클러스터가 유지되는지(`SHOW STATUS LIKE
   'wsrep_cluster_size'`) 확인한다
3. 죽인 노드를 재시작해서 자동으로 클러스터에 재합류(SST/IST)하는지
   확인한다

### 시나리오 3 — HAProxy 백엔드 1대 장애 주입

1. HAProxy가 바라보는 Controller 중 1대의 API 서비스를 중지한다
2. HAProxy 헬스체크가 해당 백엔드를 자동으로 제외하는지 확인한다
3. 요청이 나머지 정상 노드로만 분산되는지 확인한다

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | 3가지 시나리오 모두에서 서비스 중단 없이(또는 짧은 failover 시간 내에) 자동 복구 확인 |
| Partial success | 일부 시나리오에서만 자동 복구, 나머지는 수동 개입 필요 |
| Valid failure | Quorum이 깨지는 조합(예: Controller 2대 중 1대)을 일부러 테스트해 예상대로 서비스가 멈추는 것을 확인 (이것도 유효한 검증 결과다) |
| Invalid result | 장애 주입 자체가 의도대로 되지 않음 (예: 프로세스가 재시작되지 않음) |

> 장애 주입 실습은 **격리된 학습/검증 환경**에서만 수행한다. 실제
> 사용자 트래픽이 있는 환경에서는 장애 주입 전 반드시 별도 검토와
> 승인 절차를 거쳐야 한다.

## 관련 문서

- [아키텍처와 노드 구성](../02-openstack-basics/architecture-and-nodes.md)
- [Kolla-Ansible 배포](../07-kolla-ansible-lab/index.md)
