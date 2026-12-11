# Build: 006 — Real 10-band equalizer

**Product doc:** `.opencode/docs/features/06-equalizer-dsp.md`
**Planned:** 2026-10-23 at commit f85bce3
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
Make the EQ panel actually shape audio with a real 10-band equalizer plus preamp, while preserving Ampwire's bit-perfect path when EQ is off or flat. The controls must persist and remain responsive during playback.

### 2.2 Read before step 1
- `src/audio/dsp.rs` — existing gain stage and shared params; EQ must integrate without breaking the unity bypass and RT-safety.
- `src/audio/engine.rs` — callback order is the integration point; tap happens between EQ and gain.
- `src/ui/equalizer.rs` — band order/labels and existing on/off rendering.
- `src/app.rs` — owns `UiState.eq_bands`, dispatch, and config dirty debounce.
- `src/config.rs` — config persistence pattern for `[audio]`/`[eq]` using `toml_edit`.
- `AGENTS.md` — DSP chain order, EQ bypass rules, and atomics-only callback rule.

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
1. **DSP order is fixed:** decode -> EQ (`process_eq`) -> spectrum tap -> volume/balance (`process_gain`) -> device.
2. **Callback is RT-safe:** no allocation, no lock, no I/O, no logging in audio callback.
3. **EQ bypass is real:** EQ off or flat leaves samples bit-identical and does not clear bit-perfect.
4. **Control path is lock-free:** UI writes EQ params and bumps `eq_version` (Release); callback reads (Acquire) and recomputes coefficients only on change.
5. **Config is safe:** `[eq]` values default/clamp; save preserves comments and does not overwrite unreadable config.

## 3. Preconditions

| Check | Command | Expect |
| --- | --- | --- |
| Working tree is known | `git status --short` | output reviewed |
| Base compiles | `cargo check --all-targets` | exit 0 |
| Base tests are green | `cargo test` | exit 0 |
| Goldens exist | `ls tests/golden` | 5 golden files present |

## 4. Steps

### Step 1 — Add pure EQ filter math
**Covers:** AC2, AC5, AC6, AC8
**Files:**
- create `src/audio/eq.rs`
- edit `src/audio/mod.rs` — export `eq` module

**Do:**
1. Define band constants and Q: `BAND_HZ = [60,170,310,600,1000,3000,6000,12000,14000,16000]`, `Q = 1.41`.
2. Implement RBJ peaking coefficients (Direct Form II Transposed), per-band/per-channel biquad state in `f64`.
3. Implement `Equalizer::new(sample_rate, channels)`, `set_gains(gains: [i8; 11])` where index 0 is preamp dB and 1..=10 are bands, and `process(&mut [f32])`.
4. Apply preamp (`10^(db/20)`), then active bands in order, then clamp to ±1.0 when EQ is active. Skip bands with gain 0 (inactive) and skip bands where `f0 >= 0.45 * sample_rate`.
5. Add unit tests: 0 dB identity coefficients, frequency response boost/cut behavior, bypass/bit-identical flat path, no NaN/inf across sample rates, high-band skip at low sample rate, clamp, channel independence.

```rust
pub const BAND_HZ: [f64; 10] = [60.0, 170.0, 310.0, 600.0, 1000.0, 3000.0, 6000.0, 12000.0, 14000.0, 16000.0];
pub const Q: f64 = 1.41;

pub struct Equalizer { /* sample rate, channels, preamp, per-channel filters, active bands */ }

impl Equalizer {
    pub fn new(sample_rate: u32, channels: usize) -> Self;
    pub fn set_gains(&mut self, gains: [i8; 11]);
    pub fn process(&mut self, frames: &mut [f32]);
}
```

**Red check:** run `cargo test eq::` after adding tests before wiring; new EQ tests fail until module exists.
**Validate:** `cargo test eq::`
**Expect:** exit 0, EQ tests pass.
**If it fails:** verify RBJ coefficient math and DF2T state update; confirm 0 dB is identity and bypass does not mutate buffers.

### Step 2 — Extend shared DSP params and split EQ/gain stages
**Covers:** AC1, AC5, AC8, AC9
**Files:**
- edit `src/audio/dsp.rs` — add EQ shared params, versioning, and split processing

**Do:**
1. Extend `SharedParams` with `eq_enabled: AtomicBool`, `eq_gains: [AtomicI32; 11]`, `eq_version: AtomicU32`.
2. Add `SharedParams::set_eq(&self, enabled: bool, gains: [i8; 11])` that writes gains, writes enabled, then bumps `eq_version` with `Release`.
3. Update `Dsp` to hold an `Equalizer`, seen version, and EQ active state. `Dsp::new` takes sample rate and channels.
4. Split processing into `process_eq(&mut [f32])` and `process_gain(&mut [f32])`. `process_eq` checks version with `Acquire`, recomputes gains only on change, and bypasses when off or flat. `process_gain` keeps existing gain/swap behavior.
5. Keep both methods allocation-free in steady state.

**Validate:** `cargo test dsp::`
**Expect:** exit 0.
**If it fails:** confirm version check happens in `process_eq` (before tap/gain) and flat active EQ is treated as bypass.

### Step 3 — Wire EQ stage into engine callback
**Covers:** AC1, AC2, AC9
**Files:**
- edit `src/audio/engine.rs` — call EQ before tap, then gain

**Do:**
1. Construct DSP with sample rate/channels.
2. In callback, run `dsp.process_eq` over popped frames, then push spectrum tap samples, then run `dsp.process_gain`.
3. Do not add allocations/locks/logging to callback.

**Validate:** `cargo test engine::`
**Expect:** exit 0.
**If it fails:** verify callback still processes only popped frames and stage order is EQ -> tap -> gain.

### Step 4 — Add EQ command and bit-perfect computation
**Covers:** AC1, AC3, AC4, AC9
**Files:**
- edit `src/player/mod.rs` — add `SetEq` command shape
- edit `src/player/real.rs` — apply EQ params and compute `eq_active`
- edit `src/player/mock.rs` — accept/record EQ command for tests/demo

**Do:**
1. Add `PlayerCommand::SetEq { enabled: bool, gains: [i8; 11] }`.
2. In `RealPlayer`, store/send EQ settings to shared params and track whether EQ is active (`enabled && any non-zero gain`).
3. Compute `format.bit_perfect` as lossless and unity volume/balance/swap and not EQ-active.
4. In `MockPlayer`, accept and optionally record last EQ command for tests.

**Validate:** `cargo test player::`
**Expect:** exit 0.
**If it fails:** ensure EQ-active means enabled and non-flat; flat/on must not clear bit-perfect.

### Step 5 — Wire UI actions and app state
**Covers:** AC1, AC3, AC4
**Files:**
- edit `src/action.rs` — add `EqToggle` and `EqReset`
- edit `src/keymap.rs` — default `o` and `0` in EQ scope
- edit `src/app.rs` — send EQ commands, handle toggle/reset, keep auto inert

**Do:**
1. Add actions `EqToggle` (`eq_on`, Eq scope, `o`) and `EqReset` (`eq_reset`, Eq scope, `0`). Update names/scopes/descriptions/all/defaults.
2. In app dispatch/handlers, toggling flips `ui.eq_on`; reset zeros all 11 gains (preamp included) and does not force-enable EQ.
3. After any EQ change (band move, toggle, reset), call `send_eq()` to dispatch `PlayerCommand::SetEq { enabled: ui.eq_on, gains: ui.eq_bands }` and mark config dirty.
4. Leave `ui.eq_auto` inert with no new action.

**Validate:** `cargo test keymap:: && cargo test app::`
**Expect:** exit 0.
**If it fails:** update keymap table/conflict tests for new EQ-scope bindings and ensure help overlay tests still fit.

### Step 6 — Persist EQ config
**Covers:** AC7
**Files:**
- edit `src/config.rs` — add `EqConfig`
- edit `src/app.rs` — restore/save EQ with existing debounce

**Do:**
1. Add `EqConfig { on: bool = true, preamp: i8 = 0, bands: [i8; 10] = [0;10] }` with serde defaults and add to `Config`.
2. Sanitize values to -12..=12. Save `[eq]` with `toml_edit`, including integer array helper as needed.
3. On startup (non-demo), restore `ui.eq_on`/`ui.eq_bands` and send EQ to player. Keep demo deterministic and non-persistent.
4. Reuse the existing config dirty debounce/quit flush.

```toml
[eq]
on = true
preamp = 0
bands = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

**Validate:** `cargo test config:: && cargo test app::`
**Expect:** exit 0.
**If it fails:** confirm config load clamps out-of-range values and save preserves comments.

### Step 7 — Final verification and docs
**Covers:** AC1, AC2, AC3, AC4, AC5, AC6, AC7, AC8, AC9
**Files:**
- edit `README.md` — document `o`/`0` and `[eq]` config
- edit `AGENTS.md` — keep DSP chain/order description accurate if needed

**Do:**
1. Update README keys/config examples for EQ.
2. Ensure AGENTS/architecture-facing notes still describe decode -> EQ -> tap -> gain -> device.
3. Run all required checks.

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0; no golden changes.
**If it fails:** stop and report the failing command/output.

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
| AC1 | app/player EQ command wiring | `cargo test app:: && cargo test player::` | exit 0 |
| AC2 | EQ frequency response tests | `cargo test eq::` | exit 0 |
| AC3 | toggle/bypass tests | `cargo test app:: && cargo test dsp::` | exit 0 |
| AC4 | reset behavior test | `cargo test app::` | exit 0 |
| AC5 | bit-identical bypass tests | `cargo test eq:: && cargo test dsp::` | exit 0 |
| AC6 | clamp test | `cargo test eq::` | exit 0 |
| AC7 | config round-trip/clamp tests | `cargo test config::` | exit 0 |
| AC8 | sample-rate safety tests | `cargo test eq::` | exit 0 |
| AC9 | bit-perfect marker tests | `cargo test player::` | exit 0 |
| AC1, AC3 | human listening check | manual | EQ audibly changes sound; toggle/reset behave as expected |
