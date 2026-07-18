---
type: troubleshooting
title: DevStack 자주 겪는 오류
category: 04-devstack-lab
tags: [devstack, troubleshooting]
status: draft
source_note: "대분류 2. DevStack 실습 (0518~0524)"
last_updated: 2026-07-18
---

# DevStack 자주 겪는 오류

## 증상: `ModuleNotFoundError: sphinx` 등 설치 중단

`stable/2025.2`(Flamingo) 브랜치로 설치를 시도하면 Python/Sphinx
관련 오류로 설치가 중단된다.

## 원인

Flamingo(2025.2)는 최신 브랜치라 테스트 프레임워크(Tempest)가
branchless 설계로 바뀌면서 최신 Python 패키지를 요구한다. 반면
Ubuntu 22.04는 시스템 Python이 3.10이라, Flamingo가 가정하는 Python
3.11+ 또는 특정 라이브러리 버전과 충돌한다. 특히 Sphinx 빌드
의존성이 시스템 버전과 맞지 않아 설치가 중단된다.

## 해결

**즉시 해결**: `stable/2023.1`(Antelope) 브랜치로 다운그레이드

```bash
cd devstack
git checkout stable/2023.1
# local.conf도 브랜치에 맞게 수정 후 재실행
./stack.sh
```

**근본 해결(선택)**: Ubuntu 24.04(Python 3.12 기본 제공) 환경에서
Flamingo(`stable/2025.2`)를 그대로 사용

```bash
# Ubuntu 24.04에서 시도 시
git checkout stable/2025.2
./stack.sh
```

DevStack은 개발/학습 환경 전용이며, 프로덕션 배포에는
[Kolla-Ansible](../07-kolla-ansible-lab/index.md) 사용을 권장한다.

---

## 증상: `OOM Killed`로 설치 중단

## 원인

RAM이 부족한 환경(8GB 미만)에서 `stack.sh` 실행 중 메모리 부족으로
프로세스가 강제 종료된다.

## 해결

- RAM을 16GB 이상으로 증설하거나
- 스왑(swap)을 추가해서 임시로 여유를 확보한다

---

## 증상: Apple Silicon(ARM64) 환경에서 설치 실패

## 원인

DevStack/OpenStack 컴포넌트 다수가 ARM64를 완전히 지원하지 않는다.

## 해결

x86_64 VM 또는 x86_64 클라우드 인스턴스를 사용한다.

## 관련 문서

- [DevStack 설치](install-devstack.md)
- [실습 환경 구성](environment.md)
