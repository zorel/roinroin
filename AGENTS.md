# Repository wiki schema

This repository carries an LLM-maintained wiki in `wiki/`. It is the compiled
understanding of the codebase: architecture, module responsibilities, domain
vocabulary, invariants, and task recipes. The raw sources stay immutable; the
wiki is what compounds.

## Layers

- **Raw sources (never edited by the wiki workflow):** `src/`, `Cargo.toml`,
  `Cargo.lock`, `README.md`, `CHANGELOG.md`, `roinroin.example.toml`,
  `Makefile`, `.github/workflows/`, `assets/`.
- **Wiki (LLM-owned):** `wiki/**.md`, catalogued by `wiki/index.md`, with the
  append-only `wiki/log.md` timeline.
- **Schema:** this file.

## Read order

1. `wiki/index.md` — catalog, source map, "read when" hints. Always start here.
2. The one or two pages it points at.
3. `wiki/log.md` — what changed recently, if the task touches an area with
   recent ingests.
4. Raw source **only** for the symbol the wiki points at. Never re-read the
   whole `src/` to answer a question the wiki already answers.

If the wiki and the code disagree, the code wins: fix the page, then append a
log entry. Never trust a stale page over a symbol you just read.

## Search tooling

- `rg` (ripgrep 15) is the primary search. Examples:
  - `rg -n 'norloge' wiki/` — concept lookup.
  - `rg -n 'fn (analyze|resolve_reference)' src/` — symbol lookup.
- `mdq` 0.10 (Rust, single binary, installed at `~/.local/bin/mdq`) extracts
  Markdown fragments; selectors mirror Markdown syntax:
  - `mdq '# Architecture' wiki/architecture.md`
  - `mdq '# Feature map | -' wiki/overview.md` (section, then list items)
  - `mdq 'P: reconnect' wiki/modules/net.md`
- No vector index. Deliberate: at this size the `index.md` catalog + `rg` beat
  a daemon/index pipeline. `qmd` (Node/TypeScript) was rejected because a JS
  runtime and a separate index are not worth it for a repo wiki. Revisit only
  if the wiki exceeds ~300 pages or needs cross-lingual semantic search; then
  prefer a Rust indexer (tantivy) over porting qmd.

## Page conventions

- English prose; French UI strings quoted verbatim (`« Envoyer »`).
- Cite `path` plus **symbol names** (`src/net.rs::poll_once`), not line
  numbers; lines drift with every commit.
- Every page except `index.md` and `log.md` starts with YAML frontmatter:
  ```yaml
  ---
  title: ...
  tags: [module]
  sources: [src/net.rs, src/app/sources.rs]
  updated: YYYY-MM-DD
  ---
  ```
- Cross-link with relative Markdown links. No orphan pages: everything is
  reachable from `index.md` and linked from at least one other page.
- State behavior as fact only when traceable to a symbol, README, CHANGELOG or
  config example. Mark guesses `[inference]`; prefer deleting them.
- Keep pages skimmable: short paragraphs, tables for constants/endpoints,
  diagrams only where structure is real.

## Workflows

### Query

1. Catalog search: `rg -n '<term>' wiki/index.md wiki/`.
2. Read the owning page (`mdq` for one section).
3. Drill into the cited symbols in `src/`.
4. If the answer is new and reusable, file it: add/extend a page and log it.

### Ingest (code change, release, or new source)

1. Determine the behavior delta from `git diff`, `CHANGELOG.md`, or the commit.
2. Update every owning page, then `wiki/index.md` summaries if the map changed.
3. Append to `wiki/log.md`, newest last, one parseable heading:
   ```
   ## [YYYY-MM-DD] ingest | short title
   - source: commit/tag/file
   - pages: wiki/modules/net.md, wiki/invariants.md
   - change: one or two sentences of behavior, not file churn
   ```
4. Lint the touched pages (below).

### Lint

Run after a batch of ingests, and whenever asked to health-check the wiki:

- every link resolves; every page is in `index.md`; no orphan pages;
- no line-number citations; citations still name existing symbols
  (`rg -n 'fn <name>' src/`);
- claims vs current code: config fields, endpoints, constants, defaults;
- contradictions between pages; superseded claims left behind;
- missing glossary entries for new domain terms;
- `updated` frontmatter bumped on edited pages.

Useful check: `rg -n '\.md\)' wiki/ | ...` and a link-existence pass with a
throwaway shell loop. `wiki/log.md` entries must keep the `## [YYYY-MM-DD]`
prefix so `grep '^## \[' wiki/log.md | tail -5` works.

## Scope

The wiki documents the application in this repository. It does not document
gb2c server internals, the bouchot standard beyond what the client implements,
or third-party crates beyond their role here. When a question reaches those
edges, link out (README, standard URL) instead of copying.
