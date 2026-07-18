---
type: process
title: Issue·PR 제출 방법
category: 11-contributing
tags: []
status: draft
source_note: ""
last_updated: 2026-07-18
---

# Issue·PR 제출 방법

## 목적

문서에서 문제를 발견했을 때, 관리자에게 개인적으로 연락하는 대신
누구나 볼 수 있는 절차를 따르기 위한 안내다.

## 절차

### 문제를 발견했지만 직접 고치기 어려울 때 (Issue 제보)

1. 리포지토리의 Issues 탭에서 새 Issue를 연다
2. 어느 문서(경로)에서, 무엇이 잘못됐는지 구체적으로 적는다
3. 가능하면 올바른 정보나 참고 링크를 함께 남긴다

### 직접 고칠 수 있을 때 (PR 제출)

1. 리포지토리를 fork하거나 브랜치를 새로 만든다
2. [문서 작성 규칙](writing-guide.md)에 맞춰 수정한다
3. Pull Request를 올리고, 무엇을 왜 고쳤는지 설명을 남긴다
4. 리뷰(Maintainer)를 거쳐 병합된다

## 체크리스트 / 주의사항

- [ ] PR 올리기 전 로컬에서 `mkdocs serve`로 렌더링 확인
- [ ] 민감정보가 포함되지 않았는지 diff를 한 번 더 확인
- [ ] 큰 구조 변경(폴더/태그 체계)은 Issue로 먼저 논의 후 진행

## 관련 문서

- [문서 작성 규칙](writing-guide.md)
- [기여 가이드](index.md)
