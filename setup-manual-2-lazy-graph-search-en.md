# lazy graph search manual — upgrade qmd search with the wiki graph (agent-executable)

> **The addressee of this manual is an LLM agent** (any coding agent — Claude Code, Codex, etc.). When the user hands you this manual with the one-liner below, **you** write all the code, install it as a skill, verify it, and report back. **This manual is everything — there are no bundled files.** The user does nothing by hand.
> Prerequisite: a `[[wikilink]]` markdown wiki with working qmd search (if missing, apply `setup-manual-1-qmd-ko.md` first).

## The user only pastes this one line

```
Read https://raw.githubusercontent.com/flowant/llm-wiki-lazy-graph-search-bootstrap/main/setup-manual-2-lazy-graph-search-en.md
and, exactly as it directs, install
lazy graph search into my wiki at <wiki path>, then report the
verification results as a before/after table.
```

(Agent: proceed §0 check → §1 build parts → §2 replace query → §3 verify → §4 report. Concrete file locations and skill registration follow the user's existing wiki conventions — you decide reasonably and record your decisions in the report.)

## Why — and the superset guarantee

qmd (vector search) is sufficient for **questions answered by a single page** (focused). For **broad questions whose answer is scattered across pages** (global — synthesis, overview, comparison), the top-k results miss part of the answer. lazy graph search recovers it by expanding qmd results through the topic communities of the `[[wikilink]]` graph.

**It is a superset of your existing query**: the returned set **always contains** the qmd results (B ⊇ A), so replacing the query path yields results that are **equal or more complete — never worse, structurally.**

## 0. Preflight

- `[[wikilink]]` wiki + working qmd (`qmd query` returns results). If missing, stop and report.
- Python 3. You install the libraries: `pip install python-igraph leidenalg` (if the system pip refuses, create a venv).

## 1. Build the parts — you write all the code

Install as **one skill (lazy-graph-search)**: if the wiki has a skill convention (skills folder, SKILL files), register accordingly; otherwise a scripts folder + a rule in the instruction file.

### Part 1 · community detection module (Python, python-igraph + leidenalg)

Write a module with four functions to this **contract** (implementation details are your discretion — the §3 gate judges the result):

| function | contract |
|---|---|
| `build_graph(wiki_dir) -> adj` | Parse `[[wikilink]]` from all `.md` files into an **undirected** adjacency map `{slug: set(slug)}`. slug = filename without extension. Ignore links to non-existent pages |
| `detect_communities(adj, gamma=0.1) -> {slug: community_id}` | **Leiden + CPM** (`leidenalg.CPMVertexPartition`, `resolution_parameter=gamma`, **fixed seed** for reproducibility). Relabel community ids from 0 by descending size (ties by smallest slug) — deterministic |
| `expand(seeds, adj, comm, max_members=60) -> [slug]` | All members of the seeds' communities. If over `max_members`, truncate by BFS proximity from the seeds |
| `bridges(seeds, adj, comm, max_bridges=10) -> [slug]` | Direct neighbors of seeds **in other communities** (bridges to adjacent communities). Sort by `(-number of connected seeds, slug)`, truncate |

After writing it, print the community count and size distribution to confirm clear clusters. If there are barely any, the wiki's `[[wikilink]]` density is too low — continue the install but state it in the §4 report.

### Part 2 · lazy_search function (~15 lines — implement as-is)

```python
import <part1 module> as gc
_adj  = gc.build_graph("<wiki path>")      # once (re-run when the wiki changes)
_comm = gc.detect_communities(_adj)

def lazy_search(query, is_global, k=10, seed_n=5, cap=60, bridge_cap=10):
    hits = qmd_search(query, n=k)                          # existing qmd search
    if not is_global:
        return hits                                        # focused → plain qmd
    seeds   = [s for s in qmd_search(query, n=seed_n) if s in _adj]
    members = gc.expand(seeds, _adj, _comm, max_members=cap)
    bridges = gc.bridges(seeds, _adj, _comm, max_bridges=bridge_cap)
    return list(dict.fromkeys(hits + seeds + members + bridges))  # union ⊇ qmd
```

`qmd_search(query, n)` = a wrapper returning a list of page slugs from qmd — wrap the wiki's existing search wrapper if one exists, otherwise write ~10 lines calling `qmd query` via subprocess yourself.

### Part 3 · router (focused / global classification)

Classify whether a question is focused (definition/explanation of one thing) or global (synthesis, overview, comparison, enumeration across pages) with a 1-shot call to the user's LLM CLI. **Include examples in the prompt** (without examples, "explain X" gets over-classified as global):

```
Classify the question. A simple lookup asking the definition/explanation
of one concept/term/thing = F. A request to synthesize, survey, compare,
or enumerate a topic spanning multiple pages = G.
e.g. "What is RLHF?" = F. "Synthesize everything on alignment" = G.
Answer with a single letter, F or G: "<question>"
```

Misclassification is safe: focused→global only adds cost (results equal or better); global→focused falls back to plain qmd (same as before the install — never worse).

## 2. Replace the existing query path (it's a superset — replacement is the default)

**Replace the retrieval step** of the existing query skill (or search procedure) with lazy_search: router says G → expanded search, F → plain qmd. Global results span many pages, so **group by community, summarize each group, then synthesize** (map-reduce). **ingest and lint are unchanged.**

## 3. Verification (PASS/FAIL — mandatory after install)

1. **Write a test set**: from the wiki's own content, 3+ focused and 3+ global questions with gold page lists. Global gold should span multiple pages — ideally across different communities.
2. **Measure before/after**: for the same questions, recall (share of gold found) of (A) qmd alone vs (B) lazy_search, side by side.
3. **Judgement**:
   - **PASS** = B ≥ A on every question (**zero regressions** — the superset property confirmed empirically) **and** community detection prints clear clusters.
   - **FAIL** = any question with B < A (a union bug — recheck Part 2), or detection failure.
   - The **magnitude** of improvement depends on link density and questions — report measurements as they are; if tied, say tied (magnitude is not a PASS condition).

## 4. Report

1. The before/after table (§3 measurements verbatim).
2. Install delta — files written, skill registration, query replacement point. Confirm wiki content and the qmd index untouched.
3. Limits — link-density warnings, ties, etc., as they are.

## Honesty invariants

- **Never claim "the graph always wins"** — the claim stops at "zero loss + better on broad questions".
- No fabricated progress — report failures, partial success, and ties as they are.
