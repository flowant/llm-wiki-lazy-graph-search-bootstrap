# LLM Wiki 검색 업그레이드 — qmd → lazy graph search

**LLM 위키**(마크다운 + `[[wikilink]]`, [Karpathy "LLM Wiki" 패턴](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f))의 검색을 두 단계로 업그레이드하는 **에이전트 실행형 매뉴얼** 모음입니다. 매뉴얼을 읽는 대상은 사람이 아니라 **여러분의 AI 코딩 에이전트**(Claude Code·Codex 등)입니다 — 여러분은 한 줄만 붙여넣으면 됩니다. 설치·코드 작성·검증·보고는 에이전트가 합니다.

## 두 매뉴얼, 두 단계

| 단계 | 매뉴얼 | 언제 | 무엇이 좋아지나 |
|---|---|---|---|
| 1 | [`setup-manual-1-qmd-ko.md`](setup-manual-1-qmd-ko.md) | 위키를 index 파일(목차)로 찾고 있다면 | **qmd** = 키워드+벡터 하이브리드 검색 (다국어 임베딩). 페이지가 수백 개여도 의미로 찾음. query·ingest·lint 스킬이 qmd 를 쓰도록 갱신, index 파일은 백업 후 은퇴 |
| 2 | [`setup-manual-2-lazy-graph-search-ko.md`](setup-manual-2-lazy-graph-search-ko.md) / EN [`setup-manual-2-lazy-graph-search-en.md`](setup-manual-2-lazy-graph-search-en.md) | qmd 는 있는데 "이 주제 전부 종합해" 같은 넓은 질문이 아쉽다면 | **lazy graph search** = qmd 결과를 위키링크 그래프의 주제 커뮤니티로 확장. **기존 query 의 상위 호환** — 교체해도 결과는 같거나 더 정교 (반환이 항상 qmd 결과를 포함) |

## 사용법 — 한 줄 붙여넣기

코딩 에이전트에게 아래 한 줄을 붙여넣으세요 (repo 를 clone 하지 않아도 됩니다 — 에이전트가 URL 에서 매뉴얼을 읽습니다):

```
https://raw.githubusercontent.com/flowant/llm-wiki-lazy-graph-search-bootstrap/main/setup-manual-1-qmd-ko.md
를 읽고, 그 지시대로 내 위키 <위키 경로> 에
qmd 검색을 설치하고, 검증 결과를 보고하라.
```

qmd 가 이미 있다면 바로 2단계:

```
https://raw.githubusercontent.com/flowant/llm-wiki-lazy-graph-search-bootstrap/main/setup-manual-2-lazy-graph-search-ko.md
를 읽고, 그 지시대로 내 위키 <위키 경로> 에
lazy graph search 를 설치하고, 검증 결과를 before/after 표로 보고하라.
```

## 요구사항

- LLM 위키 (`[[wikilink]]` 마크다운) · 코딩 에이전트 CLI
- Node.js 18+ (qmd 설치용) · Python 3 (lazy graph search 용 — 라이브러리는 에이전트가 설치)

## 검증은 매뉴얼에 내장

각 매뉴얼에 PASS/FAIL 게이트가 있어, 에이전트가 설치 후 **스스로 측정하고 표로 보고**합니다. lazy graph search 의 통과 기준은 "모든 질문에서 기존 qmd 보다 나빠지지 않을 것(열세 0)" — 상위 호환을 실측으로 확인합니다.

## 이 repo 의 브랜치

- `main` — 매뉴얼 문서만 (이 4파일)
- `validate-ko/run-N` — 매뉴얼 동작 검증 기록 (에이전트가 매뉴얼만 보고 실제 설치한 증거: 지시 원문·세션 기록·검증 결과)
