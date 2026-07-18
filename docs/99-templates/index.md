---
type: overview
title: 글쓰기 템플릿
category: 99-templates
tags: []
status: draft
source_note: "3. 문서 정규화 작업 방안 — 유형별 템플릿 초안"
last_updated:
---

# 글쓰기 템플릿

새 문서를 쓰기 전에 문서 성격에 맞는 유형을 고르고, 해당 템플릿을
복사해서 시작하세요. 모든 문서는 동일한 frontmatter 스키마를 씁니다.

```yaml
---
type: concept                  # concept | lab-guide | troubleshooting | overview | process
title: VXLAN이란
category: 03-network-basics    # 폴더 체계와 매핑
tags: [network-theory]         # tags_allowed 목록 안에서만 선택 (목록은 추후 확정)
status: draft                  # draft | review | published
source_note: "Network Plan"    # 원본 자료명
last_updated: 2026-07-15
---
```

## 유형 5종

| 유형 | 성격 | 본문 구조 | 템플릿 |
| --- | --- | --- | --- |
| `concept` | 개념 설명 | 한줄 정의 → 왜 필요한가 → 핵심 개념 → 관련 문서 | [concept.md](concept.md) |
| `lab-guide` | 기술 실습 절차 | 목표 → 사전 환경 → 단계별 절차 → 성공 판정 기준 → 관련 문서 | [lab-guide.md](lab-guide.md) |
| `troubleshooting` | 증상→원인→해결 | 증상 → 원인 → 해결 | [troubleshooting.md](troubleshooting.md) |
| `overview` | 프로젝트/문서 소개 | 소개 → 참여 방법 → 문서 지도 | [overview.md](overview.md) |
| `process` | 참여·협업 절차 안내 | 목적 → 절차 → 체크리스트 → 관련 문서 | [process.md](process.md) |
