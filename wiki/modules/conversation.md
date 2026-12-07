---
title: Conversation analysis
tags: [module]
sources: [src/conversation.rs, src/message.rs, src/model.rs, src/app/sources.rs]
updated: 2026-11-28
---

# `conversation` — reply graph and filters

`conversation::analyze` is a **full rebuild** over all posts; the app calls it
when `analysis_dirty` is set (new/changed post, filter change, settings change,
source removal). Cost is O(posts + references); batching and content dedupe keep
it from running per replayed post. See [modules/app](app.md).

## Inputs / outputs

```rust
pub fn analyze(
    posts: &BTreeMap<PostKey, Post>,
    blocked: &BTreeSet<String>,   // config.blocked + server-reported blocked identities
    hungry: bool,
    my_identities: &BTreeSet<String>,
    now: NaiveDateTime,           // currently unused inside analyze
) -> Analysis
```

`Analysis` holds:

| Field | Meaning |
|---|---|
| `posts: BTreeMap<PostKey, PostInfo>` | per-post flags and edges |
| `parsed: HashMap<PostKey, ParsedMessage>` | parsed once per rebuild |
| `max_id: BTreeMap<TribuneKey, i64>` | read-marker computation |
| `by_tribune: BTreeMap<TribuneKey, Vec<PostKey>>` | chronological visible order |

`PostInfo`: `hidden`, `is_mine`, `is_bigorno`, `is_reply`, `has_duck`,
`parents`, `children`, `root`, `color`, `refs` (resolved norloges in token
order).

## Build steps

1. **Order per tribune** by `compare_posts` (time, unparsable last) then post
   id; record `max_id`.
2. **Index** posts by `(tribune, id)`, by `(tribune, date, HHMMSS)`, by
   `(tribune, date, HHMM)`, and by tribune name (`@tribune` resolution).
3. **Parse** every message with `parse_with_identities(message, my_identities)`
   (for identity-based bigornos).
4. **Resolve** each norloge (`resolve_reference`) to at most one `PostKey`.
5. **Build edges** parent→child for authoritative references.
6. **Propagate the bàk**: blocked posts are hidden; if `hungry`, all
   descendants through reply edges are hidden too (BFS).
7. **Classify** each post and compute the root/color.

## Norloge resolution

Given a reference and the referring post:

- Target tribune: no `@suffix` → same tribune. With suffix, pick a tribune with
  that name that shares the referring post's **source kind** (gb2c vs direct)
  first, else the first match. If the name is unknown → unresolved.
- Resolution requires a parseable referring post time.

| Kind | Match |
|---|---|
| `Id(i64)` | exact `(tribune, id)` |
| `FullDateTime(dt)` | same tribune, same date, same `HH:MM:SS` |
| `DateClock { month, day, clock }` | same tribune, same month/day and second, across years; candidates sorted, past-or-future preference |
| `Clock(t)` | same day if any; otherwise any date with that second; past preference |
| `Short(t)` | same minute, excluding the referring post itself; otherwise any date at that minute; past preference |

"Past-or-future preference" (`select_past_or_future`): keep candidates at or
before the referring post's time; if none, keep all (so a delayed post that
references a future clock still resolves). Candidates are sorted by time then
id; `dedup`.

The indice (`^2`, `²`, …) selects the 1-based candidate after sorting. Without
an indice, the **latest** candidate wins (gb3tui/gc2 behavior).

## Reply edges

A resolved reference becomes a parent edge unless it points at itself. The
reference kind decides whether it is authoritative:

- `Id`, `FullDateTime`, `DateClock`, `Clock` → always authoritative.
- `Short` (`HH:mm`) → too ambiguous for arbitrary threads; it creates an edge
  only if the target is **one of my posts** and is not in the future. This is
  what makes a short-clock answer to our own post count as a reply (badge,
  notification, thread).

`is_reply` is true when **any** parent is one of my posts (direct reply, not
transitive).

## Identity, bigorno, root, color

- `is_mine`: `post.info` or `post.login` is in my identities (nickname +
  LinuxFR login).
- `is_bigorno`: the parsed bigorno set contains one of my identities, plus the
  literal `moules`.
- `root`: follow the **first** parent repeatedly (cycle-safe, cached). Isolated
  posts have `root = None`; connected posts share a root.
- `color`: hash of the root's `TribuneKey|id` string modulo 8. Stable across
  runs and independent of ordering. `CONVERSATION_COLORS = 8`.

`Analysis::conversation(key)` returns the whole connected component (parents
up and all children down) via BFS; order is unspecified, callers sort. This is
what the right-hand pane displays, and why opening two posts in the same tree
merges/deduplicates panes.

## Bàk (blocking)

- A post is hidden when its `login` or `info` is in `blocked`.
- `hungry = true` then hides every descendant through reply edges.
- `blocked_mode` is a **display** decision, not an analysis one:
  `Gray` keeps the row (`parsed_display` returns `None`, UI shows
  `[message masqué]`); `Hide` removes it from `visible_keys`/conversation panes.
- Badges exclude hidden posts only in `Hide` mode.

## Plop substitution

Not part of `analyze`. `App::ensure_analysis` builds `plop_cache`: for authors
in `config.plop_list`, parse `conversation::plop_for(key)` — a stable hash pick
among `pika`, `plop`, `prout`, `grouik`, `meuh` — and the UI renders that
instead of the post. The real message is still in `App::posts`.

## Performance notes

- `analyze` allocates several hash maps but is linear; the expensive part in
  practice is the per-post full teardown of `PostInfo` and the UI rebuild that
  follows. `--profile` reports analysis time and slow runs (>40 ms).
- `Analysis::parsed` is the single source of parsed messages for the UI; do not
  re-parse in `ui.rs`.
- Root lookup uses a cache; `conversation()` BFS is per call (panes call it a
  handful of times).

## Tests

`src/conversation.rs` has an extensive `#[cfg(test)]` module covering clock
forms, indices, cross-tribune references, short-clock replies, hungry bàk and
roots. `stats` (presence/last post/posts-per-hour) is test-only code.
