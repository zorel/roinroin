---
title: BML message scanner
tags: [module]
sources: [src/message.rs, src/ui.rs, src/conversation.rs]
updated: 2026-11-28
---

# `message` — BML/SBML scanner

Post bodies are old bouchot pseudo-HTML ("BML"), not HTML. The scanner is
deliberately tolerant: unknown or unclosed tags render as text rather than
breaking the post. It produces a flat token list plus side tables used by the
conversation engine and the UI.

```rust
pub fn parse(message: &str) -> ParsedMessage;
pub fn parse_with_identities(message: &str, identities: &BTreeSet<String>) -> ParsedMessage;
```

## Pipeline

1. `clean`: CR → space; keep `\n`/`\t`; drop other control characters.
2. `expand_anchors`: replace `<a href="http…">label</a>` with the URL alone
   (non-http(s)/ftp hrefs are left untouched). Labels are discarded.
3. Single left-to-right scan; at each byte, in this order:
   - **URLs** starting with `h`/`f`/`d` (`http`, `https`, `ftp`, `data:`) →
     `Token::Link`; trailing `.,!?;:` and unbalanced closing brackets are moved
     into the label text. Label is a shortened host/path, not the raw URL.
   - **TotoZ** `[:name]` → `Token::Totoz`.
   - **Bigornos** at a boundary → `Token::Bigorno`.
   - **Norloges** starting with a digit or `#` → `Token::Norloge`.
   - **Tags** `<br>`, opening/closing BML tags.
   - **Entities** `&…;` kept as text (decoded at flush).
   - Otherwise copy one UTF-8 scalar.
4. Flush text runs; adjacent text with the same style/spoiler merges. Entities
   are decoded during flush (`decode_entities`).
5. `has_duck` is a regex over the whole source: `\_o<` / `>o_/` variants.

## Tokens

```rust
enum Token {
    Text { text, style: InlineStyle, spoiler: Option<usize> },
    Link { href, label },
    Totoz { name },
    Norloge { reference_index, reference },
    Bigorno { word },
}
```

`ParsedMessage` also exposes `norloges` (index-aligned with
`reference_index`), `bigornos`, `spoiler_count`, `has_duck`, `source`, and
`plain_text()` (links → href, totoz → `[:name]`, norloge → raw, bigorno →
`word<`).

## Formatting tags

- Recognized: `<b>/<strong>`, `<i>/<em>`, `<u>`, `<s>/<strike>/<del>`,
  `<tt>`, `<code>`, `<spoiler>`.
- Opening tags push onto a stack; closing tags truncate the stack at the
  matching entry (implicitly closing anything opened after it).
- `<br>` inserts a newline token pair.
- A spoiler opening gets an incrementing `spoiler_id`; the UI toggles
  `App::reveal` per `(PostKey, spoiler_id)`.
- Unknown `<…>` is emitted literally (the `<` is copied, scanning continues).
- Unclosed tags style the rest of the message.

## Norloge grammar

Parsed by `match_norloge` + `finish_norloge`:

| Form | Example | Kind |
|---|---|---|
| id | `#42` | `Id` |
| ISO/space datetime with optional fraction | `2017-06-29T13:45:01.421`, `2017-06-29 13:45:01`, `2017-06-29#13:45:01` | `FullDateTime` |
| month/day#clock | `06/29#13:45:01` | `DateClock` |
| full clock | `13:45:01` | `Clock` |
| short clock | `13:45` | `Short` |

Suffixes: `^2` or `²` (superscript digits ¹–⁹) set `indice`; `@tribune`
(lowercase ASCII letters only) sets `target`. `raw` preserves the original
text including suffix. Guards:

- A full/short clock followed by another digit is rejected (so `13:451` is not
  a norloge).
- A short clock followed by `:` is rejected (that is a full clock).
- A long date followed by a digit is rejected.
- Month 1–12, day 1–31; invalid dates/times are rejected.

Resolution semantics live in [modules/conversation](conversation.md).

## Bigornos

A bigorno is `nick<` or `nick&lt;`. The generic form accepts a word made of
ASCII alphanumerics, `-`, `_`, `.`, and must start at the message start, after
whitespace, or directly after a `>`. A leading whitespace is preserved as a
single space token before the bigorno.

`parse_with_identities` first tries a known identity **verbatim**, longest
match first, so logins/UA strings containing spaces or punctuation still count.
This is why the conversation engine passes `my_identities` when parsing.

`ParsedMessage::has_bigorno(identities)` checks the collected words. The
conversation engine adds `moules` to the identity set.

## Quote and suffix rewriting

- `model::quote_clock`: quoting a post inserts an ISO date + clock when the
  post is not from today (Europe/Paris), otherwise just the clock.
- `rewrite_bouchot_suffix(message, old, new)`: when switching tribune, rewrites
  each norloge's `@suffix`: no suffix → append `@old`; suffix equal to the new
  tribune → drop it; otherwise replace with `@new`. TotoZ tokens are skipped
  verbatim.
- Clicking a post's clock while it is hovered inserts `quote + " "` at the
  composer caret; clicking a post's identity inserts `<info><` instead.

## Why this shape

The scanner must never panic or allocate unbounded on hostile input. It runs
over already-bounded post text (≤65 536 chars from TSV/XML/gb2c), copies
scalars safely, and has no recursion. The 12 unit tests in `src/message.rs`
cover tags, entities, norloges, bigornos, spoilers and quoting.
