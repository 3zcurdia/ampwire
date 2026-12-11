# Feature: 008 — Jellyfin library and playback

**Status:** done
**Author:** plan agent (legacy plan, retroactively formatted)
**Date:** 2026-10-23
**Architecture version:** commit b38a6f1 of `.opencode/docs/architecture.md`
**Build doc:** `.opencode/docs/builds/08-jellyfin.md`

---

## 1. Product requirements

### 1.1 Problem
Listeners who keep music on a Jellyfin server cannot play it in Ampwire. They have to leave the terminal player, use another client, or manually download files. Ampwire needs a way to load a Jellyfin library into the playlist and play server tracks with the same player controls as local music.

### 1.2 Users and roles
- **Listener (local session user):** configures Jellyfin access, loads the server library, and plays tracks.
- **Jellyfin server administrator / owner:** provides server URL and API key outside Ampwire.
- **Unauthenticated visitor / outsider:** nothing. Ampwire is a local terminal application with no remote access.

### 1.3 User stories
- As a listener, I want to load my Jellyfin music library into the playlist so that I can play server music from Ampwire.
- As a listener, I want Jellyfin tracks to play with normal transport, seek, EQ, and volume controls so that remote playback feels like local playback.
- As a listener, I want a cache mode so playback is robust when my network is slow.
- As a listener, I want a stream mode so I can play without keeping downloaded files when my server supports range requests.
- As a listener, I want a pure stream mode so I can bypass Ampwire EQ for a server-bytes-to-decoder path.

### 1.4 Acceptance criteria
1. Given a valid `[jellyfin]` config, when the user presses the Jellyfin load key, then Ampwire fetches audio items from the server and appends them to the playlist progressively.
2. Given Jellyfin tracks are loading, when the user interacts with the UI, then the interface remains responsive.
3. Given no Jellyfin config or an incomplete config, when the user presses the Jellyfin load key, then Ampwire shows a clear configuration notice and makes no network request.
4. Given a Jellyfin library reload, when a new load starts, then existing Jellyfin tracks are removed before the new server tracks are appended, without disturbing local/SMB tracks beyond the defined reload behavior.
5. Given cache mode, when a Jellyfin track is played, then Ampwire downloads original files into a private rolling temp window and plays the local cached file.
6. Given stream or stream-pure mode and a server that supports range requests, when a Jellyfin track is played, then Ampwire streams original bytes over HTTP with seeking and does not require a cache window.
7. Given a server that does not support range requests, when a stream-mode track is opened, then Ampwire falls back safely for that track and informs the user.
8. Given stream-pure mode, when a remote Jellyfin track plays, then Ampwire bypasses EQ for that track and restores normal EQ behavior for non-pure playback contexts.
9. Given Jellyfin credentials, when requests and errors occur, then the API key is never shown in URLs, notices, logs, debug output, or saved config writes.
10. Given the app exits or stale Jellyfin temp dirs exist, when cleanup runs, then Ampwire removes its own Jellyfin temp dir and sweeps stale Ampwire Jellyfin dirs safely.

### 1.5 Out of scope
- Jellyfin login UI or password-based interactive auth.
- Server-side transcoding (original files only).
- Automatic library load at startup.
- Re-sorting Jellyfin server order on the client.
- Non-audio Jellyfin media types.

### 1.6 Open questions resolved

| # | Question | Answer |
| --- | --- | --- |
| Q1 | How should Ampwire authenticate to Jellyfin? | Use an API key from config; no login UI. |
| Q2 | How should remote tracks be loaded? | On demand when the user presses `j`, not at startup. |
| Q3 | How should Jellyfin mix with existing playlist content? | Append to the same playlist; reloading Jellyfin removes existing Jellyfin tracks first. |
| Q4 | What playback modes are needed? | `cache` (default), `stream`, and `stream_pure` (stream with EQ bypass). |
| Q5 | Can stream mode be shipped without server range support? | No. A spike against a real server must confirm range support; if not supported, stream modes fall back safely. |
| Q6 | How much should cache keep? | A rolling window of current track plus 3 ahead and 3 behind in play order. |

---

## 2. Design decisions

### 2.1 Design considered

**Option A:** Download whole tracks on demand into ad hoc files and play them as local files only. This is simple and robust but cannot support direct seeking over HTTP or a pure no-cache stream path.

**Option B:** Add a Jellyfin client plus two playback strategies: a rolling cache for robustness and a seekable HTTP range source for streaming modes, both feeding the existing decoder/engine pipeline. This covers slow links and range-capable servers.

**Chosen:** B, because it meets the requested `cache`, `stream`, and `stream_pure` modes while keeping decode/EQ/gain in the existing audio pipeline. It follows the architecture rules that network work runs off the UI/audio callback threads, credentials stay isolated, and the player owns playback state (`architecture.md §4`, §5).

### 2.2 What changes
- **Data:** Tracks can come from a Jellyfin source identified by a validated server item id and container. Jellyfin config stores server URL, API key source, optional user, mode, and cache window settings. API keys are redacted in debug output.
- **Behavior and rules:** Pressing `j` loads the server library in pages on a worker thread and appends tracks progressively. Cache mode keeps a rolling window around the current remote track in play order (shuffle respected). Stream modes use a seekable HTTP source when the server supports ranges; otherwise playback falls back safely for that track. `stream_pure` bypasses EQ for remote Jellyfin tracks. Track-open failures use typed playback errors, not string matching.
- **Screens and routes:** No new screens. The existing keymap gains a global Jellyfin load action; notices report loading, buffering, config errors, and fallback conditions.
- **Access:** None in-app. Server access uses a Jellyfin API key sent only in an authorization header.
- **Background work:** A worker thread pages the Jellyfin library. A downloader thread manages cache downloads and window eviction. Stream fallback downloads run on a cancellable worker path when needed. Stale Ampwire Jellyfin temp dirs are swept at startup.
- **Configuration:** New optional `[jellyfin]` section with `url`, `api_key`/`api_key_file`/env precedence, optional `user`, `mode` (`cache`, `stream`, `stream_pure`), `cache_ahead`, `cache_behind`, and optional `cache_dir`. Config save leaves `[jellyfin]` untouched.

### 2.3 External dependencies
**Jellyfin server (HTTP API):** Ampwire relies on it for user lookup, paged audio library listing, and original-audio bytes (`static=true`). If the server is unreachable, rejects auth, or does not support ranges for stream mode, the user sees a fixed notice/error and already loaded tracks remain usable. The Jellyfin module owns all HTTP calls and credential handling.

### 2.4 Assumptions and risks
- Assumes the server supports HTTP range requests for stream modes; a real-server spike passed against Jellyfin 12.2.0 and recorded `206 Partial Content` for head and tail ranges.
- Assumes API keys are acceptable for v1 (no login UI).
- Risk: stream mode can block reads up to the read timeout on slow/stalled networks; cache mode is the safer default.
- Risk: remote library metadata may be incomplete; missing fields map to safe defaults.
- Post-audit corrections tightened security/cleanup behavior after the initial implementation (item-id validation, hijack-safe cache dirs, cancellable fallback download, stale sweep in every mode).

---

## 3. How we verify

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | A mock Jellyfin server test pages library results and the app receives progressive load messages/tracks in order. | test |
| AC2 | Library loading runs on a worker thread and app polling handles page/done/error messages without blocking the UI loop. | test |
| AC3 | App behavior tests show missing/incomplete config produces the config notice and no load starts. | test |
| AC4 | App tests show a reload removes existing Jellyfin tracks before appending fresh results. | test |
| AC5 | Cache tests prove window selection, download/rename behavior, `.part` not ready, eviction, and private dir cleanup. | test |
| AC6 | HTTP range source tests and real-server smoke prove range reads/seek decode; engine accepts remote stream loads. | test |
| AC7 | Range-probe fallback tests prove a `200` (no range support) triggers the safe fallback path and notice. | test |
| AC8 | DSP/player tests prove `eq_bypass`/stream-pure disables EQ effect for remote pure playback and leaves normal behavior otherwise. | test |
| AC9 | Client/config tests assert auth header is used, key is not present in URL/error/debug output, and config save preserves `[jellyfin]`. | test |
| AC10 | Cache/temp-dir tests prove own-dir creation/sweep rules remove only stale Ampwire Jellyfin dirs and drop cleanup removes the active dir. | test |

---

## 4. Deviations

| # | Build step | Plan said | Built instead |
| --- | --- | --- | --- |
| D1 | Step 7/Manual | Manual real-server checks were listed. | An env-gated ignored real-server smoke test covers library paging, cache window, range decode, and real engine playback; some UI-observation checks remain interactive-only by nature. |
| D2 | Step 6 | Range probe would use `bytes=0-0`. | Probe uses `bytes=0-` (and keeps the probed body for first reads in later correction). |
| D3 | Step 2/Config | Unknown `mode` could be handled as a serde enum with fallback notice. | `JellyfinConfig` deserializes through a string-level repr so unknown mode falls back to `cache` with notice without failing whole config. |
| D4 | Step 2 | Unknown configured user would fall back to first user. | Configured but unknown user returns `jellyfin: user "<name>" not found`; omitted user still picks first user. |
| D5 | Step 2/5 | Container could come from item container. | `MediaSources[0].Container` is preferred; extension is sanitized to safe ASCII (`bin` fallback). |
| D6 | Step 2 | Paging advance was implied by mapped items. | Paging advances by fixed page size (500) to avoid stalls/duplicates when malformed items are dropped. |
| D7 | Step 4 | Missing config would show config notice. | Incomplete `[jellyfin]` section (empty url/api_key) also shows the same config notice. |
| D8 | Step 5 | Cache internals were sketched with `ready: HashSet<String>`. | Cache uses `Mutex<HashMap<id, PathBuf>>` and owns a join handle for safe bookkeeping/drop. |
| D9 | Step 5 | Unavailable cache would follow normal skip path. | Cache unavailable reports `jellyfin: cache unavailable` (no churn through unfixable remote tracks); download failures still use skip path. |
| D10 | Step 6/App | Buffering/pure notices were described generally. | Notice lifecycle was pinned down in code: buffering cleared on `Started` only when still current; stream-pure notice raised at `Started`. Running-app notice behavior later changed by global notice drain (see post-audit). |
| D11 | Step 6 | `200`-to-range fallback described as "cache mode for this track". | Engine downloads the one original into the Jellyfin temp dir on a cancellable worker path and plays local file with fallback notice; no full rolling cache object is constructed. |
| D12 | Step 6 | `HttpRangeSource` body sketched as simple `Option<Box<dyn Read + Send>>`. | Body is behind `Mutex<BodyState>` to satisfy `Send + Sync` for `MediaSource`. |
| D13 | Step 6 | `EngineEvent::Buffering` planned. | Engine also gained `Notice(String)` for range-fallback message transport. |
| D14 | Step 1-6 | `Backend` boxing not mentioned. | `app::Backend` variants were boxed to satisfy clippy `large_enum_variant` after `RealPlayer` grew. |
| D15 | Step 7 tests | Forward-margin behavior fixed. | `HttpRangeSource::set_forward_margin` test hook added to exercise far-forward re-open on small fixtures. |
| D16 | Step 8/Config | Save behavior required a test but no code change. | `Config::save` unchanged; regression tests added for untouched `[jellyfin]` and ahead/behind clamp. |

### Original deviation notes (preserved)
- Manual real-server checks were supplemented/replaced where possible by `jellyfin::tests::jellyfin_real_server_smoke` (ignored, env-gated). It ran to completion against the live server on 2026-10-23.
- Range probe uses `bytes=0-`; real server accepted both forms.
- Unknown Jellyfin mode uses string-level parse (`JellyfinConfigRepr`) so whole config does not fail; unknown mode falls back to cache with notice.
- Unknown configured user is an error; omitted user selects first user.
- Container prefers `MediaSources[0].Container`; extension sanitized.
- Paging advances by page size (500), not mapped item count.
- Incomplete `[jellyfin]` section gives same config notice as missing section.
- Cache uses `Mutex<HashMap<id, PathBuf>>` plus join handle; stale ready entries are dropped when missing.
- Cache unavailable returns fixed error; download `Failed` still uses skip path.
- Buffering notice is cleared by `Started` only if still current; `stream pure: eq bypassed` raised at `Started`.
- No-range fallback downloads one original in Jellyfin temp dir and plays it locally with notice.
- `HttpRangeSource` body protected by `Mutex<BodyState>`.
- Added `EngineEvent::Notice(String)`.
- `Backend` boxed (`Mock(Box<MockPlayer>)`, `Real(Box<RealPlayer>)`).
- `HttpRangeSource::set_forward_margin` exists for tests only.
- `Config::save` unchanged; tests added for untouched `[jellyfin]` and clamp.

### Post-audit corrections (preserved)
- Server `Id`s now go through `jellyfin::ItemId` validation (deviation 5 overstated sanitization scope).
- No-`Range` fallback no longer blocks engine thread; it uses cancellable worker, honours `cache_dir`, and removes dir on engine exit. Stale-dir sweep runs at startup in every mode.
- Probe `bytes=0-` body is kept as first reader (one request to open/read through).
- Deviation 10 does not fully hold in running app because `App` drains player notice every tick; buffering may remain visible until next notice.
- Cache dir creation is hijack-safe (`create_own_dir`), library walk stops on empty page, JSON bodies are capped.

---

## 5. Drifts

D1
  Cause: unclear-instruction
  Evidence: original manual checklist vs added ignored smoke test `jellyfin::tests::jellyfin_real_server_smoke`.
  Why the plan missed it: it listed manual server checks but did not specify an automatable real-server harness.
  Fix applied: added env-gated ignored smoke test; kept truly visual/ear checks manual.
  Follow-up: none.

D2
  Cause: infeasible
  Evidence: `src/jellyfin/http_source.rs` probe behavior and real-server spike accepting both forms.
  Why the plan missed it: probe body range was over-specified.
  Fix applied: used `bytes=0-` and later reused the body as first reader.
  Follow-up: none.

D3
  Cause: plan-gap
  Evidence: `src/config.rs` Jellyfin config parsing.
  Why the plan missed it: serde enum unknown-variant failure would break whole config load.
  Fix applied: string-level parse with fallback notice.
  Follow-up: none.

D4
  Cause: user-decision
  Evidence: `src/jellyfin/mod.rs` user lookup.
  Why the plan missed it: it treated typoed username as non-fatal; silent wrong-account selection is worse.
  Fix applied: unknown configured user returns explicit error.
  Follow-up: none.

D6
  Cause: plan-gap
  Evidence: library paging loop in `src/jellyfin/mod.rs`.
  Why the plan missed it: malformed mapped item count can differ from page size.
  Fix applied: advance by fixed page size and stop on total/empty page.
  Follow-up: none.

D8
  Cause: plan-gap
  Evidence: `src/jellyfin/cache.rs` bookkeeping and drop/join needs.
  Why the plan missed it: initial sketch omitted extension bookkeeping and thread join ownership.
  Fix applied: map + join handle; stale-entry existence recheck.
  Follow-up: none.

D9
  Cause: plan-gap
  Evidence: `src/player/real.rs` remote start path.
  Why the plan missed it: skip path would churn through all remote tracks for an unfixable cache-dir failure.
  Fix applied: fixed `jellyfin: cache unavailable` error for unavailable cache.
  Follow-up: none.

D10
  Cause: stale-context
  Evidence: app notice drain behavior and post-audit correction.
  Why the plan missed it: it assumed player-local notice clearing would be visible unchanged in running app.
  Fix applied: pinned lifecycle in player and documented post-audit reality.
  Follow-up: owner decision if buffering notice should remain visible through `Started`.

D11
  Cause: plan-gap
  Evidence: engine no-range fallback path.
  Why the plan missed it: plan forbade cache window in stream modes but still needed a safe one-track fallback.
  Fix applied: engine-owned one-file fallback download in temp dir with fixed notice.
  Follow-up: none.

D12
  Cause: infeasible
  Evidence: `HttpRangeSource` must implement `MediaSource` (`Send + Sync`).
  Why the plan missed it: initial field sketch ignored Sync requirement.
  Fix applied: `Mutex<BodyState>`.
  Follow-up: none.

D14
  Cause: convention-conflict
  Evidence: clippy `large_enum_variant` after `RealPlayer` growth.
  Why the plan missed it: did not account for enum size impact.
  Fix applied: boxed backend variants.
  Follow-up: none.

Post-audit
  Cause: plan-gap
  Evidence: post-audit corrections in feature doc; `ItemId` validation, hijack-safe dirs, cancellable fallback, startup sweep, JSON cap.
  Why the plan missed it: initial plan covered main behavior but missed several security/lifecycle hardening cases.
  Fix applied: applied audit fixes and updated AGENTS/code.
  Follow-up: none.
