# lazy graph search 매뉴얼 — qmd 검색을 그래프로 업그레이드 (에이전트 실행형)

> **이 매뉴얼의 수신자는 LLM 에이전트다** (Claude Code·Codex 등 무관). 사용자가 이 매뉴얼과 아래 한 줄을 주면, 에이전트인 **네가** 필요한 코드를 전부 작성해 스킬로 설치하고, 검증하고, 보고한다. **이 매뉴얼 하나가 전부다 — 동봉 파일은 없다.** 사용자가 직접 하는 일은 없다.
> 전제: `[[wikilink]]` 마크다운 위키 + qmd 검색 동작 (없으면 `setup-manual-1-qmd-ko.md` 먼저).

## 사용자는 이 한 줄만

```
https://raw.githubusercontent.com/flowant/llm-wiki-lazy-graph-search-bootstrap/main/setup-manual-2-lazy-graph-search-ko.md
를 읽고, 그 지시대로 내 위키 <위키 경로> 에
lazy graph search 를 설치하고, 검증 결과를 before/after 표로 보고하라.
```

(에이전트: §0 점검 → §1 부품 작성 → §2 query 교체 → §3 검증 → §4 보고 순서. 구체 파일 위치·스킬 등록 방식은 사용자 위키의 기존 규약을 따라 네가 정하고, 정한 것을 보고에 기록한다.)

## 왜 — 그리고 상위 호환 보장

qmd(벡터 검색)는 답이 **한 페이지에 있는 질문**(focused)엔 충분하다. 답이 **여러 페이지에 흩어진 넓은 질문**(global — 종합·개관·비교)에선 상위 k 개가 정답의 일부분을 놓친다. lazy graph search 는 qmd 결과를 `[[wikilink]]` 그래프의 주제 커뮤니티로 확장해 이를 회수한다.

**기존 query 의 상위 호환이다**: 반환 집합이 qmd 결과를 **항상 포함**(B ⊇ A)하므로, 기존 query 의 검색 경로를 교체해도 결과는 **같거나 더 정교하다** — 나빠지는 경우가 구조적으로 없다.

## 0. 전제 점검

- `[[wikilink]]` 위키 + qmd 동작 (`qmd query` 가 결과 반환). 없으면 중단·보고.
- Python 3. 라이브러리는 네가 설치: `pip install python-igraph leidenalg` (시스템 pip 이 거부하면 venv 를 만들어 우회).

## 1. 부품 작성 — 코드 전부 네가 만든다

**lazy-graph-search 스킬 1개**로 설치한다: 위키에 스킬 규약(스킬 폴더·SKILL 파일)이 있으면 그 규약대로 등록하고, 없으면 스크립트 폴더 + 지침 파일 규칙로 둔다.

### 부품 1 · 커뮤니티 검출 모듈 (Python, python-igraph + leidenalg)

아래 **계약**대로 함수 4개를 가진 모듈을 작성하라 (구현 세부는 재량 — §3 검증 게이트가 판정한다):

| 함수 | 계약 |
|---|---|
| `build_graph(wiki_dir) -> adj` | 위키의 모든 `.md` 에서 `[[wikilink]]` 를 파싱해 **무향 그래프** 인접표 `{slug: set(slug)}`. slug = 파일명(확장자 제외). 존재하지 않는 페이지로의 링크는 무시 |
| `detect_communities(adj, gamma=0.1) -> {slug: community_id}` | **Leiden 알고리즘 + CPM** (`leidenalg.CPMVertexPartition`, `resolution_parameter=gamma`, **seed 고정** — 재현성). community_id 는 크기 내림차순(동률 시 최소 slug 순)으로 0부터 재라벨 (결정론) |
| `expand(seeds, adj, comm, max_members=60) -> [slug]` | seed 들이 속한 커뮤니티의 전체 멤버. `max_members` 초과 시 seed 로부터 BFS 근접 순으로 절단 |
| `bridges(seeds, adj, comm, max_bridges=10) -> [slug]` | seed 의 **직접 이웃 중 다른 커뮤니티** 노드 (인접 커뮤니티로 건너가는 다리). `(-연결된 seed 수, slug)` 정렬 후 상한 절단 |

작성 후 확인: 커뮤니티 개수·크기 분포를 출력해 뚜렷한 클러스터가 나오는지 본다. 클러스터가 거의 없으면 위키의 `[[wikilink]]` 밀도가 부족한 것 — 설치는 계속하되 §4 보고에 적어라.

### 부품 2 · lazy_search 함수 (~15줄 — 이대로 구현)

```python
import <부품1 모듈> as gc
_adj  = gc.build_graph("<위키 경로>")      # 최초 1회 (위키 변경 시 재실행)
_comm = gc.detect_communities(_adj)

def lazy_search(query, is_global, k=10, seed_n=5, cap=60, bridge_cap=10):
    hits = qmd_search(query, n=k)                          # 기존 qmd 검색
    if not is_global:
        return hits                                        # focused → qmd 그대로
    seeds   = [s for s in qmd_search(query, n=seed_n) if s in _adj]
    members = gc.expand(seeds, _adj, _comm, max_members=cap)
    bridges = gc.bridges(seeds, _adj, _comm, max_bridges=bridge_cap)
    return list(dict.fromkeys(hits + seeds + members + bridges))  # 합집합 ⊇ qmd
```

`qmd_search(query, n)` = qmd 를 호출해 페이지 slug 리스트를 돌려주는 래퍼 — 위키에 기존 검색 래퍼가 있으면 감싸고, 없으면 `qmd query` 를 subprocess 로 부르는 ~10줄을 네가 작성하라.

### 부품 3 · 라우터 (focused / global 분류)

질문이 focused(한 대상의 정의·설명)냐 global(여러 페이지에 걸친 종합·개관·비교·나열)이냐를 사용자의 LLM CLI 1-shot 으로 분류하라. 분류 프롬프트에 **예시를 포함**할 것 (예시 없으면 "설명해줘"류를 global 로 과분류):

```
다음 질문을 분류하라. 한 개념·용어·대상 하나의 정의/설명을 묻는 단순 조회 = F.
여러 페이지에 걸친 주제를 종합·개관·비교·나열하도록 요구 = G.
예: "RLHF란?"·"X는 무엇인가" = F. "정렬 관련 내용 종합"·"RAG 기법 전반" = G.
F 또는 G 한 글자만 답하라: "<질문>"
```

오분류해도 안전하다: focused→global 은 비용만 늘고(결과는 같거나 이상), global→focused 는 qmd 기본으로 후퇴한다(도입 전과 동일 — 더 나빠지지 않음).

## 2. 기존 query 교체 (상위 호환이므로 교체가 기본)

기존 query 스킬(또는 검색 절차)의 **검색 단계를 lazy_search 로 교체**하라: 라우터가 G 면 확장 검색, F 면 qmd 그대로. global 결과는 페이지가 많으므로 **커뮤니티별로 묶어 요약 후 종합**(map-reduce)한다. **ingest·lint 는 무변경.**

## 3. 검증 (PASS/FAIL — 설치 후 반드시)

1. **테스트셋 작성**: 위키 내용으로 focused 3개 이상 / global 3개 이상의 질의와 정답 페이지 목록(gold)을 네가 만든다. global 의 gold 는 여러 페이지 — 가능하면 서로 다른 커뮤니티에 걸치게.
2. **before/after 측정**: 같은 질의로 (A) qmd 단독 vs (B) lazy_search 의 회수율(정답 중 찾은 비율)을 나란히 잰다.
3. **판정**:
   - **PASS** = 모든 질의에서 B ≥ A (**열세 0** — 상위 호환의 실측 확인) **그리고** 커뮤니티 검출이 뚜렷한 클러스터 출력.
   - **FAIL** = 어느 질의든 B < A (합집합 구현 버그 — 부품 2 재점검), 또는 검출 실패.
   - 개선 **폭**은 위키의 링크 밀도·질의에 따라 다르다 — 실측 그대로 보고하고, 동점이면 동점이라고 보고하라 (개선 폭은 PASS 조건이 아니다).

## 4. 보고

1. before/after 표 (§3 실측 그대로).
2. 설치 델타 — 작성한 파일·스킬 등록 방식·query 교체 지점. 위키 본문·qmd 인덱스 무변경 확인.
3. 한계 — 링크 밀도 경고·동점 사실 등 그대로.

## 정직 invariant

- **"그래프가 항상 이긴다" 주장 금지** — 주장은 "손해 0 + 넓은 질문 개선"까지.
- 진행 조작 금지 — 실패·부분 성공·동점도 그대로 보고한다.
