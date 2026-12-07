---
title: Keys, time, identity
tags: [module]
sources: [src/model.rs, src/conversation.rs, src/config.rs]
updated: 2026-11-28
---

# `model` — keys, timestamps, identity

Small but load-bearing types shared by networking, analysis and UI.

## Keys

```rust
enum SourceId { Gb2c(String /* normalized url */), Direct(String /* board name */) }
struct TribuneKey { source: SourceId, name: String }
struct PostKey { tribune: TribuneKey, id: i64 }
```

Serialized forms (`key()`):

| Type | Format | Example |
|---|---|---|
| `SourceId` | `kind:id` | `gb2c:http://localhost:16666`, `direct:devnewton` |
| `TribuneKey` | `kind:id\|name` | `gb2c:http://localhost:16666\|dlfp` |
| `PostKey` | `kind:id\|name\|postid` | `direct:devnewton\|devnewton\|42` |

- `TribuneKey::from_key` parses the persisted form; unknown kind → `None`.
- `TribuneKey::Display` prints just the tribune name.
- **A tribune reachable both via gb2c and directly yields two `TribuneKey`s**
  (`gb2c:url|name` vs `direct:name`). Posts, read markers, hidden-tribune
  entries and status all stay separate. This is intentional.
- `PostKey.id` is the board's post id, unique per tribune (not global).
- `Post::key(source)` attaches the source; the same wire post can therefore
  exist twice under different sources.
- `Post::source_label` is a display label only, set at ingest; it is **not**
  part of the key. Ingest compares full `Post`s within one key, where the label
  is stable, so replayed posts still dedupe. Do not vary the label per event.

## Post payload

`Post { id, time, info, login, message, tribune, source_label }`.

- `identity()` = `login` if non-empty, else `info`.
- `display_identity()` = identity shortened: login truncated to 24 graphemes;
  UA parsed to e.g. `Firefox 127 · Linux`; empty UA → `coward`.
- `trim_identity` truncates by **graphemes** and appends `…`, preserving emoji
  clusters.

## Time

`PostTime::parse(raw)` → `{ raw, naive: Option<NaiveDateTime> }`:

- Primary wire format: 14+ digits `yyyyMMddHHmmss` (bouchot), interpreted as
  **Europe/Paris** wall time.
- If fewer digits, tries loose formats:
  `%Y-%m-%dT%H:%M:%S%.f`, `%Y-%m-%dT%H:%M:%S`, `%Y-%m-%d %H:%M:%S`,
  `%Y/%m/%d %H:%M:%S`, `%d/%m/%Y %H:%M:%S`.
- `clock()` → `HH:MM:SS` (or raw if unparsable); `short_clock()` → `HH:MM`;
  `iso_date()`; `is_today()` uses Paris; `age_seconds()` returns UTC age.

Timezone is fixed to **Europe/Paris**, not the system local timezone
(`chrono_tz::Europe::Paris`). `App::now` is also Paris. Keep this consistency
when adding date logic.

`compare_posts`: chronological by `PostTime::naive`; posts with a parseable
time sort before unparsable ones; two unparsable posts compare equal (callers
add `id` as a tiebreaker).

`quote_clock(post)`: if the post is not from today, `YYYY-MM-DD HH:MM:SS`,
otherwise `HH:MM:SS`.

## Norloge reference types

`NorlogeKind` and `NorlogeRef` live here (grammar in
[modules/message](message.md), resolution in
[modules/conversation](conversation.md)):

```rust
enum NorlogeKind { Id(i64), FullDateTime(NaiveDateTime), DateClock{..}, Clock(NaiveTime), Short(NaiveTime) }
struct NorlogeRef { raw: String, kind: NorlogeKind, target: Option<String>, indice: Option<u8> }
```

## Identity helpers

- `short_browser_user_agent`: recognizes Edge (`Edg`, `EdgiOS`, `EdgA`), Opera
  (`OPR`, `Opera`), Firefox (`Firefox`, `FxiOS`), Chrome (`Chrome`, `CriOS`),
  Safari (`Version/`); appends platform when known (`Android`, `iPadOS`, `iOS`,
  `Windows`, `ChromeOS`, `macOS`, `Linux`). Unknown UA is returned as-is.
- The UI truncates the displayed identity to 16 graphemes in a fixed 120 px
  column; model truncation at 24 is for notifications and other compact text.

## Invariants

- Never build a `PostKey` without both the source and the tribune name; ids
  from different sources collide.
- Do not use `TribuneKey::key()` for display; use `Display`/`name`.
- Times are wall-clock Paris; do not mix `Utc::now()` naive values into
  analysis without converting.
