# Build: 008 — Jellyfin library and playback

**Product doc:** `.opencode/docs/features/08-jellyfin.md`
**Planned:** 2026-10-23 at commit f68124c
**Steps:** 9

---

## 1. Rules for the executor

Copy this section verbatim into every build doc.

1. Do the steps in §4 in order, one at a time. Do not skip, reorder or merge
   steps.
2. Do exactly what a step says. Do not add files, dependencies, refactors or
   improvements that the step does not name.
3. Change only the files that the step lists under **Files**.
4. When a step has tests, write the tests first.
5. After each step, run its **Validate** command and paste the last lines of
   its output.
6. The step passes only when the output matches **Expect**. Any other result
   is a fail.
7. On a fail, read **If it fails**, fix the code you wrote in this step, and
   validate again. After 3 failed attempts, stop and report.
8. To get a pass, never rename or delete a test, weaken an assertion, edit a
   **Validate** command, or change a name or signature that this doc writes
   out.
9. Stop and report, without guessing, when: an instruction is unclear; an
   instruction conflicts with the code you find; a file, function, column or
   route that the step expects does not exist; a step needs a file or a
   dependency it does not list; a validation fails 3 times; a step asks for a
   human check.
10. A report gives: the step number, the instruction, what you found (file and
    line, or the command output), and the smallest change that would fix it.
    Then wait for the user.
11. Function bodies are the only thing you design. Keep them short, readable
    top to bottom, and in the style of the files in §2.2.

## 2. Context

### 2.1 Goal
Let a listener load a Jellyfin music library into Ampwire and play server tracks through the existing player, with cache and stream modes, without exposing credentials or blocking the UI.

### 2.2 Read before step 1
- `src/player/mod.rs` — `Track`, `TrackSource`, playlist-facing types.
- `src/player/playlist.rs` — `append_in_order`, removal behavior.
- `src/player/real.rs` — playback loading, remote state, queue behavior.
- `src/audio/engine.rs` — engine command/event flow and decode/open behavior.
- `src/audio/decoder.rs` — `open_source` support for seekable media sources.
- `src/audio/dsp.rs` and EQ wiring — `eq_bypass` / bit-perfect interaction.
- `src/app.rs` — key handling, notices, background message polling.
- `src/config.rs` — config load/save patterns and redaction.
- `AGENTS.md` — runtime boundaries, credential rules, no sound card in normal tests.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test/module | `cargo test <name>` | exit 0, selected tests pass |
| Run all tests | `cargo test` | exit 0, 0 failed |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| Typecheck or build | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0 |

### 2.4 Conventions
1. API key lives only in Jellyfin client/config resolution and is sent only as `Authorization: MediaBrowser Token="..."` header. Never put it in URLs, notices, errors, logs, or `Debug`.
2. Network and download work run on worker threads; engine/UI threads must not block on library paging or full downloads.
3. Jellyfin tracks use original bytes (`static=true`); no server-side transcoding and no resampling.
4. `Track`/engine failures use typed errors (`PlayError`) rather than string matching.
5. Normal `cargo test` must not open a sound card or touch a real server. Real Jellyfin smoke is `#[ignore]`d and env-gated.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| Clean working tree | `git status --short` | empty output |
| Base is green | `cargo test` | exit 0, 0 failed |
| Decoder can open sources | `grep -n "open_source" src/audio/decoder.rs` | matching line prints |
| Engine exists | `grep -n "pub enum EngineCmd" src/audio/engine.rs` | matching line prints |

## 4. Steps

### Step 0 — Verify real-server range support
**Covers:** setup / feasibility for AC6, AC7
**Files:**
- edit `.opencode/docs/features/08-jellyfin.md` — record spike result

**Do:**
1. Against a real Jellyfin server, request `GET /Audio/{id}/stream?static=true` with `Range: bytes=0-1` and auth header.
2. Record status/headers. If server returns `206` with `Content-Range` and `Accept-Ranges: bytes`, enable `stream` and `stream_pure`.
3. If server returns `200` whole body, keep `cache` mode and make stream modes fall back safely with notice.
4. Record result in the feature/plan record.

**Validate:** `grep -n "Spike result" .opencode/docs/features/08-jellyfin.md`
**Expect:** matching line prints and the section records the observed server response.
**If it fails:** stop and report; do not implement stream modes without a recorded range-support decision.

### Step 1 — Add remote track identity
**Covers:** AC1, AC4, AC5, AC6
**Files:**
- edit `src/player/mod.rs` — extend `TrackSource`
- edit all affected match sites

**Do:**
1. Extend source enum:

```rust
pub enum TrackSource {
    Local(PathBuf),
    Remote { item_id: String, container: Option<String> },
    Smb { url: SmbUrl }, // if already present in later codebase; keep variant shape compatible
}
```

2. Map Jellyfin item fields to `Track` (artist, title, duration from ticks, bitrate from media source, container).
3. Add `is_jellyfin()` / remote helpers as needed so Jellyfin-only rules do not affect SMB.
4. Fix all `match` sites.

**Validate:** `cargo test player:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, player tests pass.
**If it fails:** fix only missing match arms/field mappings.

### Step 2 — Implement Jellyfin client and paged library load
**Covers:** AC1, AC2, AC3, AC9
**Files:**
- create `src/jellyfin/mod.rs`
- create `src/jellyfin/test_server.rs` (test support)
- edit `src/main.rs` — declare module

**Do:**
1. Add client:

```rust
pub struct Client { /* base, key, agent */ }
impl Client {
    pub fn new(cfg: &JellyfinConfig) -> Result<Self, String>;
    pub fn user_id(&self, name: Option<&str>) -> Result<String, String>;
    pub fn page(&self, user_id: &str, start: usize, limit: usize) -> Result<(Vec<Track>, usize), String>;
}
```

2. Use auth header `Authorization: MediaBrowser Token="..."` on every request. Never include key in URL/query.
3. Validate/sanitize server item IDs before URL/path/cache use (`ItemId`).
4. `spawn_library_load` pages by fixed page size (500), emits `Page/Done/Error`, stops on total or empty page.
5. Map errors to fixed strings (`jellyfin: cannot reach server`, `jellyfin: invalid API key`, `jellyfin: HTTP <code>`).

**Validate:** `cargo test jellyfin:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, Jellyfin tests pass.
**If it fails:** inspect JSON field names (`PascalCase`) and ensure no error string contains key/URL query.

### Step 3 — Add playlist operations for remote reload
**Covers:** AC1, AC4
**Files:**
- edit `src/player/playlist.rs`
- edit `src/player/real.rs` / command handling as needed

**Do:**
1. Add `Playlist::remove_where(...)` (or equivalent) that keeps current index consistent.
2. Add `PlayerCommand::RemoveRemote` and `PlayerCommand::AppendInOrder(Vec<Track>)`.
3. Ensure reload removes existing Jellyfin tracks before first new page append; keep server order.

**Validate:** `cargo test playlist -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, playlist tests pass.
**If it fails:** check current-track removal behavior and ensure append-in-order does not sort.

### Step 4 — Wire the `j` action and app polling
**Covers:** AC1, AC2, AC3, AC4
**Files:**
- edit `src/action.rs`
- edit `src/keymap.rs`
- edit `src/app.rs`
- edit `README.md`

**Do:**
1. Add global `Action::LoadJellyfin` bound to `j`.
2. On `j`: missing/incomplete config => notice `jellyfin: add [jellyfin] url and api_key to config.toml`; already loading => `jellyfin: already loading`.
3. Poll worker messages in `tick`: first page triggers one `RemoveRemote` then `AppendInOrder`; progress notice shows `jellyfin: loading {loaded}/{total}`; done/error notices as specified.
4. Keep UI responsive while loading.

**Validate:** `cargo test app:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, app tests pass.
**If it fails:** ensure poll does not block and first-page removal happens only once per load.

### Step 5 — Implement cache mode rolling window
**Covers:** AC5, AC9, AC10
**Files:**
- create `src/jellyfin/cache.rs`
- edit `src/player/real.rs`
- edit `src/config.rs` (jellyfin cache settings)

**Do:**
1. Add cache manager with downloader thread:

```rust
pub struct Cache { /* tx, rx, dir, ready */ }
pub enum CacheCmd { Window(Vec<RemoteRef>), Shutdown }
pub enum CacheEvent { Ready { item_id: String, path: PathBuf }, Failed { item_id: String, error: String } }
```

2. Create private `ampwire-jellyfin-<pid>` dir (`0700` unix), sweep stale dirs in every mode, never adopt existing dir.
3. Download to `<id>.part`, rename only on complete, refuse oversize, evict files outside wanted window.
4. Compute window as current remote + next/previous remote tracks in play order (`cache_ahead/cache_behind`, clamped).
5. Play ready cached path as local `Load`; missing path shows buffering and waits for ready event.

**Validate:** `cargo test jellyfin::cache -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, cache tests pass.
**If it fails:** check `.part` never reported ready and stale sweep only touches `ampwire-jellyfin-*` pattern.

### Step 6 — Implement stream and stream_pure modes
**Covers:** AC6, AC7, AC8, AC9
**Files:**
- create `src/jellyfin/http_source.rs`
- edit `src/audio/engine.rs` — remote load/buffering/fallback handling
- edit `src/audio/decoder.rs` — open source path as needed
- edit `src/audio/dsp.rs` / player EQ wiring — `eq_bypass`
- edit `src/player/real.rs` — mode selection

**Do:**
1. Implement seekable HTTP range source over original stream endpoint. Probe range support; if `200` fallback needed, download one track safely and play local fallback with notice.
2. Add engine remote-load path and `Buffering`/`Notice` events as needed.
3. Use larger ring for streaming reads (about 2 seconds) to absorb hiccups.
4. Add `eq_bypass` for `stream_pure` remote playback; bit-perfect/flat-EQ behavior remains correct.
5. Keep credentials out of source/URL/debug.

**Validate:** `cargo test jellyfin::http_source -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, HTTP source tests pass.
**If it fails:** ensure source is `Send + Sync`, seek updates cursor correctly, and no-range fallback does not block UI thread.

### Step 7 — Tests and real-server smoke hook
**Covers:** AC1-AC10
**Files:**
- edit `src/jellyfin/mod.rs` tests
- edit `src/jellyfin/cache.rs` tests
- edit `src/jellyfin/http_source.rs` tests
- edit `src/app.rs` / `src/player/real.rs` / `src/audio/dsp.rs` tests

**Do:**
1. Add mock HTTP server tests for auth header, no key in URL, paging, 401 mapping, range reads, and 200 fallback.
2. Add cache tests for window order, eviction, `.part` handling, size cap, and stale sweep.
3. Add `stream_pure`/EQ bypass tests.
4. Add ignored env-gated real-server smoke test for library/cache/range/decode/engine playback when credentials are provided.

**Validate:** `cargo test jellyfin -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, Jellyfin tests pass.
**If it fails:** do not weaken assertions; fix the specific behavior or report environment constraint for ignored smoke.

### Step 8 — Docs and hygiene
**Covers:** docs
**Files:**
- edit `README.md`
- edit `AGENTS.md`
- edit `.opencode/docs/features/README.md`
- edit `CHANGELOG.md` (if project convention requires)

**Do:**
1. Document `[jellyfin]` config, `j` key, modes, cache location/cleanup, and `chmod 600` recommendation.
2. Update AGENTS boundaries for `jellyfin/` and credential/cache rules.
3. Mark feature 08 done in features index.
4. Note known stream-mode blocking-read limitation.

**Validate:** `grep -n "jellyfin" README.md | head -n 5 && grep -n "jellyfin/" AGENTS.md | head -n 5`
**Expect:** both commands print matching lines.
**If it fails:** stop and report which doc is missing the Jellyfin section.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 3 | `cargo test` | exit 0, 0 failed |
| 4 | `cargo test -- --ignored jellyfin_real_server_smoke` (only when env vars are set) | pass or skip by environment; no code changes |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | Jellyfin paging/app load tests | `cargo test jellyfin:: -- --nocapture` | pass |
| AC2 | Worker/polling app tests | `cargo test app:: -- --nocapture` | pass |
| AC3 | Missing config app test | `cargo test app:: -- --nocapture` | pass |
| AC4 | Reload removes remote tracks test | `cargo test app:: -- --nocapture` | pass |
| AC5 | Cache window/download tests | `cargo test jellyfin::cache -- --nocapture` | pass |
| AC6 | Range source/remote load tests | `cargo test jellyfin::http_source -- --nocapture` | pass |
| AC7 | No-range fallback test | `cargo test jellyfin:: -- --nocapture` | pass |
| AC8 | EQ bypass/stream_pure tests | `cargo test dsp -- --nocapture` | pass |
| AC9 | Auth header/redaction/save tests | `cargo test jellyfin:: -- --nocapture` | pass |
| AC10 | Temp dir sweep/drop tests | `cargo test jellyfin::cache -- --nocapture` | pass |
