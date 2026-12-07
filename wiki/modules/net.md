---
title: Networking, SSE, OAuth
tags: [module]
sources: [src/net.rs, src/app/sources.rs, src/app/posting.rs, src/model.rs]
updated: 2026-11-28
---

# `net` — HTTP, SSE, boards, OAuth

All functions are async and return `Result`/streams; the app wraps them in
`Task::perform` or `Subscription::run_with`. `net::client()` builds one
`reqwest::Client`: 10 s connect timeout, 90 s pool idle timeout,
`User-Agent: roinroin/<version>`.

Base URLs are normalized (trailing slash removed) by
`config::normalize_url`; `/gb2c/...` paths are appended by `api_url`.

## Endpoints

| Purpose | Request | Notes |
|---|---|---|
| Server info | `GET /gb2c/list` | JSON array of tribune names; 4 MiB cap; names trimmed, names containing a pipe or control chars dropped, sorted/deduped |
| Blocked identities | `GET /gb2c/config` | optional; reads `blockedIdentities` array; 256 KiB cap; failure ignored |
| SSE feed | `GET /gb2c/poll?filter=a,b` | `Accept: text/event-stream`, `Cache-Control: no-cache` |
| Send (gb2c) | `POST /gb2c/post` | form `tribune`, `info`, `message`; optional `Authorization: Bearer` |
| TotoZ search | `GET <totoz>/search.xml?terms=…` | XML names → `Totoz { name, image }`; 2 MiB; tried first, gb2c fallback if empty/error |
| TotoZ via gb2c | `GET /gb2c/totoz/search?terms=…` | JSON `{totozes:[{name,image}]}`; 2 MiB |
| TotoZ image | `GET <totoz>/img/<name>` | 2 MiB cap |
| Emoji via gb2c | `GET /gb2c/emoji/search?terms=…` | JSON `[{name,characters}]`; 1 MiB; builtin fallback |
| Board read | `GET <backend_url>` | Accept TSV/XML/plain; 8 MiB; parsed by `tsv` |
| Board send | `POST <post_url>` | form message (+ info field); OAuth2 boards use bearer |
| LinuxFR authorize | `https://linuxfr.org/api/oauth/authorize` | scope `account board`, native redirect |
| LinuxFR token | `POST https://linuxfr.org/api/oauth/token` | code exchange or refresh |
| LinuxFR me | `GET https://linuxfr.org/api/v1/me` | login only |
| LinuxFR refresh via gb2c | `POST /gb2c/linuxfr/refresh` | fallback flow |
| Link metadata | `GET <href>` | 15 s; HTML title or image bytes |

## SSE state machine (`sse_stream` → `poll_once`)

One stream per enabled server, driven by `SseConfig { server_url, filter,
epoch }`. The subscription is rebuilt when the filter list or epoch changes
(`RefreshAll` bumps the epoch).

Per connection:

1. `GET /gb2c/poll` with the filter list (known tribunes minus hidden).
2. Emit `Connected`.
3. Read `bytes_stream` with a **75 s idle timeout** (`SSE_IDLE_TIMEOUT`): gb2c
   sends no heartbeat, so a silent connection is assumed dead and replaced.
4. Parse line-by-line: ignore `:` comments, accept `data:` (joining multiple
   lines with `\n`), ignore non-`message` `event:` names, dispatch on blank
   line. Buffer cap: 4 MiB.
5. Parse each JSON post (`parse_post_json`), require `id > 0` and a non-empty
   `tribune`, and keep only ids strictly greater than the last delivered id
   per tribune (`seen` map). This drops gb2c's replay of its whole history.
6. Emit `Posts(Vec<Post>)` per network chunk, not per post.
7. On clean close: silent if the stream lasted ≥10 s (normal one-hour limit or
   proxy close); a stream that lasted <10 s counts as a failure and emits
   `Disconnected("flux fermé, reconnexion")`. Hard errors always emit
   `Disconnected`.

Reconnect loop: attempt 0 → 1 s, then 2, 4, 8, 16, 30 s (cap attempt 6). A
healthy stream (≥10 s) resets the attempt counter. Access to the last data
line without a trailing blank line is flushed before returning.

`SseEvent` is `Connected`, `Disconnected(String)` (errors only), or
`Posts(Vec<Post>)`.

## Direct board reads

`fetch_board` validates the board config, sends the read request with
`Accept: text/tab-separated-values, application/xml, text/xml, text/plain, */*`,
caps the body at 8 MiB, then `tsv::parse_backend` auto-detects XML vs TSV.
Polling is 30 s (`Message::PollBoards`); failures mark only that board.

## Posting

`post_gb2c`: trims and checks the 65 536-char limit, form-encodes, adds a
bearer token for LinuxFR when configured, 30 s timeout.

`post_board`: same checks; `info` is stripped of CR/LF. If `info_field` is
configured, it is sent as a form field; otherwise the identity is sent as the
`User-Agent` header, with non-ASCII characters replaced by `?` because header
values must be ASCII. OAuth2 boards require a token (error if missing).

## LinuxFR OAuth

Two flows:

- **Direct (preferred when `linuxfr_client_id` + `_secret` are set):**
  `linuxfr_authorize_url` opens LinuxFr with redirect URI
  `urn:ietf:wg:oauth:2.0:oob`; LinuxFr displays a code, the user pastes it
  (`extract_linuxfr_code` also accepts a callback URL); `exchange_linuxfr_code`
  POSTs to `/api/oauth/token`, fetches `/me` for the login (failure does not
  invalidate the token). Refresh goes directly to LinuxFR with the same client
  credentials. `LinuxfrSession.direct = true`.
- **Via gb2c:** when no client credentials exist, the authorize button opens
  `/gb2c/linuxfr/authorize`; the redirect fragment (base64 JSON) or a raw
  token is pasted (`LinuxfrSession::from_pasted`); refresh uses
  `/gb2c/linuxfr/refresh`. `direct = false`.

The Tick subscription refreshes an expired session (`expires_at − 60 s`) when a
refresh token exists; failures retry after 300 s.

## Link metadata

`fetch_link_metadata` only accepts `http`/`https`. It inspects `Content-Type`:

- HTML/XHTML: read at most 512 KiB, extract `<title>` (regex), decode
  entities, collapse whitespace, cap at 200 graphemes with `…`.
- `image/*`: up to 8 MiB, returned as bytes.
- Missing/mislabeled type: read up to 8 MiB, sniff with `image::guess_format`,
  otherwise try the HTML title.
- 401/403 → "authentification requise" (rendered as a red cross on the link
  preview); other non-success → HTTP error.

## Read bounds and hardening

| Bound | Value |
|---|---|
| gb2c list | 4 MiB |
| gb2c config | 256 KiB |
| board backend | 8 MiB |
| totoz search/image | 2 MiB |
| emoji | 1 MiB |
| link HTML | 512 KiB |
| link image | 8 MiB |
| LinuxFR token/me | 64 KiB |
| SSE buffer | 4 MiB |
| SSE channel | 512 messages |
| message length | 65 536 chars |

`read_bounded` checks `Content-Length` then streams with a running cap;
`read_prefix` keeps only the first N bytes (used for HTML titles). Bodies are
decoded lossily, never rendered as HTML.

## Debugging

`--debug-http` / `ROINROIN_DEBUG_HTTP=1` prints method, version, status, URL and
headers for every response. **Bodies are never printed** (they may contain
private posts). `--profile` covers timing, not traffic.

## Where to extend

- New gb2c endpoint → add an async function here, a `Message` variant in
  `app.rs`, an update arm, and a task producer in `app/sources.rs`.
- New board auth → `config::BoardAuth` + `post_board` + settings UI.
- Changing SSE dedupe/backoff → `push_new_post`, `sse_stream_with`; keep the
  idle timeout above realistic proxy idle times but below the gb2c hour limit.
