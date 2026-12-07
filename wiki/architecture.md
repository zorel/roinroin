---
title: Architecture
tags: [architecture]
sources: [src/main.rs, src/app.rs, src/app/update.rs, src/app/sources.rs, src/net.rs, src/conversation.rs, src/ui.rs, src/config.rs]
updated: 2026-11-28
---

# Architecture

## Layers

```mermaid
flowchart LR
  subgraph Remote
    GB[gb2c server<br/>/list /config /post /poll]
    BB[direct bouchot<br/>TSV or XML backend + POST]
    LX[LinuxFR OAuth]
  end

  subgraph Async["Task / Subscription (tokio)"]
    INFO[fetch_server_info]
    POLL[fetch_board every 30 s]
    SSE[sse_stream per server]
    SEND[post_gb2c / post_board]
    AUX[link metadata, totoz, emoji, OAuth]
  end

  subgraph GUI["iced GUI thread"]
    MSG[Message]
    UPD[App::update]
    POSTS[(posts BTreeMap&lt;PostKey, Post&gt;)]
    ANA[Analysis: parsed, graph, filters]
    VIEW[ui::view]
  end

  CFG[(config.toml / state.json)]

  GB --> INFO --> MSG
  GB --> SSE --> MSG
  BB --> POLL --> MSG
  MSG --> UPD --> POSTS
  UPD --> SEND --> GB
  UPD --> AUX
  UPD -->|analysis_dirty| ANA
  POSTS --> ANA
  UPD --> VIEW
  ANA --> VIEW
  UPD <--> CFG
```

`src/main.rs` builds the iced application from `App::new`, `App::update` and
`ui::view`. `App` holds all mutable application state; the network layer is
stateless async functions returning `Result`s, wrapped into `Task`s or
`Subscription`s by the app. No blocking call runs on the GUI thread.

## Module responsibilities

| Module | Responsibility | Key items |
|---|---|---|
| `main.rs` | iced wiring, CLI flags → env vars, runtime window icon, emoji font | `main`, `parse_args` |
| `app.rs` | State root, `Message`, subscriptions, view-facing queries, helpers | `App`, `Message`, `subscription`, `tribunes`, `badges` |
| `app/update.rs` | One arm per `Message`; post-update analysis/notification ordering | `App::update_message` |
| `app/sources.rs` | Ingest, dedupe, pruning, baselining, refresh/poll tasks | `ingest`, `prune_posts`, `baseline_history` |
| `app/{composer,posting,previews,settings,notifications}.rs` | Focused behavior slices of `App` | `insert_composer`, `send_message`, `hover_totoz`, `apply_settings`, `dispatch_notifications` |
| `ui.rs` | Widget tree for four screens and three overlays | `view`, `main_view`, `post_card_body`, `composer`, `settings_view` |
| `hover_text.rs` | Fork of iced rich text with link click/hover and selection | `HoverRich`, `LinkAction` consumers |
| `visible.rs` | Reports when a post widget enters/leaves the viewport | `Visible` |
| `composer_input.rs` | Wraps `text_input` to expose caret/selection | `ComposerInput` |
| `net.rs` | HTTP, SSE state machine, OAuth, bounded reads | `sse_stream`, `poll_once`, `fetch_board`, `post_board` |
| `tsv.rs` | Bounded, tolerant TSV/XML board parsing | `parse_backend` |
| `message.rs` | BML scanner and tokens | `parse_with_identities`, `Token`, `NorlogeRef` |
| `conversation.rs` | Full conversation index rebuild | `analyze`, `resolve_reference`, `Analysis` |
| `model.rs` | Identity keys and time semantics | `SourceId`, `TribuneKey`, `PostKey`, `PostTime` |
| `config.rs` | Config/state load/save, defaults, predefined boards | `Config`, `PersistedState`, `save_config` |
| `theme.rs`, `notify.rs`, `profile.rs`, `selection.rs` | Palette/styles, D-Bus notifications, opt-in profiling, selection types | see [modules/support](modules/support.md) |

## The update loop

`App::update` wraps `update_message` with profiler timing, then runs, in order:

1. `update_message(message)` — mutate state and collect `Task`s.
2. `ensure_analysis()` — if `analysis_dirty`, prune history, baseline new
   tribunes, rebuild `conversation::analyze`, rebuild the plop cache.
3. `refresh_conversations()` — merge/follow open conversation panes.
4. `dispatch_notifications()` — **before** advancing the read marker.
5. `mark_active_read()` when the window is focused.

The notification ordering is deliberate: a post arriving in the active tribune
must be checked for bigorno/reply before `last_read` moves past it. See
`src/app/update.rs` (end of `update_message`).

Some early-return arms (`ServerInfo`, `BoardPosts`, `Sse` for unconfigured
sources) return `Task::batch(tasks)` directly and therefore skip the
post-update block; that is safe only because they do not add posts. Keep this
in mind when adding early returns.

## Data flow

### Receive

- **gb2c**: `net::sse_stream(SseConfig)` is one `Subscription` per enabled
  server. It parses SSE frames and yields `Connected`, `Disconnected`, or
  `Posts(Vec<Post>)` grouped per network chunk. The app buffers posts in
  `pending_sse` and flushes after 100 ms (`Message::FlushSse`) so a replay of
  hundreds of posts triggers one analysis, not hundreds. `ingest` sets
  `analysis_dirty` only when a post is new or changed; byte-identical replays
  are ignored.
- **direct boards**: `Message::PollBoards` every 30 s runs `fetch_board` per
  selected board. The full backend is parsed and ingested; duplicates are
  filtered by id/content as above.
- **server metadata**: `/gb2c/list` and `/gb2c/config` populate the sidebar and
  blocked identities; known tribunes are persisted for the next start.

### Derive

`conversation::analyze` rebuilds the whole `Analysis` from `App::posts`:
parsed messages, norloge resolution, parent/child edges, roots, colors,
blocked propagation, per-tribune chronological order and max ids. It is a
full rebuild, not incremental; batching and `analysis_dirty` are the
performance controls. See [modules/conversation](modules/conversation.md).

### Render

`ui::view` reads `App` and never mutates it. `visible_keys()` returns the
active tribune's posts filtered by the bàk mode. `HoverRich` widgets report
clicks/hovers/selection back as `Message`s; `Visible` wrappers report viewport
visibility so norloge previews know whether the target is on screen.

### Send

`send_message` clears the draft optimistically, posts through `/gb2c/post` or
the board form, and on failure restores `pending_post` only if the composer is
still empty. Success triggers `PollBoards`.

## State ownership

| State | Owner | Persisted? |
|---|---|---|
| Posts, analysis, parsed caches | `App` | No |
| Read markers, known tribunes, active tribune, sidebar width | `PersistedState` | Yes (`state.json`) |
| Config, draft, last posted text, LinuxFR tokens | `Config` | Yes (`config.toml`, mode 0600) |
| Hover/preview caches, visible set, selection | `App` | No |
| Server/board connection status | `App::servers` / `App::boards` | No |
| Network in flight | Tokio tasks / iced subscriptions | No |

Note: window width/height are read from `state.json` at startup but never
written back; see [invariants](invariants.md#latent-risks).

## Failure model

- Every source has an independent status (`Online`, `Working`, `Error`),
  rendered as a colored dot. Errors are user-visible strings, often the last
  one wins in `App::error`.
- SSE: idle for 75 s forces reconnect; a stream healthy for ≥10 s resets the
  backoff; otherwise attempts back off 1, 2, 4, 8, 16, 30 s (attempt capped at
  6). Normal server closes are silent; only errors and immediately-closed
  streams emit `Disconnected`.
- Direct boards: polling continues per board; a failure marks that board only.
- Posting: one send at a time (`sending`); failure keeps the text recoverable.

## Trust boundary

All remote content is untrusted: transport and parser layers enforce size
bounds, lossy UTF-8, control-character stripping, integer overflow checks,
and never render HTML (no WebView). Link metadata and images are fetched with
caps. Config writes go through a temp file + rename with mode 0600, because the
LinuxFR client secret and tokens live there.

## Performance design

- UI rebuild cost dominates; the app avoids `analysis_dirty` for identical
  posts, batches SSE bursts, uses `on_enter`/`on_exit` instead of per-move
  mouse events, and keeps overlay slots in the widget tree so their appearance
  does not reset scroll or input state.
- `--profile` / `ROINROIN_PROFILE=1` prints update/view/analysis rates and
  costs every 5 s and logs slow operations. Thresholds: update 40 ms, view
  20 ms, analysis 40 ms.
