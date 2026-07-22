# CLAUDE.md

## 리포 목적

기술을 독립적으로 실험하고 검증하는 저장소.
3개 리포의 관계: `developer-roadmap`(이론/ADR) → `developer-labs`(기술 검증) → `commerce-platform`(실제 적용)

---

## 디렉토리 구조

```
{기술명}-lab/
├── README.md       # 실험 목적, 결과 요약
└── src/            # 실험 코드

algorithm/src/main/java/
├── leetcode/
│   └── lc{번호}/
│       └── Main.java
└── programmers/
    └── {문제명}/
        └── Main.java
```

---

## Lab 진행 규칙

- 각 Lab은 독립된 폴더로 관리 (`redis-lab/`, `kafka-lab/` 등)
- Lab마다 `README.md` 필수 작성 (실험 목적, 결과 요약, commerce-platform 적용 가능 여부)
- 실험이 끝나면 결과를 `developer-roadmap`의 해당 ADR에 링크로 연결

---

## 로드맵 준수 규칙

- 모든 작업은 `developer-roadmap/docs/roadmap/fullstack-roadmap.md` 및 각 Phase 상세 계획을 기준으로 진행한다
- 로드맵과 다른 방향으로 진행해야 할 경우, 먼저 사용자에게 내용을 설명하고 확인을 받은 후 진행한다
- 커밋 전에 작업 내용이 로드맵과 다른 점이 있는지 확인하고, 차이가 있으면 사용자에게 알린다

---

## 커밋 메시지 규칙

`developer-roadmap/docs/conventions.md` 참고.

- 제목 한 줄만 작성 (`<type>: <subject>`)
- 상세 메시지(body) 작성 금지

---

## 브랜치 전략

`developer-roadmap/docs/conventions.md` 참고.

- 작업은 항상 `feature/기능명` 브랜치에서 진행
- `main` 브랜치에 직접 커밋 금지
- PR 머지 전 self-review 1회 필수
