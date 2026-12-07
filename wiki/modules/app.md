---
title: App state and update loop
tags: [module]
sources: [src/app.rs, src/app/update.rs, src/app/sources.rs, src/app/composer.rs, src/app/posting.rs, src/app/previews.rs, src/app/settings.rs, src/app/notifications.rs]
updated: 2026-11-28
---

# `app` — state, messages, scheduling

`src/app.rs` is the state root; `src/app/update.rs` handles every message;
the other `src/app/*.rs` files are focused behavior slices of the same `impl
App`. There is no reducer framework beyond iced's `update(&mut self, Message)
-> Task<Message>`.

## `App` fields, grouped

| Group | Fields |
|---|---|
| Config/persistence | `config: Config`, `persisted: PersistedState`, `state_dirty`, `draft_dirty` |
| Sources | `servers: BTreeMap<url, ServerState>`, `boards: BTreeMap<name, BoardState>`, `sse_epoch`, `linuxfr_*` |
| Data | `posts: BTreeMap<PostKey, Post>`, `analysis: Analysis`, `analysis_dirty`, `seen`, `pending_notifications` |
| Feed scheduling | `pending_sse`, `sse_flush_scheduled`, `scroll_to_bottom`, `scroll_offset` |
| Navigation | `screen: Screen`, `active`, `selected`, `conversations: Vec<ConversationPane>`, `conversations_dirty` |
| Read state | `persisted.last_read`, `pre_existing_tribunes`, `focused`, `shift_held` |
| Composer | `composer`, `composer_caret`, `composer_selection`, `totoz_suggest`, `sending`, `pending_post` |
| Hover/overlays | `hovered_post`, `hovered_link_post`, `hovered_info`, `hovered_totoz`, `hovered_link_preview`, `hovered_preview`, `preview_hovered`, `preview_epoch`, `visible_posts`, `reveal` |
| Caches | `link_previews`, `link_image_order`, `link_title_order`, `totoz.images`, `plop_parsed`, `plop_cache` |
| UI plumbing | `screen`, `window_size`, `sidebar_width`, `sidebar_dragging`, `window_id`, widget `Id`s, `status`, `error`, `now` |

Default history cap is `HISTORY_LIMIT = 2000`; `prune_posts` clamps the
configured value to 100..=10_000 and drops the oldest posts per tribune.

## `Message` families

`Message` is flat; `Message::label()` returns a static string for the profiler.

- **Lifecycle/input**: `Tick`, `WindowEvent`, `Keyboard`, `ModifiersChanged`,
  `Scrolled`, `CursorMoved`, `SidebarDragStart/End`.
- **Sources**: `ServerInfo`, `BoardPosts`, `Sse`, `RefreshAll`, `PollBoards`,
  `FlushSse`.
- **Posts/navigation**: `SelectTribune`, `PostClicked`, `PostRightClicked`,
  `JumpTo`, `MarkAllRead`, `HoverPost`, `HoverExit`, `PostShown/PostHidden`.
- **Selection**: `TextSelectionStart/Update/End/Clear`, `CopyTextSelection`,
  `CopySelection`, `ClearSelection`.
- **Composer**: `Composer`, `ComposerCursor`, `ComposerSubmit`, `Insert`,
  `Send`, `Posted`, `TotozSuggest*`, `TotozPicked`, `Totoz*`, `Emoji*`.
- **UI/overlays**: `OpenSettings`, `OpenTotoz`, `OpenEmoji`, `CloseScreen`,
  `Settings`, `Spoiler`, `LinkClicked`, `LinkRightClicked`, `OpenUrl`,
  `HoverLink`, `PreviewEnter/Exit`, `HidePreview`, `LinkFetched`,
  `TotozHoverImage`, `TotozFrameTick`.
- **LinuxFR**: `LinuxfrAuthorized`, `LinuxfrRefreshed`, `RefreshLinuxfr`.
- `Info`, `Error`, `Noop`.

## Update order (important)

At the end of `update_message`:

1. `ensure_analysis()` — rebuild when `analysis_dirty`.
2. `refresh_conversations()` — panes follow/merge after analysis.
3. `dispatch_notifications()`.
4. `mark_active_read()` if focused.

Notifications run before the read marker advances. Several arms return early
(`ServerInfo`/`BoardPosts`/`Sse` when the source is no longer configured) and
skip steps 1–4; they have no new posts, but do not copy the pattern blindly.

`RefreshAll` (Ctrl+R / F5) increments `sse_epoch` *and* refreshes server info +
boards. The epoch is part of `SseConfig`, so the subscription is rebuilt with a
fresh connection.

## Subscriptions

`App::subscription` rebuilds a batch each update:

- 1 s `Tick`.
- 30 s `PollBoards` (all selected direct boards).
- window events; `keyboard::listen().filter_map(keyboard_shortcut)` which turns
  only `KeyPressed`/`ModifiersChanged` into messages.
- While dragging the sidebar: raw cursor moves + left-button release.
- While a text selection exists (main screen): raw Ctrl+C and Escape, because
  the composer's text input can consume Ctrl+C. After the drag ends, a raw
  left-button press clears the selection (clicks outside the timeline
  included).
- While the totoz autocomplete has a query: raw Escape, because the text input
  consumes Escape to blur.
- One `Subscription::run_with(SseConfig, build_sse)` per **enabled** server.
  The filter is the server's known tribunes minus `hidden_tribunes`.
- 80 ms `TotozFrameTick` only while an animated totoz is hovered.

## Startup (`App::new`)

1. Load config (with env overrides) and `state.json`; keep warnings for an
   `Info` message.
2. Compute `pre_existing_tribunes` from persisted `last_read` keys — these
   keep their unread posts across restarts.
3. Initialize `App` with the persisted draft and sidebar width (default 250,
   minimum 160).
4. `sync_sources()` creates server/board state entries from config.
5. Restore active tribune if still present; `ensure_analysis()`; otherwise pick
   the first tribune.
6. `refresh_tasks()` fetches server info + boards; focus the composer if a
   tribune exists.
7. Restore window size if ≥640×420 (via a window task).

## `Tick` duties

- Update `now` in Europe/Paris.
- Save `config.toml` when the draft is dirty; save `state.json` when
  `state_dirty`.
- Mark the active tribune read while focused.
- Prune `seen` when it exceeds 20 000 keys (retain keys still in `posts`).
- Hourly bell (`hourly_bell`, once per hour, seconds < 2).
- Refresh an expired LinuxFR token (retry every 300 s on failure).

Draft and state are also saved on window unfocus and close, plus settings apply.

## Ingest pipeline (`app/sources.rs`)

`ingest(source, posts, label)`:

- Skips `post.id <= 0` and empty tribune names.
- Sets `source_label` (display label only; **not** part of the key).
- On a new key: push to `pending_notifications`, collect link URLs.
- On an existing key with an identical `Post`: skip entirely (no analysis
  invalidation). This is the second dedupe layer after the SSE id filter.
- Otherwise insert/replace and set `analysis_dirty`.
- New link URLs get a `LinkPreview::Loading` cache entry and a fetch task.

`baseline_history` advances `last_read` to the max id of posts older than 180 s
in **newly discovered** tribunes only; pre-existing tribunes keep unread posts.
`prune_posts` then enforces the history cap.

`refresh_tasks` fan-outs `/gb2c/list` per enabled server and one `board_task`
per selected board. `board_task` refuses to enqueue if a fetch is already in
flight. `poll_boards` is the 30 s tick path.

## Read markers and badges

- `last_read` is per `TribuneKey::key()`.
- `mark_read` writes the analysis `max_id` when larger.
- `badges` counts posts with `id > last_read`, excluding my own posts and (in
  `Hide` mode) hidden posts; returns `(unread, has_bigorno, has_reply)`.
- Window title shows total unread across visible tribunes.

## Composer behavior (`app/composer.rs`)

- Caret is a **grapheme index**; all edits convert graphemes to byte offsets.
- `insert_composer` replaces the selection or inserts at the caret, then places
  the caret after the insertion.
- `insert_formatting` wraps the selection, or inserts `open+close` and places
  the caret between them.
- `insert_moment` inserts `====> <b>Moment </b> <====` (selection appended
  after "Moment ").
- `Composer` input runs `auto_close_formatting_tag`: typing a valid opening tag
  (`b`, `i`, `u`, `s`, `tt`, `code`, `spoiler`, plus synonyms) appends its
  closing tag and leaves the caret between them; case is preserved.
- TotoZ autocomplete triggers on the last unfinished `[:` token (no `]`, no
  newline) once it has ≥2 chars, debounces 150 ms, ranks prefix matches first,
  caps at 8, and reuses `TotozState::images`. `Enter`/`Tab` accept, arrows
  move, Escape dismisses without leaving the field.
- Switching tribune rewrites `@old` suffixes in the draft to `@new`.

## Posting (`app/posting.rs`)

- Trims the draft; empty → no-op; > 65 536 chars → error.
- One send at a time (`sending`).
- Clears the draft **before** sending, saves `last_posted` for a future
  duplicate check (currently unused beyond storage), remembers `pending_post`.
- gb2c `dlfp` sends the LinuxFR bearer token; direct boards with
  `BoardAuth::Oauth2` require one.
- Success: status, clear error, `PollBoards`. Failure: keep `pending_post` and
  restore it only if the composer is still empty.

## Notifications (`app/notifications.rs`)

Processes `pending_notifications` once per update:

- Skip already-`seen`, missing, mine, hidden, disallowed by config, already
  read (`id <= last_read`), and older than 180 s (replayed history).
- Bigorno summary is `📢 bigorno de <identity> sur <tribune>`; reply summary is
  `↩ <identity> te répond sur <tribune>`; other posts use
  `<tribune> · <identity>`.
- Body is the parsed plain text.
- `critical` + bigorno/reply → critical urgency; if unfocused, also
  `request_user_attention`.

`notification_allowed`: disabled → no; `only_unfocused` blocks non-bigorno
posts while focused (bigornos always pass); then `all_posts || (bigorno &&
is_bigorno) || (replies && is_reply)`.

## Previews (`app/previews.rs`)

- Hovering a link/norloge reports an anchor in scrollable-content space; the
  app subtracts `scroll_offset` to get window coordinates.
- Off-screen norloge targets open `hovered_preview`; hide is delayed 700 ms and
  cancelled by `PreviewEnter` (pointer moved onto the preview). `preview_epoch`
  invalidates stale hide tasks.
- Link preview cache keeps the last 20 titles and 20 images separately; errors
  and loading entries stay cached (so a failed link keeps showing its red
  cross) but do not count toward the LRU.
- TotoZ hover animation uses per-frame delays from the decoded GIF/WebP (or
  80 ms), driven by `TotozFrameTick`.

## Conversation panes

- Opened by `Shift+right-click` on a post (`open_conversation`).
- A pane stores `anchor`, `follow` (auto-scroll only when at bottom), `last`
  (latest visible post) and a scroll id.
- `refresh_conversations` drops panes whose anchor disappeared, merges panes
  that now belong to the same tree, and snaps to the end when new posts arrive
  and `follow` is true.

## Settings (`app/settings.rs`)

Settings are edited in a draft (`SettingsDraft`) and applied atomically:

1. Clone config, overwrite fields from the draft, normalize URLs/names.
2. Optional pasted LinuxFR token/URL/base64 blob → `LinuxfrSession`.
3. Reject if no gb2c server and no selected board.
4. `validate_for_save`, `save_config`, swap `self.config`, resync sources,
   retain posts from still-configured sources, mark analysis dirty, return to
   main and refresh.

## Keyboard map (see also README)

`Enter`/`Ctrl+Enter`/`Alt+Enter` send (Enter via text-input submit);
`Escape` clears selection or closes a screen; `F5`/`Ctrl+R` refresh;
`Ctrl+Tab`/`Ctrl+Shift+Tab` cycle tribunes; `Ctrl+1..9` jump; `Ctrl+,`
settings; `Ctrl+M` mark all read; `Ctrl+T`/`Ctrl+E` totoz/emoji;
`Alt+B/I/U/S/T/C/P` formatting; `Alt+A` BLAM; `Alt+M` Moment.
