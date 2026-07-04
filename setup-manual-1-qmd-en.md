# qmd manual — add hybrid search to your LLM wiki (agent-executable)

> **The addressee of this manual is an LLM agent** (any coding agent — Claude Code, Codex, etc.). When the user hands you this manual with the one-liner below, **you** perform the install, the skill updates, the verification, and the report. The user does nothing by hand.
> Prerequisite: a `[[wikilink]]` markdown LLM wiki — currently finding pages via an index file (table of contents).

## The user only pastes this one line

```
Read https://raw.githubusercontent.com/flowant/llm-wiki-lazy-graph-search-bootstrap/main/setup-manual-1-qmd-en.md
and, exactly as it directs, install
qmd search into my wiki at <wiki path>, then report the
verification results.
```

(Agent: proceed §0 check → §1 install → §2 skill updates → §3 index-file retirement → §4 verify → §5 report. Concrete locations and names follow the existing conventions of the user's wiki — you decide reasonably and record your decisions in the report.)

## 0. Preflight

- The user's wiki = `[[wikilink]]` markdown pages. **If missing, stop and report.**
- Node.js 18+ (`node --version`). If missing, stop and only explain how to install it.
- If qmd is already installed and working, skip §1 and start at §2.

## 1. Install qmd + multilingual embeddings

```bash
npm install -g @tobilu/qmd
qmd --version   # confirm
```

**Multilingual embedding setup (required for Korean and other non-English wikis)** — point qmd at a multilingual model instead of the default embedding model. Add a `models:` block to `~/.config/qmd/index.yml` (create the file if it does not exist):

```yaml
models:
  embed: hf:Qwen/Qwen3-Embedding-0.6B-GGUF/Qwen3-Embedding-0.6B-Q8_0.gguf
  rerank: hf:ggml-org/Qwen3-Reranker-0.6B-Q8_0-GGUF/qwen3-reranker-0.6b-q8_0.gguf
```

Register the wiki as a collection and index it (the first run auto-downloads the models — several minutes, hundreds of MB; tell the user). **Register only the content-pages folder** — so tables of contents and backup files do not leak into search:

```bash
qmd collection add <wiki pages folder> --name <wiki name>
qmd update && qmd embed -c <wiki name>
qmd query "<a topic that actually exists in the wiki>" -c <wiki name>   # working if related pages come back
```

The qmd index on the same machine may hold other collections, so always scope queries with `-c <wiki name>`.

## 2. Update the skills — delta only (query · ingest · lint)

If the wiki has a skill convention (skills folder, SKILL files), update those skills; if not, only write the rules into the instruction file (CLAUDE.md/AGENTS.md). **The only thing that changes is the search coupling:**

| skill | what to change (this only) |
|---|---|
| **query** (ask the wiki) | Replace page-finding: index-file lookup → **`qmd query "<question>" -c <wiki name>`**. The rest of the procedure — read the retrieved pages and synthesize — is unchanged |
| **ingest** (source → pages) | Append one line at the end of the procedure: **`qmd update && qmd embed -c <wiki name>`** — so new pages are picked up by search immediately |
| **lint** (wiki checkup) | At the start of the check, confirm index freshness with **`qmd status`**; if stale, `qmd update`. Everything else unchanged |

If a skill does not exist, do not create one — writing the rules above into the instruction file is the whole change (minimal delta).

## 3. Retire the existing index file

- **Back up** the index file (the manual table of contents, e.g. `index.md`) to `archive/` or similar.
- State explicitly in the instruction file: **"Page search uses qmd. The index file is no longer updated or consulted."**
- **If any skill procedure still contains a step that updates or consults the index file, remove it as well** (e.g. ingest's "add to the table of contents", lint's "table-of-contents consistency check") — a procedure that still tells you to update a retired file breaks the skill.
- Do not touch the wiki's content pages.

## 4. Verification (PASS/FAIL — mandatory after install)

1. **Multilingual search**: one query in the wiki's primary language (e.g. Korean) + one query in English, both about the wiki's content → the correct page appears in the top results for each.
2. **Ingest sync**: add one test page via the ingest procedure → confirm it is immediately retrievable by search → delete the test page and re-sync.
3. **PASS** = both 1 and 2 succeed. **FAIL** = search misses (recheck the model config and the collection path) or sync failure.

## 5. Report

1. Install delta — config file changes, skill modification points, index-file backup location.
2. Verification results — §4 measurements verbatim (queries, retrieved or not).
3. Limits — model download size; failures and partial successes as they are.

## Honesty invariant

- No fabricated progress — report failures and partial successes as they are. Never write something unmeasured as if it were measured.
