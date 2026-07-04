# LLM Wiki Search Upgrade — qmd → lazy graph search

> 한국어판: [README.ko.md](README.ko.md)

**Agent-executable manuals** that upgrade search for an **LLM wiki** (markdown + `[[wikilink]]`, the [Karpathy "LLM Wiki" pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)) in two steps. The manuals are addressed to **your AI coding agent** (Claude Code, Codex, etc.), not to you — you paste a single instruction; the agent installs, writes the code, verifies, and reports.

## Two manuals, two steps

| Step | Manual | When | What you get |
|---|---|---|---|
| 1 | [`setup-manual-1-qmd-ko.md`](setup-manual-1-qmd-ko.md) (Korean) | Your wiki is still searched via an index file (table of contents) | **qmd** = keyword + vector hybrid search (multilingual embeddings). Finds pages by meaning even at hundreds of pages. Updates the query/ingest/lint skills; the index file is retired after backup |
| 2 | [`setup-manual-2-lazy-graph-search-en.md`](setup-manual-2-lazy-graph-search-en.md) / KO [`setup-manual-2-lazy-graph-search-ko.md`](setup-manual-2-lazy-graph-search-ko.md) | qmd works, but broad "synthesize everything about X" questions come up short | **lazy graph search** = expands qmd results into topic communities on the wikilink graph. **A superset of your existing query** — switching never makes results worse (returns always include the qmd hits) |

## Usage — paste one line

Paste this to your coding agent (no clone needed — the agent reads the manual from the URL):

```
Read https://raw.githubusercontent.com/flowant/llm-wiki-lazy-graph-search-bootstrap/main/setup-manual-1-qmd-ko.md
and, exactly as it directs, install qmd search into my wiki at <wiki path>,
then report the verification results.
```

(The step-1 manual is currently Korean-only — coding agents follow it fine and will report back in your language.)

If you already have qmd, go straight to step 2:

```
Read https://raw.githubusercontent.com/flowant/llm-wiki-lazy-graph-search-bootstrap/main/setup-manual-2-lazy-graph-search-en.md
and, exactly as it directs, install lazy graph search into my wiki at <wiki path>,
then report the verification results as a before/after table.
```

## Requirements

- An LLM wiki (`[[wikilink]]` markdown) · a coding agent CLI
- Node.js 18+ (for qmd) · Python 3 (for lazy graph search — libraries are installed by the agent)

## Verification is built into the manuals

Each manual carries PASS/FAIL gates: after installing, the agent **measures and reports a table on its own**. The pass bar for lazy graph search is "no question may do worse than plain qmd (zero regressions)" — the superset claim is verified by measurement, not assumed.

## Branches

- `main` — manual documents only. Only manual versions that passed a real end-to-end agent validation run are merged here.
