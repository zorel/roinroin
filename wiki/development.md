---
title: Development, build, verification
tags: [development]
sources: [Cargo.toml, Makefile, README.md, .github/workflows/release.yml, CHANGELOG.md]
updated: 2026-11-28
---

# Development

## Toolchain and system prerequisites

- Rust **1.88+** (`rust-version = "1.88"`, edition 2021).
- A graphical session (X11 or Wayland) to run the app.
- `libxkbcommon` + Wayland/X11 client libraries (winit). Debian/Ubuntu:
  `build-essential pkg-config libxkbcommon-dev libwayland-dev libx11-dev`.
- No system emoji font needed; Twemoji Mozilla is embedded.
- A notification daemon for desktop notifications (optional for development).

## Commands

| Command | Effect |
|---|---|
| `cargo build --release` | optimized binary in `target/release/roinroin` |
| `cargo run --release` | build + run |
| `cargo test` | unit tests (no integration-test directory) |
| `make check` | `cargo fmt --check` + `cargo clippy --all-targets -- -D warnings` |
| `make install` | binary → `~/.local/bin`, `.desktop`, hicolor icon |
| `make install PREFIX=/usr/local` | install elsewhere |
| `make uninstall` | remove installed files |
| `make clean` | `cargo clean` |

Release profile: thin LTO, one codegen unit, symbols stripped. Dev profile:
opt-level 1 for the app and 2 for dependencies.

## Tests

~71 `#[test]` functions live in module-level `#[cfg(test)]` blocks (no
`tests/` directory). Densest coverage:

| Area | File | ~Tests |
|---|---|---|
| conversation | `src/conversation.rs` | 13 |
| app helpers (tags, notifications) | `src/app.rs` | 13 |
| BML/norloges | `src/message.rs` | 12 |
| net protocol/SSE | `src/net.rs` | 9 |
| composer edits | `src/app/composer.rs` | 7 |
| config defaults/parsing | `src/config.rs` | 5 |
| TSV/XML | `src/tsv.rs` | 5 |
| model keys/time/UA | `src/model.rs` | 4 |
| UI helpers | `src/ui.rs` | 2 |
| notifications | `src/notify.rs` | 1 |

Run a slice with `cargo test conversation::` (or another module path). There is
no headless UI test harness; UI changes need a manual run.

## CI / release

`.github/workflows/release.yml` runs on `v*` tags (or manual dispatch), builds
`x86_64-unknown-linux-gnu` and `aarch64-unknown-linux-gnu` on Ubuntu runners,
packages the binary + README + CHANGELOG + LICENSE + example config + desktop
file + icon + Twemoji license, and creates a GitHub release. Release notes are
extracted from the matching `## [VERSION]` section of `CHANGELOG.md`. There is
no test/lint CI job; run `make check` and `cargo test` locally.

## Runtime flags and environment

| CLI flag | Env var | Effect |
|---|---|---|
| `--gb2c URL`, `--url URL` | `ROINROIN_GB2C` | replace configured servers with this one (`cli`) |
| `--nickname NAME`, `--info NAME` | `ROINROIN_NICKNAME` | override nickname |
| `--no-notifications` | `ROINROIN_NO_NOTIFICATIONS` | disable notifications |
| `--debug-http` | `ROINROIN_DEBUG_HTTP` | log HTTP status/headers (never bodies) |
| `--profile` | `ROINROIN_PROFILE=1` | 5 s timing report + slow-op logs |

`--help`/`--version` print and exit before iced starts; unknown flags exit 2.
CLI flags are implemented by setting env vars before config load.

## Change recipes

### Add a config setting

1. `src/config.rs`: add the field to `Config`, its `Default`, and validation if
   needed. `#[serde(default)]` keeps old files loadable.
2. `roinroin.example.toml` + README config table.
3. `src/app.rs` (`SettingsDraft::from_config`) and `src/app/settings.rs`
   (`apply_settings` copies every field) — otherwise the field silently reverts
   on apply.
4. `src/ui.rs::settings_view`: add the control.
5. CHANGELOG entry.

### Add a network operation

1. `src/net.rs`: async function with explicit timeout and bounded read.
2. `src/app.rs`: `Message` variant + `label()` arm.
3. `src/app/update.rs`: update arm producing/consuming the `Task`.
4. Producer: `src/app/sources.rs` (`refresh_tasks`/`poll_boards`) or a UI
   action; keep one in-flight guard if it can repeat.
5. Tests for parsing/limits where the operation has wire data.

### Add a BML token or link behavior

1. `src/message.rs`: token variant + scan arm + `plain_text()` +
   `ParsedMessage` side tables if needed.
2. `src/ui.rs::message_spans`: render it (and `HoverRich` link action if
   interactive).
3. `src/app.rs::LinkAction` + `handle_link`/hover arm if it reacts.
4. `src/conversation.rs` only if the token creates reply edges (norloges).
5. Update [modules/message](modules/message.md) and the glossary if the term is
   new.

### Change feed/analysis behavior

Read [invariants](invariants.md) first. Preserve:

- dedupe before `analysis_dirty` (identical posts must not rebuild);
- batching of SSE bursts;
- notifications before read-marker advancement;
- full-rebuild assumptions in `conversation::analyze`.

### Touch the UI

Run the app and inspect the actual window; there are no screenshot tests.
Avoid changing column child counts (composer/overlay stability), avoid
`on_move` on large widgets, and keep French UI strings consistent with the
rest of the app.

## Documentation expectations

Behavior changes update `README.md` (feature lists/table), the affected wiki
page, and `CHANGELOG.md`. Release notes come from CHANGELOG, so the heading must
match the tag version (`## [0.5.0] - YYYY-MM-DD`).
