---
type: lab-guide
title: 실습 환경 구성
category: 04-devstack-lab
tags: [devstack, installation]
status: draft
source_note: "대분류 2. DevStack 실습 (0518~0524)"
last_updated: 2026-07-18
---

# 실습 환경 구성

## 목표

DevStack을 설치하기 전에, 실습에 필요한 VM 사양과 네트워크 조건을
갖춘다.

## 사전 환경 (Baseline)

| 항목 | 기준 |
| --- | --- |
| OS | Ubuntu 22.04 LTS |
| 버전/branch | DevStack `stable/2023.1` (Antelope) |
| 리소스(CPU/RAM/Disk) | CPU 4코어 이상, RAM 최소 8GB(권장 16GB), 디스크 40GB 이상 |
| 네트워크 모드 | 외부 인터넷 연결 필요, 가상화 지원 필수(VirtualBox 등에서는 중첩 가상화 활성화) |

## 단계별 절차

1. VirtualBox(또는 사용 중인 하이퍼바이저)에서 위 사양의 Ubuntu
   22.04 VM을 생성한다.
2. VM 설정에서 중첩 가상화(Nested Virtualization)를 활성화한다 —
   DevStack이 내부적으로 KVM을 사용하기 때문에 꺼져 있으면 설치
   후반에 실패한다.
3. VM 부팅 후 인터넷 연결과 `apt update`가 정상 동작하는지 확인한다.

## 성공 판정 기준

| 수준 | 기준 |
| --- | --- |
| Full success | 위 사양의 VM이 준비되고 `apt update`, 외부 ping이 모두 성공 |
| Partial success | VM은 준비됐지만 리소스가 최소 사양에 못 미침 (설치는 가능하나 느림) |
| Valid failure | 가상화(Nested Virtualization) 미지원 하드웨어라 애초에 진행 불가 |
| Invalid result | VM 자체를 준비하지 못함 |

## 관련 문서

- [DevStack 설치](install-devstack.md)
- [자주 겪는 오류](common-errors.md)
