---
title: UI and widget tree
tags: [module]
sources: [src/ui.rs, src/hover_text.rs, src/visible.rs, src/composer_input.rs, src/theme.rs, src/selection.rs]
updated: 2026-12-03
---

# `ui` — rendering, layout, input surfaces

`src/ui.rs` builds the widget tree and never mutates `App`; every interaction
is a `Message`. Four screens (`Main`, `Settings`, `Totoz`, `Emoji`) and three
main-screen overlays (post preview, totoz hover, link preview) share one root.

## Root structure

`view_inner` switches on `app.screen`, wraps the content in
`colors::app_background`, then always stacks the three overlay slots:

```rust
stack![base, preview, totoz, link]
```

The slots are present even when empty (`Space`). Adding/removing them used to
change the widget-tree root and reset the timeline scroll position. Keep the
shape stable.

## Main screen

`main_view`:

```
row![ sidebar(fixed width) | 6px draggable divider | content_view(Fill) ]
```

When conversation panes are open, a second divider + right column is appended.
Width logic (`conversation_panel_width`): the right column is
`clamp(360 + 240*(n-1), 220, workspace - 300)` — minimum 220 for the column,
at least 300 px left for the timeline. Panes share the column equally.

`content_view` is the timeline scrollable (`posts_scroll_id`, reports
`Scrolled`) plus the composer. Empty states: `welcome_view` when no tribune,
"Rien à afficher" when the active tribune has no visible posts.

## Sidebar

Groups: `gb2c · <server label>` per server, then `boards directs`. Each group
header can show a status dot. Each tribune button shows:

- unread count badge (if > 0),
- 📢 if any unread bigorno,
- ↩ if any unread reply,
- for direct boards, the board status dot.

Colors: connected = green, working/connecting = blue/accent, error = red
(`status_icon`). Width is draggable from 160 px up to `window_width - 360`
(minimum 240); persisted in `state.json` (written on Tick/unfocus/close).

## Post cards

`post_card` wraps `post_card_body` in the custom `visible::Visible` widget,
which reports `PostShown`/`PostHidden` when the card crosses the viewport.
The visible set is used to decide whether a referenced post needs a floating
preview.

Fixed inline layout (all in `ui.rs`):

| Constant | Value | Purpose |
|---|---|---|
| `POST_FONT_SIZE` | 14 | clock/identity/message share one size |
| `CLOCK_WIDTH` | 78 | `HH:MM:SS` column |
| `STATUS_WIDTH` | 18 | glyph column |
| `IDENTITY_WIDTH` | 120 | identity column, text truncated to 16 graphemes |

Columns: conversation color rail (3 px), clock, status glyph, identity, message.
The identity stays aligned whether the name is short or long, so messages start
at a stable x. Identity spans link to `LinkAction::Info(info, key)`; the message
is built from `ParsedMessage` tokens via `message_spans`.

Status glyph priority: hidden → 🚫, mine → ★, reply → ↩, bigorno → 📢, duck → 🦆.

Text selection order: identity is `index*2`, message is `index*2+1`. This
ordering is what lets `CollectSelection` join identity+message with a space and
different posts with a newline.

Interactions:

- Hovering the clock (`on_enter`/`on_exit`, not `on_move`) sets
  `hovered_post`, highlighting the post and all norloges that reference it.
- Clicking the card quotes the post **only if the clock is hovered**
  (`PostClicked` checks `hovered_post`). Clicking elsewhere does not select.
- `Shift+right-click` opens the post's whole conversation pane.
- A click clears the text selection via a raw-event subscription (see
  [modules/app](app.md)).

## Rich text (`hover_text.rs`)

`HoverRich` is a fork of `iced_widget::text::rich` (MIT) adding:

- per-span click, right-click and **hover** callbacks (`on_link_click`,
  `on_link_right_click`, `on_link_hover`),
- optional mouse text selection with a lazily built cosmic-text layout that
  maps pixels to `TextPosition { order, line, index }`,
- `selection_from_state` used by the clipboard operation.

`LinkAction` is the span payload:

| Variant | Effect |
|---|---|
| `Url(String)` | open externally; right-click copies the URL |
| `Jump(PostKey)` | select/scroll to a post |
| `Spoiler(PostKey, usize)` | toggle reveal in `App::reveal` |
| `Totoz(String)` | open the totoz screen with that query |
| `Info(String, PostKey)` | insert `<info><` into the composer |
| `Unresolved(String)` | status message "norloge introuvable" |

`selection_from_state` and `CollectSelection` (in `app.rs`) concatenate all
selected paragraphs in document order.

`draw` wraps every highlight, selection quad and the paragraph itself in
`renderer.with_layer(layout.bounds(), …)`. Cosmic-text stacks combining marks
with an increasing `y_offset`; without the layer a post carrying hundreds of
them (a "zalgo" message) paints glyphs far outside its line box and over the
rest of the timeline. The layer confines that ink to the paragraph's own
bounds, so the stack is clipped instead of smearing. Keep the clip when
refactoring `HoverRich::draw`.

## Composer

`composer` builds: toolbar (🔍 totoz, ⚙ settings), a suggestion slot, then
`ComposerInput(text_input) + « Envoyer »`.

`ComposerInput` exists because iced's `text_input` emits values but not the
caret. It forwards `ComposerCursor(caret, selection)` and raw keyboard events
(`Message::Keyboard`) so app-level shortcuts still work. It also avoids
`text_input::State::text()`'s placeholder fallback when empty.

The suggestion slot is always present (`Space` of shrink height when empty)
because inserting a child above the input would change the column's child
positions and reset the input state (caret/focus). Do not "optimize" it away.

## Overlays

| Overlay | Positioning | Hide behavior |
|---|---|---|
| Post preview (`post_preview_overlay`) | floats at top of the content column, max width 760, max height window−16 | hidden after 700 ms unless pointer enters; `preview_epoch` cancels stale timers |
| TotoZ hover (`totoz_hover_overlay`) | image at native size, 5 px above the anchor, clamped to window; falls below if no room | disappears with hover state |
| Link preview (`link_preview_overlay`) | 5 px above the link text, clamped | disappears with hover state |

The post preview renders the same `post_card_body` in `CardMode::PREVIEW`
(non-interactive, no selection). Conversation panes use
`conversation_post_card`, a two-line compact layout for narrow columns.

## Screens

- **Settings** (`settings_view`): draft-based; sections for gb2c servers,
  visible gb2c tribunes, boards (predefined + custom), identity/bàk/plop, theme,
  notifications, LinuxFR. Apply validates and saves; the theme preview uses the
  draft while on this screen.
- **TotoZ** (`totoz_view`): search field, grid of images with names; picking
  returns to main, inserts `[:name] ` at the caret.
- **Emoji** (`emoji_view`): search over gb2c or the builtin list; picking
  inserts at the caret.

## Theme (`theme.rs`)

Palette constants for `ACCENT`, `CLOCK`, `NAME`, `MUTED`, `DANGER`, `SUCCESS`,
`OWN_POST`, `LINK`, `TOTOZ`, `BIGORNO`, and 8 conversation colors. `theme(mode)`
maps `Dark`/`Light`/`System` to an iced theme; helper styles exist for
background, sidebar, panel, card, selected card, post rows, badges and
primary/secondary/ghost buttons.

## Gotchas

- Do **not** attach `on_move` to a whole post card: it produced a message per
  pointer movement and rebuilt the timeline. Use enter/exit.
- Do **not** change the number/position of children in a column that contains
  the composer; iced reconciles widget state by position.
- Overlay slots stay in the stack for the same reason (scroll preservation).
- `Visible` state is keyed by `PostKey`; if the key changes, it reports
  visibility again (widget state can be reused for a different post).
- Emoji text needs the bundled `emoji_font()` for emoji segments; ordinary text
  must not use it.
