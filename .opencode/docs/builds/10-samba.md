# Build: 010 — Native SMB shares

**Product doc:** `.opencode/docs/features/10-samba.md`
**Planned:** 2026-10-25 at commit 96da753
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
Let a listener pass an `smb://server/share/path` anywhere a local path works, scan SMB folders into the playlist, and play SMB tracks with the same transport/EQ/gapless behavior as local files.

### 2.2 Read before step 1
- `src/main.rs` — CLI positional handling and load routing.
- `src/app.rs` — prompt submit, load flow, scan polling, notices.
- `src/library/mod.rs` — `is_audio`, `ScanMsg`, scan worker pattern.
- `src/player/mod.rs` — `Track`, `TrackSource`, display/sort behavior.
- `src/player/real.rs` — remote loading, cache window, queueing/gapless.
- `src/audio/engine.rs` — `EngineCmd`, `QueueSource`, load/open/queue flow.
- `src/audio/decoder.rs` — `open_source` / seekable `MediaSource` expectations.
- `src/jellyfin/mod.rs` and `src/jellyfin/cache.rs` — remote-track and rolling-cache pattern to mirror.
- `src/config.rs` — config parsing/save and credential redaction patterns.
- `AGENTS.md` — runtime boundaries, no sound card in normal tests, SMB/Jellyfin notes.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test/module | `cargo test <name>` | exit 0, selected tests pass |
| Run all tests | `cargo test` | exit 0, 0 failed |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| Typecheck or build | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0 |

### 2.4 Conventions
1. The audio callback/UI thread never do network or disk scanning. SMB scan/download/open work runs on worker or engine threads as appropriate.
2. SMB credentials never appear in URLs, notices, errors, logs, or `Debug` output. `SmbClientCfg` redacts password.
3. `smb://` inputs are accepted where local paths are accepted (CLI positional, open/replace prompt, add/append prompt).
4. Cache mode downloads original bytes to a private temp dir and plays local cached files; stream mode uses a seekable SMB source. No server transcoding, no resampling.
5. Jellyfin-only rules remain Jellyfin-only (`is_jellyfin()`); SMB uses `is_smb()` / `TrackSource::Smb` where appropriate.
6. Normal `cargo test` must not open a sound card or touch a real server. Real SMB smokes are `#[ignore]`d and env-gated.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| Clean working tree | `git status --short` | empty output |
| Base is green | `cargo test` | exit 0, 0 failed |
| Jellyfin remote pattern exists | `grep -n "TrackSource::Remote" src/player/mod.rs` | matching line prints |
| Decoder supports source open | `grep -n "open_source" src/audio/decoder.rs` | matching line prints |

## 4. Steps

### Step 0 — Spike the SMB crate and record result
**Covers:** setup / feasibility for AC1-AC9
**Files:**
- edit `.opencode/docs/features/10-samba.md` (or the working plan record) — record spike result
- edit `Cargo.toml` / `Cargo.lock` — add selected dependency

**Do:**
1. Evaluate `smb` (pure Rust) and a `libsmbclient` binding against a real Samba server.
2. Verify connect, recursive listing, positioned read at start/end, file length, `Seek(End)`/backward seek, and a sustained read.
3. Verify `Decoder::open_source` can decode at least one FLAC and one M4A over the SMB source.
4. Select `smb` 0.12.1 with `default-features = false, features = ["multi_threaded", "sign", "encrypt"]` unless the spike proves it unusable.
5. Record the result in the plan doc, including the guest-login spelling constraint and the real-server smoke command.

**Validate:** `cargo check --all-targets 2>&1 | tail -5`
**Expect:** exit 0 with the selected SMB dependency resolved.
**If it fails:** if the chosen crate cannot satisfy positioned reads/seekable source, stop and report; do not invent an SMB client.

### Step 1 — Parse SMB URLs and load inputs
**Covers:** AC1, AC4, AC5
**Files:**
- create `src/smb/mod.rs`
- edit `src/main.rs` — parse CLI positionals through SMB-aware input parser
- edit `src/app.rs` — accept SMB input in prompt and load path

**Do:**
1. Add types:

```rust
pub struct SmbUrl { pub server: String, pub share: String, pub path: String }
pub enum LoadInput { Local(PathBuf), Smb(SmbUrl) }
pub fn parse_load_input(text: &str) -> Result<LoadInput, String>;
```

2. `SmbUrl::parse` trims, matches case-insensitive `smb://`, splits server/share/path, percent-decodes components, rejects empty server/share, `..`, credentials/port/IPv6 authority forms, and normalizes to a canonical form.
3. `SmbUrl::canonical()` returns `smb://server/share[/path]` with no trailing slash.
4. `main.rs` maps CLI args through `parse_load_input`; invalid SMB input exits with a clear error.
5. `app.rs::submit_prompt` tries `parse_load_input` before tilde expansion/exists checks; SMB inputs bypass local exists gate.
6. Add tests for case handling, `%20`, trailing slash, rejection cases, and mixed local+SMB routing.

**Validate:** `cargo test smb:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, SMB parse tests pass.
**If it fails:** check percent-decode order (decode components before `..` validation) and ensure malformed `smb://` handling matches the chosen CLI/prompt behavior.

### Step 2 — Add SMB track identity
**Covers:** AC2, AC3, AC4, AC8, AC9
**Files:**
- edit `src/player/mod.rs` — `TrackSource::Smb`
- edit `src/player/playlist.rs` / `src/player/real.rs` / `src/jellyfin/cache.rs` / any match sites — handle new variant

**Do:**
1. Extend `TrackSource`:

```rust
pub enum TrackSource {
    Local(PathBuf),
    Remote { item_id: String, container: Option<String> },
    Smb { url: SmbUrl },
}
```

2. `display_name()` uses tags first, else SMB file stem; root/empty path falls back safely.
3. `sort_key()/alpha_key()` for SMB uses canonical URL fallback consistent with local path behavior.
4. Add `is_smb()` and keep `is_remote()` true for Jellyfin or SMB. Move Jellyfin-only rules to `is_jellyfin()`.
5. Fix every `match TrackSource` compile error.

**Validate:** `cargo test player:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, player tests pass.
**If it fails:** use compiler errors to find missed match sites; do not make Jellyfin reload/window/bypass depend on SMB.

### Step 3 — Scan SMB shares on worker threads
**Covers:** AC2, AC3, AC4, AC5, AC10
**Files:**
- create `src/smb/scan.rs`
- edit `src/library/mod.rs` — expose/reuse audio-file helpers as needed
- edit `src/app.rs` — start SMB scans, merge results, progress/not-found notices

**Do:**
1. Add `ScanMsg::Failed { reason }` if needed for worker startup errors; keep local scan behavior unchanged.
2. Implement `spawn_smb_scan(url, client_cfg, tx)` on a worker thread. Walk recursively, skip symlinks/reparse points and `._` AppleDouble, include supported audio extensions.
3. Read tags with `Probe::new(reader).guess_file_type()?.read()`; unreadable tags still produce a playable track row.
4. Emit `Progress { found }` every 50 files and final `Done { tracks, skipped }` (or `Failed` on startup/connect/root errors).
5. In app load flow, run local and SMB workers over one channel. Track `scan_pending`. First non-empty `Done` applies requested mode; later non-empty `Done`s append. Refuse new load while pending with `already loading`.
6. Announce SMB loading immediately (`loading… <canonical>`).

**Validate:** `cargo test app:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, app scan/load tests pass.
**If it fails:** check receiver lifetime (`scan_pending`), and ensure mixed local+SMB results are merged rather than replaced.

### Step 4 — SMB config and credential handling
**Covers:** AC5, AC6
**Files:**
- edit `src/config.rs` — `SmbConfig` / `SmbMode`
- edit `src/smb/mod.rs` — `SmbClientCfg`, password resolution, redacted Debug

**Do:**
1. Add:

```rust
pub struct SmbConfig { /* username, password, password_file, domain, mode, cache_ahead, cache_behind, cache_dir, notice */ }
pub enum SmbMode { Cache, Stream }
```

2. Parse unknown mode as `cache` with a notice. `Config::save` must leave `[smb]` untouched.
3. Resolve password as `AMPWIRE_SMB_PASSWORD` > `password_file` (trimmed, relative to config dir) > `password`.
4. `SmbClientCfg` manual `Debug` redacts password. No errors/notices include password.
5. Missing `[smb]` means guest mode is allowed; when connect fails with no config, show `smb: add [smb] credentials to config.toml`.
6. Add tests for precedence, redaction, unknown mode notice, and save preservation.

**Validate:** `cargo test config:: -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, config tests pass.
**If it fails:** ensure save path still round-trips unknown fields and does not print secrets in debug assertions.

### Step 5 — SMB cache mode
**Covers:** AC7, AC9
**Files:**
- create `src/smb/cache.rs`
- edit `src/player/real.rs` — SMB cache window/startup integration
- edit `src/cache_window.rs` or shared helpers as needed

**Do:**
1. Implement SMB rolling cache:

```rust
pub struct SmbRef { pub url: SmbUrl }
pub enum SmbCacheCmd { Window(Vec<SmbRef>), Shutdown }
pub enum SmbCacheEvent { Ready { url: SmbUrl, path: PathBuf }, Failed { url: SmbUrl, error: String } }
```

2. Use private temp dir `ampwire-smb-<pid>` (`0700` on unix), lazy creation on first SMB track, stale sweep in every mode.
3. Download original bytes as `<hash>.<ext>.part`, rename only on complete; never report `.part` ready. Enforce 512 MiB cap. Evict files not wanted.
4. `RealPlayer` computes SMB window from current + upcoming/previous SMB tracks in play order (shuffle respected), using `is_smb()`.
5. `start_smb` loads cached path when ready; otherwise sets buffering/pending and waits for `Ready`. `Failed` uses normal skip path.

**Validate:** `cargo test smb::cache -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, SMB cache tests pass.
**If it fails:** check window filtering excludes Jellyfin tracks and cache dir is removed on drop.

### Step 6 — SMB stream mode
**Covers:** AC8
**Files:**
- create `src/smb/source.rs`
- edit `src/audio/engine.rs` — `LoadSmb`, `QueueSource::Smb`, `SmbSetup`
- edit `src/player/real.rs` — start/queue SMB stream tracks

**Do:**
1. Add a seekable source:

```rust
pub struct SmbFileSource { /* position, len, backend */ }
impl Read + Seek for SmbFileSource { /* positioned reads */ }
impl MediaSource for SmbFileSource { /* seekable, byte_len */ }
```

2. Back it by a `PositionedFile` trait (`smb::File` in production, in-memory bytes in tests).
3. Add engine commands/sources for SMB (`LoadSmb`, `QueueSource::Smb`) and engine-owned `SmbSetup` credentials.
4. Open SMB source on engine thread, emit buffering before blocking open, use larger ring when streaming.
5. Map failures to fixed `smb: ...` errors; do not block UI.

**Validate:** `cargo test smb::source -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, source/decoder tests pass.
**If it fails:** confirm `Seek`/`Read` satisfy symphonia's positioned-read expectations and `byte_len` is correct.

### Step 7 — Gapless and transport integration
**Covers:** AC8, AC9
**Files:**
- edit `src/player/real.rs` — `queue_source`, SMB start/boundary handling
- edit `src/audio/engine.rs` — pre-open SMB queue source

**Do:**
1. Queue SMB tracks: cache mode queues local cached path only when ready; stream mode queues SMB source.
2. On compatible format/rate/channels, engine swaps decoder at boundary; incompatible queued track follows existing held-error/skip path.
3. Every `Load`/`LoadSmb`/`Stop` clears queue.
4. `tick`/boundary logic treats SMB like other sources (clock moves only when played passes boundary).

**Validate:** `cargo test player::real -- --nocapture 2>&1 | tail -10`
**Expect:** exit 0, real-player tests pass.
**If it fails:** inspect queue clear on source change and ensure SMB queue does not use Jellyfin-only bypass/window logic.

### Step 8 — Docs and final hygiene
**Covers:** docs
**Files:**
- edit `README.md`
- edit `AGENTS.md`
- edit `.opencode/docs/features/README.md`
- edit `CHANGELOG.md` (if present/project convention requires)

**Do:**
1. Document `smb://` usage, `[smb]` config, cache/stream modes, and credential safety.
2. Update AGENTS boundaries/runtime notes for `smb/`, SMB cache dir, and SMB engine commands.
3. Mark feature 10 done in features README.
4. Record known gap: guest login real-server verified; password-auth real-server smoke not run.

**Validate:** `grep -n "smb://" README.md && grep -n "ampwire-smb-" AGENTS.md`
**Expect:** both commands print matching lines.
**If it fails:** stop and report the stale doc location.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 3 | `cargo test` | exit 0, 0 failed |
| 4 | `grep -n "ScanMsg::Failed" src/library/mod.rs` | matching line prints |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | SMB parse/load-input tests | `cargo test smb:: -- --nocapture` | pass |
| AC2 | SMB scan worker tests | `cargo test smb::scan -- --nocapture` | pass |
| AC3 | SMB single-file scan/load tests | `cargo test smb::scan -- --nocapture` | pass |
| AC4 | App mixed-load tests | `cargo test app:: -- --nocapture` | pass |
| AC5 | Parser/app error-path tests | `cargo test smb:: -- --nocapture` | pass |
| AC6 | Config redaction/save tests | `cargo test config:: -- --nocapture` | pass |
| AC7 | SMB cache tests | `cargo test smb::cache -- --nocapture` | pass |
| AC8 | SMB source/engine/player tests | `cargo test smb::source -- --nocapture` | pass |
| AC9 | Real-player gapless/queue tests | `cargo test player::real -- --nocapture` | pass |
| AC10 | App re-entrant load test | `cargo test app:: -- --nocapture` | pass |
