---
type: troubleshooting
title: Kolla-Ansible 자주 겪는 오류
category: 07-kolla-ansible-lab
tags: [kolla-ansible, troubleshooting, ovn, octavia]
status: draft
source_note: "대분류 5. Proxmox + Kolla-Ansible 배포 (0622~0628)"
last_updated: 2026-07-18
---

# Kolla-Ansible 자주 겪는 오류

## 증상: `install-deps` 단계에서 실패

## 원인

kolla-ansible 버전과 OpenStack 릴리즈, OS 버전, 브랜치 생존 여부
(EOL 여부)의 조합이 맞지 않는 경우가 가장 흔한 원인이다. 예를 들어
오래된 kolla-ansible 버전이 참조하는 브랜치가 이미 EOL로 삭제된
경우 의존성 설치 자체가 실패한다.

## 해결

kolla-ansible 버전 ↔ OpenStack 릴리즈 ↔ OS 버전의 공식 지원 조합을
먼저 확인한다 (예: kolla-ansible 22.0.0은 Ubuntu 24.04만 지원).

---

## 증상: `prechecks` 단계에서 이미지 관련 실패

## 원인

공식 이미지 레지스트리에 정식 태그 이미지가 아직 없거나 부족한
시점에 `prechecks`를 돌리면 이미지를 못 찾아 실패한다.

## 해결

`prechecks`는 `--use-test-images` 플래그로 테스트 이미지를 쓰고,
`deploy` 단계에서는 이 플래그를 빼서 실제 배포 이미지를 쓴다.

```bash
kolla-ansible -i multinode prechecks --use-test-images   # prechecks만
kolla-ansible -i multinode deploy                        # deploy: 플래그 없이
```

---

## 증상: VIP가 붙지 않음 (핵심 이슈)

## 원인

Kolla의 keepalived role이 `enable_proxysql` 설정과 무관하게 헬스체크
스크립트를 무조건 생성하는 경우가 있다. MariaDB는 VIP가 있어야
정상 기동되는데, VIP는 이 헬스체크를 통과해야 붙는 구조라
**순환 의존**이 발생한다. 컨테이너가 재시작되면 원본 스크립트가
복원되어 문제가 반복된다.

## 해결

```bash
# deploy가 도는 동안 별도 터미널에서 주기적으로 헬스체크를 강제 통과시킨다
while true; do
  docker exec keepalived sh -c 'echo "exit 0" > /checks/check_alive_proxysql.sh' 2>/dev/null
  sleep 5
done
```

> 컨테이너 재시작마다 스크립트가 원복되므로, deploy가 끝날 때까지
> 이 루프를 계속 돌려야 한다.

---

## 증상: VIP가 붙었는데 통신이 끊김

## 원인

`rp_filter`가 strict 모드(1)인 환경에서는 비대칭 라우팅 경로를 타는
VIP 패킷이 스푸핑으로 오인되어 드롭될 수 있다.

## 해결

```bash
sysctl -w net.ipv4.conf.all.rp_filter=2   # loose 모드
```

---

## 증상: Octavia 관련 다수 이슈

## 원인 및 해결 모음

| 이슈 | 원인 | 해결 |
| --- | --- | --- |
| RabbitMQ 큐 이상 | fanout 큐가 stream 타입으로 설정됨 | `octavia.conf`에서 `rabbit_stream_fanout = false` |
| Amphora 이미지 빌드 무음 실패 | `debootstrap` 등 빌드 의존성 미설치 | `apt install -y debootstrap qemu-utils git kpartx` 후 이미지 빌드 스크립트 재실행 |
| worker가 이미지를 못 찾음 | Amphora 이미지가 private visibility로 등록됨 | `openstack image set <amphora-id> --community` |
| `o-hm0` 인터페이스 미생성 | `octavia_network_type`이 provider로 설정됨 | `globals.yml`에서 `octavia_network_type: "tenant"`로 명시 |
| Ubuntu 24.04에서 octavia-interface 실패 | `dhclient` 부재 (24.04 기본 미설치) | Controller 노드 전체에 `apt install -y isc-dhcp-client` |
| health-manager 통신 실패 | bind_ip가 `0.0.0.0`으로만 설정됨 | `controller_ip_port_list`에 각 Controller의 실제 관리망 IP를 명시 |

## 관련 문서

- [배포 절차](deploy-walkthrough.md)
- [배포 검증](verify-deployment.md)
