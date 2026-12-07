---
title: Domain glossary
tags: [domain]
sources: [README.md, src/model.rs, src/message.rs, src/conversation.rs, src/net.rs]
updated: 2026-11-28
---

# Domain glossary

The UI and much of the source are in French, and the vocabulary comes from the
"tribune / bouchot" subculture (LinuxFR-adjacent). An agent needs these terms
to read the code correctly.

| Term | Meaning | Code |
|---|---|---|
| **tribune** | A named text board. One channel of posts. | `TribuneKey { source, name }` |
| **bouchot** | The old-style text-board software/protocol behind tribunes; also the community around it. | whole app |
| **gb2c** | A server that aggregates bouchots and exposes HTTP + SSE. | `SourceId::Gb2c(url)`, `net.rs` |
| **board (direct)** | A bouchot read/written directly, without gb2c: backend TSV/XML + form POST. | `SourceId::Direct(name)`, `config::Board`, `tsv.rs` |
| **backend** | The board's read URL returning TSV or `<board><post>…` XML. | `Board::backend_url`, `tsv::parse_backend` |
| **post** | One message: `id`, `time`, `info`, `login`, `message`. `id` is per-tribune and monotonic. | `model::Post` |
| **info** | Identity field: a nickname or a browser user-agent string. | `Post::info` |
| **login** | Authenticated identity when the board provides one; takes precedence over `info`. | `Post::login`, `Post::identity` |
| **norloge** | A clock/date reference to another post: `#42`, `2017-06-29T13:45:01.421`, `2017-06-29 13:45:01`, `06/29#13:45:01`, `13:45:01`, `13:45`, with `^2`/`²` indice and `@tribune` suffix. | `NorlogeRef`, `NorlogeKind`, `message::match_norloge` |
| **indice** | Disambiguator for posts sharing the same second: `13:45:01^2` or `13:45:01²` picks the second one. | `NorlogeRef::indice` |
| **bigorno** | A mention written `nick<` (the `<` points at the nick). Recognized for the user's identities and `moules`. | `Token::Bigorno`, `ParsedMessage::has_bigorno` |
| **boitakon / bàk** | Blocklist ("boîte à kons"). Filters posts by blocked identity. | `Config::blocked`, `Config::blocked_mode` |
| **hungry** | Bàk mode where replies to blocked posts are also hidden, not just the blocked identity's own posts. | `Config::hungry`, `analyze` |
| **gray / hide** | How a filtered post is displayed: keep the row with `[message masqué]`, or remove it. | `BlockedMode::Gray/Hide` |
| **plop** | Deliberately silly substitution of a listed author's message by `pika`, `plop`, `prout`, `grouik` or `meuh`. | `Config::plop_list`, `conversation::plop_for` |
| **totoz** | Small named image (`[:name]`), served by a totoz server; shown as a green pill and previewed on hover. | `Token::Totoz`, `net::search_totoz` |
| **BML / SBML** | The tolerated pseudo-HTML of bouchots: `<b> <i> <u> <s> <tt> <code> <spoiler>`, `<a>`, `<br>`, entities, raw URLs. Not real HTML. | `message.rs` |
| **pastille** | The colored status dot next to a server/board (green online, blue working, red error). | `ui::status_icon` |
| **BLAM** | Community exclamation inserted as `_o/* <b>BLAM</b>! `. | `Alt+A` handler |
| **Moment** | Marker inserted as `====> <b>Moment …</b> <====`. | `App::insert_moment` |
| **bouchot suffix** | The `@tribune` on a clock reference; rewritten when the user switches tribune while composing. | `message::rewrite_bouchot_suffix` |
| **DLFP / LinuxFR** | The LinuxFr.org board, `dlfp`, requiring OAuth2. | `config::predefined_boards`, `net::*linuxfr*` |
| **standard tribune** | The informal interoperability standard the client follows (link in README). | README |
| **gb3tui / gc2 / wmcoincoin** | Existing clients whose behavior roinroin mirrors (quoting, plop, status glyphs). | comments, README |

## Identity rules worth remembering

- A post's **identity** is `login` when non-empty, otherwise `info`.
- For display, a browser user-agent in `info` is shortened (`Firefox 127 ·
  Linux`); an empty identity becomes `coward`.
- The UI truncates identity to 16 graphemes in a fixed 120 px column; the
  model's `display_identity` truncates to 24 for notifications/previews.
- "My identities" = configured nickname + LinuxFR login. The conversation
  engine also treats `moules` as an identity for bigorno detection.
