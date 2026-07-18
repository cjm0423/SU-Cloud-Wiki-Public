---
type: troubleshooting
title: 수동 설치 자주 겪는 오류
category: 06-manual-openstack-install
tags: [proxmox, troubleshooting]
status: draft
source_note: "대분류 4. Proxmox + OpenStack 수동설치 (0615~0621)"
last_updated: 2026-07-18
---

# 수동 설치 자주 겪는 오류

## 증상: Proxmox 설치 중 하드웨어 인식 충돌 (부팅 실패)

## 원인

특정 최신 Proxmox 버전이 일부 하드웨어(특히 최신 서버/워크스테이션용
칩셋)의 BIOS/부팅 방식을 아직 완전히 지원하지 못하는 경우가 있다.

## 해결

한 마이너 버전 이전(직전 stable 릴리스)의 ISO로 재시도한다. 설치가
안 될 때는 "가장 최신 버전"보다 "검증된 이전 버전"을 먼저 의심하는
편이 실습 환경에서는 시간을 아낄 수 있다.

---

## 증상: Compute 노드에서 VM 생성 시 KVM 관련 오류

## 원인

Proxmox VM(Compute 역할)의 CPU Type이 `host`로 설정되지 않아 중첩
가상화가 동작하지 않는 경우다. OpenStack Compute 노드는 그 안에서
다시 KVM으로 VM을 띄워야 하므로, 최소 한 단계의 중첩 가상화가
필요하다.

## 해결

```bash
# Proxmox 호스트에서 중첩 가상화 활성화
echo "options kvm-intel nested=1" > /etc/modprobe.d/kvm-intel.conf
modprobe -r kvm-intel && modprobe kvm-intel
```

Proxmox VM 설정에서 CPU Type을 `host`로 지정했는지도 함께 확인한다.

---

## 증상: DB(MariaDB Galera) 컨테이너/서비스가 갑자기 죽음

## 원인

Proxmox의 Memory Ballooning 기능이 켜져 있으면, 호스트가 필요할 때
게스트 VM의 메모리를 회수해간다. DB처럼 메모리에 민감한 서비스가
이 과정에서 갑자기 메모리 부족을 겪을 수 있다.

## 해결

DB가 올라가는 VM에서는 Memory Ballooning을 해제하고, RAM을 고정
할당한다.

## 관련 문서

- [수동 설치 절차](manual-openstack-install.md)
