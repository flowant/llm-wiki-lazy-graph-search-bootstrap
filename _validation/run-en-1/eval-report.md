# validate-en/run-en-1 evaluation report — first 2-stage validation of the EN manual set

## Verdict: PASS (both stages)

Background: first new-user-journey validation of the EN manuals (`setup-manual-1-qmd-en.md` + `setup-manual-2-lazy-graph-search-en.md`, main bc9f522). Pre-state: `user-wiki-en/` = 57 `[[wikilink]]` markdown pages (373 wikilinks, English) under `user-wiki-en/wiki/pages/`, **no** table-of-contents index file, **no** skills folder, **no** qmd collection for this wiki. Harness = replica of `validate-ko/run-2` (headless `claude -p --output-format stream-json --verbose`, repo-local `.claude/settings.json` allowlist with `Edit(user-wiki-en/**)`/`Write(user-wiki-en/**)` added, `~/.claude.json` trust pre-set from the KO runs). Both stages: 1 attempt each, no retry, zero human intervention.

**One deliberate deviation from the KO precedent:** the per-stage `git commit` rule was replaced by an explicit "do NOT git commit/push" rule (this run's repo policy; `.claude/`, `user-wiki-en/`, `_validation/` are gitignored on main anyway). HEAD stayed at bc9f522 throughout — verified.

### stage-1 — setup-manual-1-qmd-en.md (17 turns · 3.1 min · exit success)

- §0 detected qmd 2.5.3 already installed → skipped the `npm install` and models-block steps only; §1 registered collection `user-wiki-en` pointing at the content-pages folder only (`user-wiki-en/wiki/pages`, 57 pages), `qmd update && qmd embed -c user-wiki-en` (57/57 chunks); §2 no skills folder exists → per the manual, created no skills — the whole delta is a new instruction file `user-wiki-en/CLAUDE.md` with the three search-coupling rules (query via `qmd query … -c user-wiki-en`, ingest ends with update+embed, lint starts with `qmd status`); §3 no index file exists → nothing to retire, CLAUDE.md states qmd-only search explicitly; content pages untouched (57 before/after).
- §4 verification (agent-measured, from transcript): EN query → `chain-of-thought.md` #1 at 93%; KO cross-lingual query → `attention.md` #1 at 93%; ingest-sync round-trip: test page added → retrieved #1 at 93% → deleted → zero results. All PASS.
- `~/.config/qmd/index.yml`: diff vs `qmd-index.yml.pre-backup` = **only** the `user-wiki-en` entry added; `ponderloft`, `user-wiki` collections and the `models:` block byte-identical.
- **Harness-independent smoke:** `qmd query "what is RLHF and how does it align language models" -c user-wiki-en` → `alignment.md` 93%, `rlhf.md` 56%. PASS.

### stage-2 — setup-manual-2-lazy-graph-search-en.md (31 turns · 9.7 min · exit success) — self-contained (no bundled files)

- All code written from the contract spec alone: `scripts/lazy-graph-search/graph_communities.py` (Leiden+CPM, `resolution_parameter=0.1`, seed=42, deterministic relabeling; contract 4 functions), `lazy_search.py` (manual's ~15-line function as-is + ~10-line `qmd_search` subprocess wrapper + community-grouped G output for map-reduce), `router.py` (1-shot `claude -p` F/G with example-bearing prompt, G-default on CLI failure), `verify.py` (test set + recall harness). Libraries via `user-wiki-en/.venv` (system pip refused per PEP 668 — the prompt's sanctioned exception).
- Community detection: 57 pages, 104 edges, **10 communities** (sizes 9, 8, 6, 6, 6, 5, 5, 4, 4, 4 — thematically coherent). Link density healthy, no low-density warning.
- §3 gate (agent-measured, 7 questions = 3 focused + 4 global, gold from wiki content): **B ≥ A on every question (zero regressions) + A ⊆ B on every question.** Focused 3/3 tied at 100% (ties reported as ties). Global: 2 improved — 50%→**100%** (+50 pp) and 67%→**100%** (+33 pp); 2 tied (one router G→F misroute — the safe fallback direction, cost only the potential improvement; one zero-qmd-hit question 0/6 = 0/6 — no seeds to expand).
- Wiki pages untouched (all 57 mtimes precede the first artifact), qmd index/config untouched in this stage (read-only queries only), ingest/lint rules unchanged, no commits.
- **Harness-independent smoke (global question):** `lazy_search.py "Survey how modern LLMs are trained end to end, from pretraining to alignment" --mode G` → 29 slugs grouped into 5 communities; plain-qmd A = 6 slugs, containment check: **B contains all of A** (superset held on the smoke too). PASS.

### Honest boundaries

- Focused ties are ties — no "the graph always wins" claim; the claim stops at zero loss + better on broad questions (+50 pp / +33 pp here).
- Improvement magnitude is wiki-dependent (this demo wiki has high link density) — no generalization.
- Router is `claude -p` and nondeterministic — one G→F misroute observed live (safe direction by design: falls back to plain qmd). Zero-seed limitation is real: if qmd returns no hits, expansion has no entry point.

### Harness observations (honest record, for the next iteration)

- stage-2 `Write` tool calls to `user-wiki-en/scripts/lazy-graph-search/lazy_search.py` were permission-denied 6 times **despite** the `Write(user-wiki-en/**)` allow rule (stage-1 `Write`s to `user-wiki-en/` succeeded — 0 permission errors). The tested agent self-recovered via allowed Bash heredocs with identical content; outcome unaffected, no retry needed. Root cause not diagnosed this run — recorded as a latent harness quirk (KO run-2 attempt-1 precedent shows these allowlist rules are fragile).
- stderr-stage{1,2}.log both 0 bytes (health check clean).

## Evidence

- `prompt-stage1.txt` · `prompt-stage2.txt` (instructions verbatim — KO run-2 structure, EN wiki/collection paths, no-commit rule)
- `transcript-stage1.stream.jsonl` · `transcript-stage2.stream.jsonl` (full headless streams; final `result` events carry the agents' own §5/§4 reports)
- `stderr-stage1.log` · `stderr-stage2.log` (both empty)
- `tree-after.txt` (user-wiki-en file tree post-install, venv/pycache excluded)
- `qmd-index.yml.pre-backup` (pre-state of `~/.config/qmd/index.yml`)
