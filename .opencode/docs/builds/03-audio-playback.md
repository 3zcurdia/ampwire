# Build: 03 — Real audio playback

**Product doc:** `.opencode/docs/features/03-audio-playback.md`
**Planned:** 2026-10-22 at commit 0fcd518 (retroactive build record)
**Steps:** 8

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
Add real local-file audio playback to Ampwire using symphonia decode, cpal output, and a dedicated engine thread. This gives a local listener working transport controls and automatic track advance while keeping the UI thread non-blocking.

### 2.2 Read before step 1
- `AGENTS.md` — audio architecture, 3-thread model, cpal macOS `!Send` constraint, no-resampling rule, and test conventions.
- `.opencode/docs/architecture.md` — Player/Audio boundaries and `PlayerSnapshot`/`PlayerCommand` rule.
- `src/player/mod.rs` — snapshot/command contracts.
- `src/player/mock.rs` — mock behavior to preserve for demo/dump/tests.
- `src/app.rs` — backend wiring and tick loop.
- `src/main.rs` — session/demo/dump selection.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `cargo test --test golden` | exit 0 |
| Run all tests | `cargo test` | exit 0 |
| Run ignored audio smoke | `cargo test -- --ignored` | exit 0 (requires audio device; human/host dependent) |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| Typecheck or build | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0 |

### 2.4 Conventions
1. **Audio off UI thread.** Decode/output runs on dedicated engine thread; cpal callback does atomics/ring-buffer work only (no alloc/lock/disk).
2. **No resampling.** Open device at track sample rate/channels; unsupported config is a playback error for that track.
3. **UI reads snapshot only.** Real player exposes `PlayerSnapshot`; UI never touches engine internals.
4. **Typed/clear failures.** Bad files/device errors produce notices and skip; fail streak across whole playlist stops playback.
5. **Demo/dump use mock.** `--demo` and `--dump` must not open a real audio device.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| On project repo | `git rev-parse --is-inside-work-tree` | `true` |
| Base compiles | `cargo check --all-targets` | exit 0 |
| Audio fixtures available for tests | `ls tests/fixtures/tone.wav tests/fixtures/tone.flac tests/fixtures/tone.mp3 tests/fixtures/tone_aac.m4a tests/fixtures/tone_alac.m4a` | all five paths listed |

## 4. Steps

### Step 1 — Add audio dependencies and module skeleton
**Covers:** setup
**Files:**
- edit `Cargo.toml`
- edit `src/main.rs`
- create `src/audio/mod.rs`
- create `src/audio/decoder.rs`
- create `src/audio/engine.rs`

**Do:**
1. Add `symphonia` (features `mp3,isomp4,aac,alac,flac,wav,pcm`), `cpal`, and `rtrb`.
2. Add `mod audio;` and declare `decoder`/`engine` submodules.

**Validate:** `cargo check --all-targets`
**Expect:** exit 0
**If it fails:** verify symphonia 0.6 feature names against resolved docs.rs version.

### Step 2 — Implement decoder wrapper
**Covers:** AC1, AC6
**Files:**
- edit `src/audio/decoder.rs`

**Do:**
1. Implement:
   ```rust
   pub struct StreamInfo { pub codec: String, pub lossless: bool, pub sample_rate: u32, pub channels: u16, pub bit_depth: Option<u8>, pub duration: Option<Duration> }
   pub struct Decoder { /* format reader, decoder, track_id, state */ }
   impl Decoder {
       pub fn open(path: &Path) -> Result<Decoder, String>;
       pub fn info(&self) -> &StreamInfo;
       pub fn read(&mut self, out: &mut Vec<f32>) -> Result<bool, String>;
   }
   ```
2. Use symphonia probe/default track/codec selection; decode packets to interleaved `f32`; ignore wrong track packets; skip decode errors; EOF returns `Ok(false)`.
3. Map codec names/`lossless` (FLAC/ALAC/PCM linear range lossless; AAC/MP3 lossy).

**Validate:** `cargo test audio::decoder`
**Expect:** exit 0
**If it fails:** check symphonia 0.6 API differences (`probe()`, `next_packet() -> Option`, `make_audio_decoder`, `copy_to_vec_interleaved`).

### Step 3 — Implement engine thread and cpal output
**Covers:** AC1, AC2, AC6
**Files:**
- edit `src/audio/engine.rs`

**Do:**
1. Implement command/event types:
   ```rust
   pub enum EngineCmd { Load { path: PathBuf }, Pause, Resume, Stop, Shutdown }
   pub enum EngineEvent { Started(StreamInfo), Finished, Error(String) }
   ```
2. `Engine::spawn()` starts one thread that owns cpal device/stream and decoder state. Use `rtrb` ring buffer (~0.5s) between decoder and callback.
3. Callback behavior: if paused output silence without popping; otherwise pop samples; never alloc/lock/do I/O. Engine thread pre-fills before `play()`, refills on loop, emits `Finished` only after EOF and buffer drained.
4. Unsupported rate/channel config returns error (`device cannot play ...`).

**Validate:** `cargo test audio::engine -- --nocapture`
**Expect:** exit 0 for non-device unit tests (device smoke may be ignored)
**If it fails:** ensure stream is created/dropped only on engine thread (macOS `!Send`).

### Step 4 — Add PlayOrder
**Covers:** AC3, AC4, AC5
**Files:**
- create `src/player/order.rs`
- edit `src/player/mod.rs`

**Do:**
1. Implement `PlayOrder` with ordered/shuffle permutation logic: `new`, `rebuild`, `next`, `prev`, `jump_to`, `upcoming`, `previous`.
2. Shuffle builds full permutation with current first; repeat reshuffles at exhaustion and avoids same-first track when possible.

**Validate:** `cargo test player::order`
**Expect:** exit 0
**If it fails:** test `len == 0/1`, repeat exhaustion, and prev history.

### Step 5 — Implement RealPlayer backend
**Covers:** AC1, AC2, AC3, AC4, AC5, AC6, AC8
**Files:**
- create `src/player/real.rs`
- edit `src/player/mod.rs`

**Do:**
1. Implement `RealPlayer` owning `Playlist`, `Engine`, `PlayOrder`, transport state, format, notice, fail streak.
2. Map `PlayerCommand`s to engine commands. `Prev` restarts previous track (plan 04 adds >3s restart rule; leave comment).
3. On `Started`, update format (`bit_perfect` from lossless). On `Finished`, advance by order. On `Error`, set notice, increment fail streak, advance or stop with `no playable tracks`.
4. Snapshot returns zero position and zero spectrum/peaks (live sync deferred).

**Validate:** `cargo test player::real`
**Expect:** exit 0
**If it fails:** ensure ReplaceTracks on empty session can start playback and RemoveTrack(current) stops engine.

### Step 6 — Wire Backend selection in App/main
**Covers:** AC1, AC7
**Files:**
- edit `src/app.rs`
- edit `src/main.rs`

**Do:**
1. Introduce `Backend::{Mock, Real}` with common methods (`handle/tick/snapshot/take_notice`).
2. Normal session uses `Real`; `--demo`/`--dump` and deterministic test constructors keep `Mock`.
3. Poll real-player notices in `App::tick` into UI notice.

**Validate:** `cargo test app:: && cargo test --test golden`
**Expect:** exit 0
**If it fails:** avoid changing demo/dump constructors used by golden tests.

### Step 7 — Add/commit fixtures and end-to-end checks
**Covers:** AC1, AC6
**Files:**
- create `tests/fixtures/tone.wav`
- create `tests/fixtures/tone.flac`
- create `tests/fixtures/tone.mp3`
- create `tests/fixtures/tone_aac.m4a`
- create `tests/fixtures/tone_alac.m4a`

**Do:**
1. Add tiny 0.5s 44.1kHz stereo 440Hz fixtures for wav/flac/mp3/aac/alac.
2. Add decoder tests for open/read/info and invalid-file error.
3. Add ignored real-device smoke test (`#[ignore]`) for end-to-end play.

**Validate:** `cargo test audio::decoder && cargo test -- --ignored`
**Expect:** decoder tests pass; ignored smoke passes on a machine with an audio device
**If it fails:** do not run ignored smoke in CI/headless contexts; report device availability.

### Step 8 — Docs and full checks
**Covers:** docs
**Files:**
- edit `README.md`
- edit `AGENTS.md`

**Do:**
1. Update README status/keys/ALSA Linux note.
2. Update AGENTS audio stack and 3-thread model description.

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0
**If it fails:** fix issues without weakening tests or changing golden expectations.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo check --all-targets` | exit 0 |
| 3 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 4 | `cargo test` | exit 0 |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | ignored real-engine smoke test | `cargo test -- --ignored` | exit 0 on audio-capable host |
| AC2 | real-player state machine tests | `cargo test player::real` | exit 0 |
| AC3 | finished-track/repeat tests | `cargo test player::real && cargo test player::order` | exit 0 |
| AC4 | ordered play-order tests | `cargo test player::order` | exit 0 |
| AC5 | shuffle play-order tests | `cargo test player::order` | exit 0 |
| AC6 | decoder invalid-file + real-player error tests | `cargo test audio::decoder && cargo test player::real` | exit 0 |
| AC7 | golden/demo path unchanged | `cargo test --test golden` | exit 0 |
| AC8 | snapshot/golden unchanged behavior | `cargo test player::real && cargo test --test golden` | exit 0 |

## 6. Legacy deviation notes

The original plan recorded these implementation deviations (preserved for factual history):

1. symphonia resolved to 0.6.1; decoder adapted to `probe()`, `next_packet() -> Option`, `make_audio_decoder`/`AudioDecoderOptions`, and `copy_to_vec_interleaved::<f32>()`.
2. `App::new(..., demo)` kept mock for both values to avoid breaking existing tests; only `App::new_session` uses real backend.
3. `tone.wav` was 88 KB (larger than the "<30 KB" guideline) to preserve the 0.5s duration needed by tests.
4. `bit_perfect` was derived from `lossless` (no `lossless` field in `FormatInfo`).
5. rtrb 0.4 feed used `push_partial_slice` with pending remainder to avoid dropping samples.
6. AAC sample-count tolerance widened to ±8% due to isomp4 priming/frame behavior.
7. `Load` clears pause flag behavior was handled explicitly; engine loop sleeps 5ms; ALAC may omit bit depth; `MockPlayer::empty()` became test-only; `PlayOrder` used `usize::MAX` sentinel and some methods were temporarily dead_code until later plans.

Post-audit change preserved: shuffle edits patch the permutation (`appended/removed/swapped`) instead of rebuilding on every mutation; toggles/replace/clear still rebuild.
