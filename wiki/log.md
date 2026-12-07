# Wiki log

Append-only. Each entry starts with `## [YYYY-MM-DD]` so
`grep '^## \[' wiki/log.md | tail -5` works.

## [2026-11-28] ingest | initial wiki from v0.5.0 snapshot
- source: working tree at commit `11abe0b` ("Release v0.5.0"), README.md,
  CHANGELOG.md, roinroin.example.toml, all 23 files under `src/`
- pages: index, overview, architecture, domain, invariants, development,
  modules/{app,ui,net,conversation,message,model,config,support}
- change: compiled the architecture (Elm update loop, SSE state machine,
  full-rebuild conversation analysis, bounded TSV/XML ingestion, config/state
  persistence, four screens and three overlays), the bouchot glossary, and the
  hard invariants; installed `mdq` for section-level Markdown queries.

## [2026-11-28] lint | initial consistency pass
- source: cross-check of wiki claims against symbols in `src/`
- findings:
  - `PersistedState::window_width/height` are read at startup but never
    written; recorded under latent risks.
  - early-return update arms skip post-update analysis/notification work;
    documented as fragile but currently safe.
  - `analyze`'s `now` parameter is unused; `stats` is test-only.
- no broken links or orphan pages at this revision.

## [2026-12-03] ingest | clip rich text to paragraph bounds
- source: `src/hover_text.rs` (`HoverRich::draw`)
- pages: wiki/modules/ui.md
- change: `HoverRich` now draws highlights, selection and text through
  `renderer.with_layer(layout.bounds(), …)`. A gb2c post with 1999 stacked
  combining marks (message 3144) no longer paints a 700 px dashed column over
  the whole timeline; the zalgo stack is clipped to its own row.

## [2026-12-07] release | v0.6.0
- source: working tree, `Cargo.toml`, `CHANGELOG.md` (`## [0.6.0]`)
- pages: wiki/index.md, wiki/overview.md
- change: v0.6.0 ships bigorno/reply notifications at normal urgency by
  default (new `notifications.critical` opt-in restores critical/DND-bypass
  behavior) and clips `HoverRich` to the paragraph bounds against zalgo
  overflow; snapshot references advanced from v0.5.0 to v0.6.0.
