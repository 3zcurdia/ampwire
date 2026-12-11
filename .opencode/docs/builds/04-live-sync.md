# Build: 04 — Live timer, seeking, and spectrum sync

**Product doc:** `.opencode/docs/features/04-live-sync.md`
**Planned:** 2026-10-23 at commit f4d2566 (retroactive build record)
**Steps:** 7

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
Make the clock, seek bar, and spectrum reflect real audio playback by using a frame-played counter and a mono sample tap from the audio callback. This gives a local listener truthful timing and responsive visuals.

### 2.2 Read before step 1
- `AGENTS.md` — sync/gapless/DSP rules: clock is frames played; callback counts whole frames only; FFT runs on UI thread; tap shows shaped signal later but in this phase is pre-gain.
- `.opencode/docs/architecture.md` — Audio and Player boundaries.
- `src/audio/engine.rs` — engine command/event/callback structure.
- `src/audio/decoder.rs` — decoder open/read behavior.
- `src/player/real.rs` — real player state machine and snapshot source.
- `src/ui/widgets/spectrum.rs` — spectrum rendering/resampling behavior.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `cargo test --test golden` | exit 0 |
| Run all tests | `cargo test` | exit 0 |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| Typecheck or build | `cargo check --all-targets` | exit 0 |
| Format check | `cargo fmt --check` | exit 0 |

### 2.4 Conventions
1. **Frame clock, not wall clock.** Position is derived from frames actually popped by callback plus start offset.
2. **Callback stays real-time safe.** No allocations, locks, or I/O in callback; only atomics and ring buffers.
3. **FFT on UI thread.** Analyzer runs in `RealPlayer`/tick path, never in callback.
4. **Seek reload is acceptable.** Seek reloads stream at offset; unsupported seek falls back safely with notice.
5. **Paused/stopped semantics.** Paused freezes clock and decays bars; stopped zeroes bars and position.

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| On project repo | `git rev-parse --is-inside-work-tree` | `true` |
| Base compiles | `cargo check --all-targets` | exit 0 |
| Decoder fixtures exist | `ls tests/fixtures/tone.wav tests/fixtures/tone.flac` | files listed |

## 4. Steps

### Step 1 — Add playback handle and frame counter
**Covers:** AC1, AC2, AC3
**Files:**
- edit `src/audio/engine.rs`
- edit `src/player/real.rs`

**Do:**
1. Add `PlaybackHandle` carrying at least: played-frame atomic counter, sample rate, start offset, and tap consumer.
2. Change engine start/event flow so `Started` provides stream info plus handle.
3. In the callback, count only frames actually popped (whole frames) into the atomic counter. Do not count padded silence. Paused callback must not advance the counter.
4. In `RealPlayer`, compute position from handle start offset + played frames / sample rate; clamp to known duration.

**Validate:** `cargo test audio::engine && cargo test player::real`
**Expect:** exit 0
**If it fails:** confirm the counter increments only on real popped frames and not on pause/underrun padding.

### Step 2 — Add mono sample tap
**Covers:** AC6
**Files:**
- edit `src/audio/engine.rs`
- edit `src/player/real.rs`

**Do:**
1. Create a second `rtrb` ring buffer for mono spectrum tap samples.
2. In callback, after writing a real output frame, push one mono sample (`(L+R)/2` or channel 0) with non-blocking `push(...).ok()`; drop when full.
3. Expose tap consumer via `PlaybackHandle` and drain it in `RealPlayer::tick`.

**Validate:** `cargo test audio::engine`
**Expect:** exit 0
**If it fails:** ensure tap push never blocks and never runs when only silence padding was emitted.

### Step 3 — Add seek-capable decoder/engine load
**Covers:** AC4, AC5, AC7
**Files:**
- edit `src/audio/decoder.rs`
- edit `src/audio/engine.rs`
- edit `src/player/real.rs`

**Do:**
1. Add `Decoder::open_at(path, start: Duration)` (or fold `open` into `open_at(path, ZERO)`). Seek using symphonia accurate time seek and reset decoder.
2. Use first decoded packet timestamp as the effective start offset when available (refine seek result).
3. Extend engine load command to include `start: Duration`.
4. In `RealPlayer`, implement `SeekBy` for Playing/Paused only: clamp target to `[0, duration-1s]` when known; reload at target; if paused, reassert pause after load.
5. Update `Prev`: if position > 3s, reload same track at 0; otherwise go to previous track.
6. Map unsupported seek to notice `seek not supported for this file` and restart same track at 0 (not a fail-streak skip).

**Validate:** `cargo test audio::decoder && cargo test player::real`
**Expect:** exit 0
**If it fails:** make sure pending-start offset prevents position flash/double-seek race while load is in flight.

### Step 4 — Add Analyzer (FFT bands)
**Covers:** AC6
**Files:**
- create `src/audio/analysis.rs`
- edit `src/audio/mod.rs`

**Do:**
1. Implement:
   ```rust
   pub const BANDS: usize = 32;
   pub struct Analyzer { /* fft plan, hann window, 2048-sample ring, band edges, scratch */ }
   impl Analyzer {
       pub fn new() -> Self;
       pub fn push(&mut self, samples: &[f32]);
       pub fn bands(&mut self, sample_rate: u32, out: &mut [f32; BANDS]);
   }
   ```
2. Use 2048-point Hann-window FFT, mono samples, 32 log-spaced bands from 40 Hz to `min(16000, 0.45 * sample_rate)`. Map magnitude to dB range -60..0 => 0.0..1.0.

**Validate:** `cargo test audio::analysis`
**Expect:** exit 0
**If it fails:** verify band-edge bin selection for low/high sample rates (48k/96k) and avoid NaN on silence.

### Step 5 — Wire analyzer smoothing into RealPlayer snapshot
**Covers:** AC2, AC3, AC6
**Files:**
- edit `src/player/real.rs`
- edit `src/player/mod.rs` (if snapshot/docs/types need adjustment)

**Do:**
1. Drain tap samples into analyzer during tick when playing.
2. Apply smoothing: instant attack, release factor matching mock (`~0.45`), peak fall (`~0.06`). Paused decays (`*0.75`), stopped clears.
3. Expose 32-band spectrum/peaks in snapshot.

**Validate:** `cargo test player::real && cargo test ui::`
**Expect:** exit 0
**If it fails:** ensure spectrum widget handles 32 bins (resample to columns) without assuming 24.

### Step 6 — Duration/metadata sync and UI checks
**Covers:** AC1, AC4
**Files:**
- edit `src/player/playlist.rs`
- edit `src/player/real.rs`
- edit `src/ui/player.rs` (only if needed)
- edit `src/ui/widgets/spectrum.rs` (only if needed)

**Do:**
1. When `Started` reports a trustworthy decoder duration, update playlist track duration when missing or materially different.
2. Keep seek/remaining-time display consistent with updated duration.
3. Add/keep regression test proving spectrum widget renders 32 bins across wide panel.

**Validate:** `cargo test player:: && cargo test ui::`
**Expect:** exit 0
**If it fails:** avoid changing golden mock behavior; only adjust real-player/spectrum handling.

### Step 7 — Docs and full checks
**Covers:** docs
**Files:**
- edit `README.md`
- edit `AGENTS.md`

**Do:**
1. Update README status to mention live clock/seek/spectrum.
2. Update AGENTS notes for frame-played clock and callback tap/FFT placement.

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0
**If it fails:** fix without weakening tests; report if a failure is caused by missing audio device for ignored tests.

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
| AC1 | frame-clock position tests | `cargo test player::real && cargo test audio::engine` | exit 0 |
| AC2 | paused freeze/decay tests | `cargo test player::real && cargo test audio::engine` | exit 0 |
| AC3 | stopped clears position/spectrum tests | `cargo test player::real` | exit 0 |
| AC4 | seek and paused-seek tests | `cargo test player::real && cargo test audio::decoder` | exit 0 |
| AC5 | Prev > 3s restart test | `cargo test player::real` | exit 0 |
| AC6 | analyzer and spectrum widget tests | `cargo test audio::analysis && cargo test ui::` | exit 0 |
| AC7 | unsupported-seek fallback tests | `cargo test audio::decoder && cargo test player::real` | exit 0 |

## 6. Legacy deviation notes

The original plan recorded these implementation deviations (preserved for factual history):

1. Start offset was refined from the first decoded packet PTS (not only seek target/actual_ts) to keep clock accurate on compressed formats.
2. Engine load no longer reset pause flag unexpectedly; every load re-asserted Pause/Resume as needed so paused seek stayed paused and next track after pause did not start muted.
3. `RealPlayer` kept a `pending_start` offset while a load was in flight to avoid 0:00 flash/double-seek race.
4. Unsupported seek mapped to a clean error path (`seek not supported`) that restarts same track at 0 and does not count as fail-streak skip.
5. `Decoder::open` folded into `open_at(path, Duration::ZERO)`.
6. Seek tolerance tests used invariant-based assertions for compressed fixtures (never starts after target; offset+decoded ≈ full duration), while WAV kept tight ratio.
7. `Analyzer` was boxed inside `RealPlayer` to avoid large enum variant.
8. Spectrum widget already resampled 32 bins; a regression test was added.
9. Extra tests added for callback fill behavior, seek-while-stopped no-op, double-seek before `Started`, and duration override.

Manual checks (ear/stopwatch) remained human-only; ignored real-device smoke passed on the implementation machine.
