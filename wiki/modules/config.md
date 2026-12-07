---
title: Configuration and state
tags: [module]
sources: [src/config.rs, src/app/settings.rs, roinroin.example.toml, README.md]
updated: 2026-11-28
---

# `config` — TOML config and JSON state

Two XDG files, both human-editable, both written atomically with mode 0600:

| File | Location | Content |
|---|---|---|
| `config.toml` | `${XDG_CONFIG_HOME:-~/.config}/roinroin/config.toml` | settings, draft, LinuxFR credentials/tokens |
| `state.json` | `${XDG_DATA_HOME:-~/.local/share}/roinroin/state.json` | last-read ids, known tribunes, active tribune, sidebar width (+ window size, see risks) |

Resolved through `directories::ProjectDirs::from("fr", "devnewton", "roinroin")`;
if that fails, the current directory is used. `config_path()`/`state_path()`
expose the paths.

`save_config` serializes pretty TOML under a small French header; `save_state`
pretty JSON. `write_atomic` writes `<name>.<ext>.tmp`, sets 0600, then renames.

## Config fields and defaults

`Config` derives `Serialize/Deserialize` with `#[serde(default)]`, so missing
keys are tolerated when new fields are added.

| Field | Default | Meaning |
|---|---|---|
| `nickname` | random 3-syllable nickname | identity sent with posts; also a "my identity" for bigornos/replies |
| `servers: Vec<ServerConfig>` | `[local → http://localhost:16666]` | gb2c servers (`name`, `url`, `enabled`) |
| `selected_boards: BTreeSet<String>` | `["devnewton"]` | active direct boards |
| `hidden_tribunes: BTreeSet<String>` | empty | `TribuneKey::key()` strings hidden from the sidebar/SSE filter |
| `custom_boards: Vec<Board>` | empty | extra direct boards |
| `totoz_server` | `https://nsfw.totoz.eu` | totoz search/image base |
| `blocked: BTreeSet<String>` | empty | blocked logins/infos (bàk) |
| `blocked_mode` | `gray` | `gray` (row kept, text masked) or `hide` |
| `hungry` | `true` | bàk also filters replies to blocked posts |
| `plop_list` | empty | authors whose message is replaced by a plop |
| `notifications` | see below | notification policy |
| `theme` | `dark` | `dark`, `light`, `system` |
| `language` | `french` | reserved; UI is French-only today |
| `linuxfr` | `None` | `LinuxfrSession` tokens |
| `linuxfr_client_id` / `_secret` | empty | app credentials for direct OAuth |
| `draft` | empty | composer content, saved periodically |
| `last_posted` | empty | last sent text (stored, currently not used for dedupe) |
| `history_limit` | 2000 | retained posts per tribune (runtime clamp 100..=10 000) |
| `hourly_bell` | false | notification at each hour |

`NotifyConfig` defaults: `enabled=true`, `all_posts=false`, `bigorno=true`,
`replies=true`, `only_unfocused=true`, `critical=false` (critical respects
Do Not Disturb).

`BlockedMode`, `ThemeMode`, `Language`, `BoardAuth` serialize lowercase.

## Startup / shutdown writes

- `load_config` applies environment overrides after reading the file:
  - `ROINROIN_GB2C` → replace servers with one named `cli`;
  - `ROINROIN_NICKNAME` → nickname;
  - `ROINROIN_NO_NOTIFICATIONS` → disable notifications.
- Missing config file → create it with defaults (warning if creation fails).
- Unreadable/invalid TOML → defaults + warning (`Info` message).
- Empty `servers` list → re-add the default local server.
- Draft and state are saved on `Tick` when dirty, on window unfocus and on
  close; settings apply saves `config.toml`.
- Startup restores window size only if ≥640×420.

## Predefined direct boards

`predefined_boards()` (sorted by name):

| Name | Backend | Post URL | Auth / field |
|---|---|---|---|
| `dlfp` | `https://linuxfr.org/board/index.tsv` | `https://linuxfr.org/api/v1/board` | OAuth2, field `message` |
| `euromussels` | `https://faab.euromussels.eu/data/backend.tsv` | `https://faab.euromussels.eu/add.php` | none |
| `gabuzomeu` | `https://gb3.plop.cc/gb0/tsv` | `https://gb3.plop.cc/gb0/post` | none |
| `moules` | `https://moules.org/board/backend/tsv` | `https://moules.org/board/add.php?backend=tsv` | none |
| `devnewton` | `https://gb3.devnewton.fr/gb0/tsv` | `https://gb3.devnewton.fr/gb0/post` | none |
| `ototu` | `https://www.ototu.me/goboard/backend/tsv` | `https://www.ototu.me/goboard/post` | none |
| `reveildutroll` | `https://miaoli.im/%2B6VtcdSCI0Y/posts.tsv` | `https://miaoli.im/%2B6VtcdSCI0Y` | none |
| `sveetch` | `http://sveetch.net/tribune/remote/tsv/` | `http://sveetch.net/tribune/post/tsv/?last_id=1` | none, field `content` |

`Config::all_boards()` merges presets with valid custom boards (deduplicated
by name), sorted; `Config::board(name)` looks one up. Custom `Board` validation:
non-empty name ≤64 with no whitespace/`,`/`|`/control, http(s) URLs, valid field
names; `normalized()` trims and fills `post_field = "message"`.

## `LinuxfrSession`

```rust
struct LinuxfrSession {
    access_token, refresh_token: String,
    expires_at: i64,      // Unix seconds, 0 = unknown
    login: String,
    direct: bool,         // refresh with our own client instead of gb2c
}
```

- `is_expired()`: `expires_at > 0 && now >= expires_at - 60`.
- `from_pasted` accepts a raw token, a JSON object, a base64 JSON blob (gb2c's
  `/linuxfr.html#<base64>` fragment) or a full callback URL.
- Tokens and the client secret are stored **in plaintext** in `config.toml`;
  the 0600 mode is the only protection. Do not log this file or echo it in
  debug output.

## Validation

`validate_for_save` rejects: empty/invalid nickname (>128 chars or control
characters), non-http(s) server URLs, invalid custom boards, non-http(s) totoz
server. Settings apply additionally requires at least one server or one
selected board.

## Risks / open issues

- `PersistedState::window_width/height` is read at startup and never written;
  window size is effectively not persisted despite the README. See
  [invariants](../invariants.md#latent-risks).
- `Config` is cloned for settings apply; anything not copied from the draft is
  reset to the clone's value. When adding a config field, update
  `SettingsDraft`/`apply_settings` or it will silently revert.
- Config file is rewritten frequently (draft saves); keep serialization cheap
  and do not add derived fields.
