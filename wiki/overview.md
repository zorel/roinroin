---
title: Overview
tags: [overview]
sources: [README.md, Cargo.toml, CHANGELOG.md, src/main.rs]
updated: 2026-12-07
---

# Overview

`roinroin` is a native Linux client for **tribunes** (French-style text boards,
"bouchots"). It is written in Rust with `iced` 0.14 and speaks two source types
at once:

- **gb2c** servers — HTTP API plus a long-lived SSE stream at `/gb2c/poll`;
- **direct bouchot boards** — TSV or XML backend plus a form POST, with no
  intermediary server, including LinuxFR with OAuth2.

A tribune reachable through both paths appears as **two separate entries**,
each with its own connection state, posts and unread counters. That is
intentional (see [modules/model](modules/model.md)).

Current snapshot: **v0.6.0** (2026-12-07). Bigorno/reply notifications use
normal urgency by default (`notifications.critical` opts into critical
urgency). Releases are built by GitHub Actions for `x86_64` and `aarch64`
Linux (`v*` tags).

## Shape of the app

| Aspect | Choice |
|---|---|
| Language / UI toolkit | Rust 1.88+, `iced` 0.14 (Elm architecture) |
| Rendering | `wgpu` when available, `tiny-skia` software fallback; X11/Wayland |
| Networking | `tokio` + `reqwest` with rustls; SSE over `bytes_stream` |
| Persistence | One TOML config + one JSON state file, no database |
| Web content | No WebView, no JavaScript; HTML is never rendered, only link titles are scraped |
| UI language | French only for now (`Language` enum anticipates English) |
| Emoji | Twemoji Mozilla (COLRv0) embedded in the binary; COLRv1 fonts cannot be rasterized by iced's text stack |
| Notifications | freedesktop.org via D-Bus (`notify-rust`) |

## Feature map

| Area | Behavior | Read |
|---|---|---|
| Sources | Multiple gb2c servers + direct boards simultaneously; 30 s polling per board; SSE with reconnect/backoff/idle watch; duplicate-post filtering | [modules/net](modules/net.md) |
| Reading | Norloge resolution, reply graph, thread colors, unread/bigorno/reply badges, blocked-identity filtering (`gray`/`hide`), plop substitution | [modules/conversation](modules/conversation.md) |
| Rendering | BML tags, spoilers, links, totoz pills, bigornos, ducks, fixed columns, conversation trees in right-hand panes | [modules/message](modules/message.md), [modules/ui](modules/ui.md) |
| Hover | Hovering a clock highlights the post and its referrers; hovering a norloge highlights its target and floats an off-screen preview; link title/image popups; totoz animation popup | [modules/ui](modules/ui.md) |
| Selection | Mouse text selection across posts, `Ctrl+C`, link copied as URL | [modules/support](modules/support.md) |
| Writing | One-line composer with persistent draft, `Alt+…` formatting, auto-closing tags, clock quotes and totoz inserted at the caret, inline totoz autocomplete, send/restore-on-failure | [modules/app](modules/app.md), [modules/ui](modules/ui.md) |
| Linux | `.desktop` + hicolor icon, `make install`, D-Bus notifications with DND-aware urgency, light/dark/system theme | [modules/support](modules/support.md), [development](development.md) |
| LinuxFR | Direct OAuth2 (native redirect, pasted code) or gb2c-mediated token; automatic refresh | [modules/net](modules/net.md) |

## Explicit non-goals / assumed differences

From `README.md` ("Différences assumées"):

- No tray icon and no dockapp mode; integration is window + notifications +
  `.desktop`.
- No sliding window and no "load older" button: every retained post is shown,
  capped by `history_limit` per tribune (default 2000).
- Inline totoz are clickable pills, not auto-loaded images, to avoid fetching
  dozens of images per tribune.
- No database; posts live in memory and disappear on restart. Only read
  markers, known tribunes, active tribune, draft, sidebar width and window
  size are persisted.
- The UI is French; `language` is stored but not yet used for translation.

## Where to start reading code

1. `src/main.rs` — iced application wiring, CLI flags, embedded emoji font.
2. `src/app.rs` — `App` state, `new`, `subscription`.
3. `src/app/update.rs` — every `Message` and the per-message effects.
4. `src/net.rs` — transports; `src/conversation.rs` — the interesting logic;
   `src/ui.rs` — rendering.
