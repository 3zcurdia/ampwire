# Build: 009 — Gapless playback

**Product doc:** `.opencode/docs/features/09-gapless.md`
**Planned:** 2026-10-23 at commit 5c633f2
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
Make adjacent same-format tracks play continuously by pre-opening the next decoder and switching inside the same running audio stream. The UI must switch track metadata only when the audio boundary is actually crossed, and incompatible tracks must fall back to the existing reopen path.

### 2.2 Read before step 1
- `src/audio/engine.rs` — engine thread owns cpal stream, ring, feeder/decoder loop, and command handling.
- `src/audio/decoder.rs` — decoder open/seek/read behavior and symphonia gapless defaults.
- `src/player/real.rs` — owns play order, clock base, queue maintenance, boundary handling, and stream-pure bypass.
- `src/player/order.rs` — source of next-track selection.
- `AGENTS.md` — gapless rules: same format only, cursor follows audio, no resampling, callback RT-safe.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `cargo test --test cli` | exit 0 |
| Run one unit test | `cargo test <module>::<name>` | exit 0 |
| Run all tests | `cargo test` | exit 0, no failures |
| Format check | `cargo fmt --check` | exit 0 |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| Typecheck/build | `cargo check --all-targets` | exit 0 |

### 2.4 Conventions
1. **Gapless only at equal formats.** Same sample rate and channels only; otherwise use normal reopen/load path.
2. **Clock is frames played.** `played` counts frames actually delivered; boundary crossing is based on played frames.
3. **Cursor follows audio.** Move current track only when `played >= boundary`, never on `Advanced` arrival.
4. **Engine thread owns stream/device.** cpal stream remains on engine thread; callback stays atomics/ring buffers only.
5. **One decode path.** Local/cache/HTTP/SMB sources all decode through the same decoder pipeline.
6. **Errors are values.** Keep `PlayError`/typed paths; no text matching.

## 3. Preconditions

| Check | Command | Expect |
| --- | --- | --- |
| Working tree is known | `git status --short` | output reviewed |
| Base compiles | `cargo check --all-targets` | exit 0 |
| Base tests are green | `cargo test` | exit 0 |
| Goldens exist | `ls tests/golden` | 5 golden files present |

## 4. Steps

### Step 1 — Cache device/config discovery
**Covers:** AC6
**Files:**
- edit `src/audio/engine.rs` — add cached device/config lookup

**Do:**
1. Add a small cache for the selected output device and supported output configs on the engine thread.
2. Reuse cached config lookup across starts/loads when safe.
3. Invalidate cache on device/config error or miss so the next attempt re-queries.
4. Add a pure/unit seam test (counter-based cache test) proving two lookups reuse one query and invalidation re-queries.

**Validate:** `cargo test engine::`
**Expect:** exit 0.
**If it fails:** ensure cache invalidation happens on error paths and does not hide a real device change.

### Step 2 — Add queue commands and pre-open next decoder
**Covers:** AC1, AC3, AC4, AC7
**Files:**
- edit `src/audio/engine.rs` — add `Queue`/`Unqueue` handling and queued decoder state
- edit `src/audio/decoder.rs` — only if needed for pre-open support (prefer no change)

**Do:**
1. Add engine commands for queueing and unqueueing the next source. Include the source, start offset, and `eq_bypass` flag needed at the boundary.
2. Introduce an engine-owned queued-source representation (local path or remote stream source) so audio does not depend on player playlist types.
3. On `Queue`, pre-open the decoder on the engine thread but do not decode into the ring yet. If the source is incompatible or cannot be queued safely (for example no-range remote queue case), drop the queue without regressing normal playback.
4. On `Load`, `LoadRemote`, `LoadSmb`, `Stop`, or `Unqueue`, drop any queued decoder.

```rust
pub enum EngineCmd {
    // existing variants...
    Queue { source: QueueSource, start: Duration, eq_bypass: bool },
    Unqueue,
}

pub enum QueueSource {
    Local(PathBuf),
    Remote { item_id: jellyfin::ItemId, container: Option<String> },
    Smb { url: smb::SmbUrl },
}
```

**Validate:** `cargo test engine::`
**Expect:** exit 0.
**If it fails:** confirm queue pre-open does not block UI thread and stale queue is cleared by load/stop/unqueue.

### Step 3 — Switch decoders at EOF inside same stream
**Covers:** AC1, AC3, AC7
**Files:**
- edit `src/audio/engine.rs` — feeder/playing switch logic

**Do:**
1. When current decoder returns EOF and a compatible queued decoder exists, swap to the queued decoder and continue feeding the same ring/stream/DSP in the same playback session.
2. Record the boundary as frames pushed so far before emitting advance information.
3. If no compatible queued decoder exists, keep existing EOF drain/finished behavior.
4. Hold/report queued-open failures through the normal error path at the point they affect playback; do not silently skip a playable fallback case.

**Validate:** `cargo test engine::`
**Expect:** exit 0.
**If it fails:** ensure switch happens only on compatible format and queued decoder state is consumed exactly once.

### Step 4 — Emit boundary/advance events and move cursor on boundary
**Covers:** AC1, AC2, AC5
**Files:**
- edit `src/audio/engine.rs` — add boundary in playback handle and `Advanced(StreamInfo)` event
- edit `src/player/real.rs` — handle boundary crossing and advance

**Do:**
1. Add a shared boundary marker (`AtomicU64`, with a clear "no boundary" sentinel) to the playback handle.
2. Emit `EngineEvent::Advanced(StreamInfo)` when the decoder switch happens.
3. In `RealPlayer`, store track base frame/start offset; compute position as `track_start_offset + (played - track_base) / rate`.
4. Move current track/format/clock base only when `played >= boundary`. Do not move on `Advanced` receipt alone.

**Validate:** `cargo test player:: && cargo test engine::`
**Expect:** exit 0.
**If it fails:** verify boundary uses frames actually pushed/played and UI does not advance early.

### Step 5 — Maintain queue from real player
**Covers:** AC1, AC3, AC4, AC5
**Files:**
- edit `src/player/real.rs` — queue after started/advanced and on order changes

**Do:**
1. After `Started` and after boundary crossing/advance handling, queue `order.upcoming(1)` when it is eligible.
2. Re-queue or unqueue on order-affecting actions (next/prev/play track, shuffle/repeat toggle, playlist edits, replace/clear).
3. Do not queue end-of-order cases with no repeat, or wrap cases where next track is not truly known/safe to pre-open.
4. For cache-mode remote tracks, queue only when the local cached file is ready; otherwise let normal buffering/load path handle it.
5. Set EQ bypass for the queued track according to stream-pure rules; keep load-path bypass for non-gapless transitions.

**Validate:** `cargo test player::`
**Expect:** exit 0.
**If it fails:** check order invalidation paths and ensure stale queue is dropped before new queue is sent.

### Step 6 — Tests for contiguous switch and control behavior
**Covers:** AC1, AC2, AC3, AC4, AC7
**Files:**
- edit `src/audio/engine.rs` tests
- edit `src/player/real.rs` tests

**Do:**
1. Add a feed-level test proving two same-format decoders switch with no gap (A last frame immediately followed by B first frame).
2. Add tests for incompatible next track (no switch, normal finish), stop/unqueue dropping queue, order change re-queue behavior, and boundary-driven cursor movement.
3. Add/keep ignored hardware smoke test for two tones back-to-back through one stream; do not make default `cargo test` open audio devices.

**Validate:** `cargo test engine:: && cargo test player::`
**Expect:** exit 0.
**If it fails:** inspect boundary sentinel handling and queue invalidation on order changes.

### Step 7 — Final verification and docs
**Covers:** AC1, AC2, AC3, AC4, AC5, AC6, AC7
**Files:**
- edit `README.md` — note gapless between same-format tracks
- edit `AGENTS.md` — keep gapless engine description accurate

**Do:**
1. Update README status/behavior text for gapless.
2. Update AGENTS.md gapless notes only where needed to match actual behavior.
3. Run all required checks.

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0; no golden changes unless intentionally regenerated.
**If it fails:** stop and report.

### Step 8 — Manual hardware confidence check
**Covers:** AC1, AC2
**Files:**
- no code changes

**Do:**
1. Run ignored device smokes on a machine with audio output when available.
2. Confirm two adjacent same-format tracks play continuously and metadata switches at the heard boundary.

**Validate:** `cargo test -- --ignored`
**Expect:** ignored device smokes pass on a properly configured machine; no sound-card/network-dependent failures are treated as default-suite regressions.
**If it fails:** report environment/hardware limitation separately from logic failures.

## 5. Final validation

Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `cargo fmt --check` | exit 0 |
| 2 | `cargo check --all-targets` | exit 0 |
| 3 | `cargo clippy --all-targets -- -D warnings` | exit 0 |
| 4 | `cargo test` | exit 0, no failures |
| 5 | `git diff --name-only -- tests/golden` | empty output |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | contiguous switch tests | `cargo test engine::` | exit 0 |
| AC2 | boundary/cursor tests | `cargo test player:: && cargo test engine::` | exit 0 |
| AC3 | incompatible/fallback tests | `cargo test engine:: && cargo test player::` | exit 0 |
| AC4 | queue invalidation tests | `cargo test player:: && cargo test engine::` | exit 0 |
| AC5 | bypass behavior tests | `cargo test player::` | exit 0 |
| AC6 | device cache tests | `cargo test engine::` | exit 0 |
| AC7 | queued failure handling tests | `cargo test engine:: && cargo test player::` | exit 0 |
| AC1, AC2 | human/ignored hardware smoke | `cargo test -- --ignored` | device smokes pass when hardware is available |
