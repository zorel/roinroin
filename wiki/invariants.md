---
title: Invariants, gotchas, risks
tags: [invariants]
sources: [src/app/update.rs, src/app/sources.rs, src/net.rs, src/conversation.rs, src/ui.rs, src/config.rs]
updated: 2026-11-28
---

# Invariants, gotchas, risks

Rules that must survive refactors, and issues noticed while compiling this
wiki. If a change violates one, the wiki must be updated too.

## Hard invariants

1. **Keys carry the source.** `PostKey` = source + tribune + post id. The same
   tribune over gb2c and direct is two entries by design. Never key posts by
   tribune name alone.
   *Symptom:* posts merge across sources, read markers jump.
2. **`analysis_dirty` only on real change.** `ingest` skips identical posts and
   does not invalidate analysis. SSE replays and 30 s board polling depend on
   this.
   *Symptom:* CPU spikes / scroll jitter on every poll.
3. **Batch SSE bursts.** `pending_sse` + `FlushSse` (100 ms) collapses a replay
   into one ingest; `sse_stream` also groups posts per network chunk and drops
   ids ≤ last delivered.
   *Symptom:* widget tree rebuilt hundreds of times on reconnect.
4. **Notifications before read-marker advancement.** The end of
   `update_message` dispatches notifications before `mark_active_read`.
   *Symptom:* posts in the focused tribune silently lose bigorno/reply
   notifications.
5. **The bàk is a display filter, not a data filter.** Hidden posts remain in
   `posts`/`analysis`; `blocked_mode` decides row visibility and
   `parsed_display` returns `None` for hidden posts (so gray mode shows only
   `[message masqué]`).
   *Symptom:* unblocking loses history, or hidden text leaks through links.
6. **Selection order is positional.** Identity = `index*2`, message =
   `index*2+1`, in timeline order; `CollectSelection` uses that to join with a
   space vs newline. Changing order breaks copy.
7. **Widget-tree shape must be stable.** Overlay slots stay mounted; the
   composer suggestion slot is never removed; do not insert/remove children
   above the text input or overlays.
   *Symptom:* scroll position or composer caret/focus resets.
8. **No per-pointer-move messages.** Use `on_enter`/`on_exit` for hover targets
   that highlight the timeline.
   *Symptom:* full timeline rebuild on every mouse move.
9. **All remote input is untrusted and bounded.** Transport caps, TSV/XML field
   caps, lossy UTF-8, control-character stripping, no HTML rendering, link
   fetch caps. New endpoints must add explicit timeouts and size limits.
10. **Time is Europe/Paris wall time.** `PostTime`, `quote_clock`, `App::now`
    all use Paris; do not introduce system-local time.
11. **Config secrets are 0600 and never logged.** `config.toml` holds LinuxFR
    client secret, access and refresh tokens. `--debug-http` prints headers
    only, never bodies.
12. **History cap is per tribune.** `prune_posts` drops the oldest ids above
    `history_limit` (clamped 100..=10 000); `baseline_history` advances read
    markers only for newly discovered tribunes and only for posts >180 s old.
13. **A short clock is a reply only to my own earlier post.** `HH:mm` is too
    ambiguous for general edges; this exception powers reply badges and
    notifications.
14. **Pre-existing tribunes keep unread posts across restarts.** The
    `pre_existing_tribunes` set is captured from persisted `last_read` before
    baselining.

## Latent risks

Open issues verified from the snapshot, not fixed here:

- **Window size is never saved.** `PersistedState::window_width/height` are
  read in `App::new` and restored, but no code writes them. The README says the
  window size is persisted. `rg 'window_width|window_height' src` finds only
  the reads in `App::new`.
- **Early returns skip post-update work.** Unconfigured `ServerInfo` /
  `BoardPosts` / `Sse` arms return `Task::batch(tasks)` before
  `ensure_analysis`/notifications/read-marking. Safe today because they add no
  posts; fragile if extended.
- **`analyze` ignores `now`** (`let _ = now;`); `stats` is test-only. Any new
  time-dependent classification must actually use it and update callers.
- **`language` is stored but unused.** `Language::English` exists; the UI is
  hard-coded French.
- **`last_posted` is stored but not used** for duplicate detection.
- **Post equality includes `source_label`.** Ingest compares full `Post`s under
  the same key, where the label is stable, so replays dedupe. Do not start
  varying `source_label` per event.
- **Gray-mode hidden bigornos still count as bigorno badges.** `badges` only
  skips hidden posts in `Hide` mode; decide whether that is desired when
  touching bàk logic.
- **`expand_anchors` replaces `<a href="http…">label</a>` with the raw URL**,
  discarding the label. Relative/unknown-href anchors stay as literal tags.
- **TotoZ insertion always targets the last `[:`** in the draft
  (`pick_totoz_suggestion_named`), which is safe only because suggestions are
  only offered for a trailing unfinished token.
- **`App::focused` starts `true`** before any window event. If the window opens
  unfocused and a post arrives immediately, `only_unfocused` may suppress a
  notification until the focus state is observed.
- **No CI for tests/lints.** Release workflow builds only; `make check` and
  `cargo test` are local discipline.
- **Fixed pixel widths** (`CLOCK_WIDTH=78`, `IDENTITY_WIDTH=120`, font 14)
  assume the default font; theme/font changes need layout re-checking.

## Review checklist for a diff

- [ ] New/changed `Message` has a profiler label and an update arm.
- [ ] Source/board/tribune keys still distinguish gb2c vs direct.
- [ ] Identical posts cannot set `analysis_dirty`.
- [ ] Any new HTTP call has timeout + size bound + error string.
- [ ] Notifications still run before read markers advance.
- [ ] UI changes preserve widget-tree child positions around the composer and
      overlays; no `on_move` on the timeline.
- [ ] New config field appears in `Default`, `roinroin.example.toml`,
      `SettingsDraft`, `apply_settings` and the README.
- [ ] `make check` and the relevant `cargo test` slice pass.
- [ ] Wiki page + `log.md` entry updated.
