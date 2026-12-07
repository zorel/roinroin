---
title: Support modules
tags: [module]
sources: [src/tsv.rs, src/hover_text.rs, src/visible.rs, src/selection.rs, src/composer_input.rs, src/theme.rs, src/notify.rs, src/profile.rs, src/main.rs]
updated: 2026-11-28
---

# Support modules

Cross-cutting helpers that do not fit a single feature. Keep this page for
their contracts and gotchas; feature behavior lives in the module pages.

## `tsv` — tolerant board parser

`parse_backend(bytes, tribune)` detects XML (`<?xml` or `<board` after BOM and
leading whitespace) vs TSV; both produce `Vec<Post>` sorted ascending by id.

Bounds: 2 000 posts returned, 20 000 lines examined, 512 KiB per line, time 40
chars, info 2 048, login 512, message 65 536 chars. `sanitize` maps
tab/newline/CR to spaces, drops other control chars, and truncates by chars
(not bytes).

TSV: exactly five columns `id,time,info,login,message`; extra columns ignored;
id parsed as `i64`, absolute value, must be > 0; malformed rows skipped; empty
message/login/info → skip. XML: namespace-stripped local names, `<post
id=".." time="..">` with `<info>`, `<login>`, `<message>` children; attributes
and text/CDATA/entities decoded; malformed XML stops parsing and returns what
was read.

`finish_posts` reverses, sorts by id, keeps the **last** duplicate row (later
data wins), then keeps the newest 2 000.

## `hover_text` — rich text with interaction and selection

Fork of `iced_widget::text::rich` (MIT). Adds per-span click, right-click and
hover callbacks, and optional mouse selection with clipboard extraction.
`HoverRich` is used for every selectable identity/message span; ordinary
labels use `text`/`emoji_rich`. Selection positions are
`TextPosition { order, line, index }` in logical-line/byte form, independent of
font shaping and scroll offset. `selection_from_state` is consumed by
`CollectSelection` in `app.rs`.

Design constraints:

- Selection layout is built lazily (`OnceCell`) so normal rendering pays
  nothing until the pointer touches text.
- Link hover must use the callback, not a global pointer tracker.
- The widget stores spans as `'static` clones in its state for diffing.

## `visible` — viewport reporting

`Visible::new(content, key, on_show, on_hide)` wraps a widget and reports when
it enters/leaves the viewport during `update`/draw. State starts **off-screen**
(so only actually visible posts notify) and remembers the `key`; if the key
changes because the widget tree reused the state for another post, visibility
is reset and reported again. Used to decide whether a hovered norloge needs the
floating off-screen preview.

## `selection` — selection types

`TextPosition` = `{ order: u64, line: usize, index: usize }`; `TextSelection` =
`{ anchor, focus, dragging }` with `ordered()` normalizing drag direction.
`order` is the document order assigned by the timeline (`post_index*2` for
identity, `*2+1` for message).

## `composer_input` — caret-aware text input

Wraps `text_input` because iced emits values but not caret position. It:

- passes the real value separately, because `text_input::State::text()` falls
  back to the placeholder when empty (which made the caret look like it sat at
  the end of the hint);
- reports `(caret, selection)` to the app on changes;
- forwards raw keyboard events to `Message::Keyboard` so app shortcuts still
  work while the field is focused.

## `theme` — palette and styles

Constants: `ACCENT`, `ACCENT_DARK`, `CLOCK`, `NAME`, `MUTED`, `DANGER`,
`SUCCESS`, `OWN_POST`, `LINK`, `TOTOZ`, `BIGORNO`, `CONVERSATION[8]`.
`theme(mode)` builds the iced theme; helper functions style the app background,
sidebar, panels, post rows (normal/selected/hovered/hidden/alternating), badges,
buttons, text inputs and scrollbars. The settings screen previews the draft
theme.

## `notify` — desktop notifications

`send(summary, body, critical)` through `notify-rust` (D-Bus, no C libdbus):

- summary/body flattened to one line and truncated to 120/360 chars;
- icon resolved from XDG data dirs, then `$HOME/.local/share`, then
  `/usr/share`, falling back to the app name;
- category `im`; timeout 10 s critical / 6 s normal; urgency critical/normal;
- returns `Result<(), String>`; the app ignores the result (`Message::Noop`).

## `profile` — opt-in timing

Enabled by `--profile` or `ROINROIN_PROFILE=1` (env is read once via
`OnceLock`). Every 5 s prints update/view/analysis counts and average costs to
stderr; individual operations over 40 ms (update/analysis) or 20 ms (view) are
logged, capped at 8 slow logs. `record_*` are no-ops when disabled.
`Message::label()` exists to keep labels allocation-free.

## `main` — wiring and flags

`iced::application(App::new, App::update, ui::view)` with a 1180×820 window
(no test harness), title/theme/subscription callbacks, and the bundled
`assets/TwemojiMozilla.ttf` font. `parse_args` maps CLI flags to environment
variables (`--gb2c/--url`, `--nickname/--info`, `--no-notifications`,
`--debug-http`, `--profile`); unknown flags exit 2. `--help`/`--version` print
and exit before iced starts. The window icon is generated at runtime (64×64
duck-ish gradient) to avoid a binary asset.

Emoji font note: recent distros ship `Noto Color Emoji` as COLRv1, which
iced's rasterizer cannot draw; the embedded Twemoji Mozilla is COLRv0. Keep
`emoji_font()` usage limited to actual emoji segments.
