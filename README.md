# SU-Cloud Handbook (Public)

SU-Cloud 프로젝트에서 학습·실습한 내용과 검증된 배포 절차(민감정보 제외)를
정리해 공개하는 핸드북입니다. 내부 운영 기록(회의록, 의사결정, 인프라
인벤토리 등)은 별도의 private 리포에서 관리합니다.

이 리포의 폴더 구조·태깅 체계·문서 템플릿은 노션에 정리된 아래 설계
문서를 그대로 옮긴 것입니다 (임의로 지어낸 게 아니라, 실제 결정된
설계안을 스캐폴딩한 것).

- `0. SU-Cloud 문서 카테고리화` — 기존 노션 자료를 대분류 7개로 분류
- `1. SU-Cloud Public Handbook repo 폴더 체계 설계안` — 이 폴더 구조의 근거
- `1-0. MkDocs 플러그인 조사` — 플러그인 선택 근거 (mkdocs.yml 상단 주석 참고)
- `3. 문서 정규화 작업 방안 — 유형별 템플릿 초안` — 문서 유형 5종과 템플릿
- `SU-Cloud Wiki 운영 체계 제안` — private/public 분리 원칙

## 설계 핵심

1. **폴더 번호 = 학습 순서.** `00-`, `01-` 접두사로 사이드바를 위에서
   아래로 읽으면 곧 학습 순서가 되도록 함. 번호는 URL/정렬용이고, 실제
   사이드바 이름·순서는 `mkdocs.yml`의 `nav`가 결정함.
2. **폴더 = 주제, 파일 = 문서 성격(개념/실습/트러블슈팅).** 같은 개념이
   여러 실습에 반복 등장하는 걸 막기 위해, 개념은 `03-network-basics`
   등 개념 폴더에 모으고 실습 문서에서는 링크로 참조함.
3. **raw 원본과 정규화 결과를 분리.** `docs/`는 정규화가 끝난 결과물만
   두고, 팀원이 노션에서 export한 날것 원본은 `_inbox/`(git에 커밋 안
   됨)에 둔다. `_inbox/` → 정규화 → AI 민감정보 스캔 → 사람 승인 →
   `docs/` 승격 순서.
4. **문서 유형 5종**: `concept` / `lab-guide` / `troubleshooting` /
   `overview` / `process`. 유형별 템플릿은 `docs/99-templates/`에 있음.

## 폴더 구조

```
docs/
  index.md
  00-start-here/              여기서 시작하세요 (학습 경로 안내)
  01-project-overview/        SU-Cloud 프로젝트 소개
  02-openstack-basics/        OpenStack 개념
  03-network-basics/          네트워크 개념 (VLAN/VXLAN/OVS/OVN)
  04-devstack-lab/            DevStack 실습
  05-vm-3tier-assignment/     VM 위 Docker 3-tier 과제
  06-manual-openstack-install/ Proxmox + OpenStack 수동 설치
  07-kolla-ansible-lab/       Proxmox + Kolla-Ansible 배포
  08-network-ha-deep-dive/    네트워크·HA 심화 검증
  09-study-materials/         참고 자료 모음
  10-troubleshooting-faq/     트러블슈팅 색인
  11-contributing/            기여 가이드
  99-templates/                문서 작성 템플릿
_inbox/                       원본(raw) 임시 보관소 — git에 커밋 안 됨
```

의도적으로 제외한 것: 개발계 서버(.180) 구축·운영 기록 (대분류 7) —
public handbook이 아닌 private repo 운영 기록에 해당.

## 현재 상태

폴더 구조와 각 문서의 frontmatter(type/category/title)는 설계안대로
채워져 있지만, **본문 내용은 아직 비어 있는 스캐폴딩 상태**입니다
(팀원 raw 자료를 아직 반영하지 않음). 각 문서 상단 `source_note`에
어느 원본 카테고리(대분류)에서 가져와야 하는지 표시해 뒀습니다.

## 아직 정하지 않은 것 (리뷰 필요)

- `tags` 필드의 `tags_allowed` 목록 (허용 태그 확정 전이라 `mkdocs.yml`에
  `tags` 플러그인 자체를 아직 추가 안 함)
- `_inbox/` 원본 → 민감정보 AI 스캔 파이프라인 구현
- 각 챕터 `index.md`의 "이 장에서 배우는 것 / 사전 조건" 실제 내용 작성
- GitHub Pages 배포용 `.github/workflows/deploy.yml` (문서가 채워진 뒤 단계)

## 로컬에서 보기

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python -m mkdocs serve
```
