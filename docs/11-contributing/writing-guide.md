---
type: process
title: 문서 작성 규칙
category: 11-contributing
tags: []
status: draft
source_note: "3. 문서 정규화 작업 방안 — 유형별 템플릿 초안"
last_updated: 2026-07-18
---

# 문서 작성 규칙

## 목적

모든 문서가 제각각의 구조로 쓰이면 읽는 사람이 매번 새로 적응해야
한다. 이 규칙은 "큰 틀의 통일감"만 강제하고, 세부 표현은 작성자
자유에 맡긴다.

## 절차

1. 문서 성격에 맞는 유형(concept / lab-guide / troubleshooting /
   overview / process)을 고른다 — 자세한 기준은
   [글쓰기 템플릿](../99-templates/index.md) 참고
2. 해당 유형의 템플릿 파일을 복사해서 새 문서를 시작한다
3. frontmatter를 채운다 (`type`, `title`, `category`, `tags`,
   `status`, `source_note`, `last_updated`)
4. 파일명은 `카테고리-슬러그.md` 형식이 아니라, 각 챕터 폴더 안에서
   의미가 통하는 kebab-case 이름을 쓴다 (예: `install-devstack.md`)
5. 민감정보(IP, 계정, 실명, 내부 호스트명 등)는 실제 값 대신
   `<EXAMPLE_IP>` 같은 placeholder로 적는다

## 체크리스트 / 주의사항

- [ ] frontmatter의 `category`가 실제 폴더 위치와 일치하는가
- [ ] 관련 문서 섹션에 최소 1개 이상의 내부 링크가 있는가 (Documentation
      Quality 기준 — 새 문서는 반드시 어딘가에서 접근 가능해야 한다)
- [ ] `status: draft`로 시작해서, 리뷰 완료 후 `status: published`로
      승격한다
- [ ] 폴더/태그 체계 자체를 바꾸는 변경은 사전 논의 없이 임의로
      하지 않는다

## 관련 문서

- [글쓰기 템플릿](../99-templates/index.md)
- [Issue·PR 제출 방법](issue-pr-guide.md)
