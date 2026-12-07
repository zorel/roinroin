# roinroin wiki — index

Compiled understanding of the `roinroin` repository (v0.6.0 snapshot,
2026-12-07). Read this file first; open only the pages the task needs.

Start with [overview](overview.md) if you are new to the repo, then
[architecture](architecture.md). For vocabulary (tribune, norloge, bouchot…)
use [domain](domain.md).

## Start here

| Page | Summary | Read when |
|---|---|---|
| [overview](overview.md) | What the app is, feature map, status, explicit non-goals | First contact with the repo |
| [architecture](architecture.md) | Layers, Elm loop, data flow, threading, failure and trust model | Before touching any module |
| [domain](domain.md) | Bouchot/tribune glossary and how each term maps to code | A French domain term is unclear |
| [invariants](invariants.md) | Hard rules, gotchas, latent risks found while compiling this wiki | Before changing behavior or reviewing a diff |

## Modules

| Page | Summary | Read when |
|---|---|---|
| [modules/app](modules/app.md) | `App` state, `Message` enum, update order, subscriptions, submodules | State/update/scheduling changes |
| [modules/ui](modules/ui.md) | Widget tree, sidebar, post cards, composer, screens, hover overlays | Visual/layout/input changes |
| [modules/net](modules/net.md) | HTTP endpoints, SSE reconnect state machine, OAuth, bounded reads | Network, polling, posting, auth |
| [modules/conversation](modules/conversation.md) | Reply graph, norloge resolution, bàk propagation, roots/colors | Threads, badges, replies, filtering |
| [modules/message](modules/message.md) | BML scanner, tokens, norloge grammar, bigornos, quotes | Rendering or parsing post text |
| [modules/model](modules/model.md) | Source/tribune/post keys, timestamps, identities, ordering | Key/time/identity semantics |
| [modules/config](modules/config.md) | `config.toml`, `state.json`, defaults, predefined boards, atomic writes | Settings, persistence, startup |
| [modules/support](modules/support.md) | TSV/XML parser, `HoverRich`, `Visible`, selection, composer input, theme, notify, profiler | Cross-cutting helpers |

## Operations

| Page | Summary | Read when |
|---|---|---|
| [development](development.md) | Build/test/check/install, CI, flags, profiling, change recipes | Building, verifying, packaging |
| [log](log.md) | Chronological ingest/lint record, parseable headings | Checking recency of a claim |

## Source map

| Concern | Primary files and symbols |
|---|---|
| Startup, window, emoji font | `src/main.rs` (`main`, `parse_args`, `EMOJI_FONT`) |
| App state and update | `src/app.rs` (`App`, `Message`, `subscription`), `src/app/update.rs` |
| Source lifecycle, ingest, history | `src/app/sources.rs` (`ingest`, `prune_posts`, `baseline_history`, `refresh_tasks`) |
| Composer edits and totoz autocomplete | `src/app/composer.rs`, `src/composer_input.rs` |
| Posting | `src/app/posting.rs`, `src/net.rs` (`post_gb2c`, `post_board`) |
| Notifications | `src/app/notifications.rs`, `src/notify.rs` |
| Settings | `src/app/settings.rs`, `src/ui.rs::settings_view`, `src/config.rs` |
| Hover/preview caches | `src/app/previews.rs`, `src/app.rs` (`hovered_*`, `preview_epoch`) |
| Widget tree | `src/ui.rs` (`view`, `main_view`, `post_card_body`, `composer`) |
| Rich text, links, selection | `src/hover_text.rs` (`HoverRich`), `src/selection.rs`, `src/visible.rs` |
| HTTP/SSE/OAuth | `src/net.rs` (`fetch_server_info`, `poll_once`, `sse_stream`, `exchange_linuxfr_code`) |
| Board parsing | `src/tsv.rs` (`parse_backend`, `parse_tsv`, `parse_xml`) |
| Conversation analysis | `src/conversation.rs` (`analyze`, `resolve_reference`, `Analysis`) |
| Message parsing | `src/message.rs` (`parse_with_identities`, `Token`, `match_norloge`) |
| Keys/time/identity | `src/model.rs` (`PostKey`, `TribuneKey`, `PostTime`, `compare_posts`) |
| Theme | `src/theme.rs` (`theme`, palette constants) |
| Profiling | `src/profile.rs` (`ROINROIN_PROFILE`, `record_update`) |

## Quick answers

- **Where do posts live?** In memory only: `App::posts: BTreeMap<PostKey, Post>`;
  persistence is just last-read markers and known tribunes. See
  [modules/app](modules/app.md), [modules/config](modules/config.md).
- **Why does one tribune appear twice?** gb2c and direct-board sources are
  distinct `SourceId`s by design. See [modules/model](modules/model.md).
- **How are replies found?** `conversation::analyze` parses norloges and
  resolves them per tribune. See [modules/conversation](modules/conversation.md).
- **Why batch SSE posts?** To avoid rebuilding the widget tree per replayed
  post; `pending_sse` + 100 ms flush. See [modules/app](modules/app.md),
  [modules/net](modules/net.md).
- **How do I run the checks?** `make check` (fmt + clippy `-D warnings`) and
  `cargo test`. See [development](development.md).

## Wiki status

- Covers the full `src/` tree (23 files, ~13.2k lines) and the release history
  through v0.6.0.
- Known open question: window size is restored from `state.json` but never
  written back; recorded in [invariants](invariants.md#latent-risks).
- Maintained per [AGENTS.md](../AGENTS.md).
