# Build: 005 — Volume, balance and format line

**Product doc:** `.opencode/docs/features/05-volume-balance-format.md`
**Planned:** 2026-10-23 at commit 5c97b5c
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
Give local listeners keyboard control over loudness and stereo balance, make those settings persist, and show an honest format/bit-perfect line for the playing track. The change must keep the hi-fi path intact by applying gain only in the audio callback and bypassing processing at unity.

### 2.2 Read before step 1
- `src/audio/engine.rs` — engine thread owns the cpal stream and callback; callback must stay atomics/ring-buffer only and process only frames actually popped.
- `src/player/real.rs` — real player owns clock/format state and translates `PlayerCommand` into engine/shared-param updates; follow its existing command handling and snapshot construction.
- `src/app.rs` — app dispatch maps `Action` to `PlayerCommand`, owns debounced config save (`config_dirty_since`) and startup restore.
- `src/config.rs` — config load/save pattern uses serde defaults, `sanitize`, and comment-preserving `toml_edit` save; keep file permissions and do not overwrite unreadable config.
- `src/ui/player.rs` — player panel renders format line and sliders; keep existing truncation/layout behavior.
- `src/keymap.rs` and `src/action.rs` — adding a key means updating action enum/name/scope/description/all/defaults and the keymap table tests.
- `AGENTS.md` — DSP/gain rules: decode -> EQ -> spectrum tap -> volume/balance -> device; unity means no sample multiply; smoothing and swap semantics.

### 2.3 Commands

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `cargo test --test cli` | exit 0, selected tests pass |
| Run one unit test | `cargo test <module>::<name>` | exit 0, selected test passes |
| Run all tests | `cargo test` | exit 0, test summary reports no failures |
| Format check | `cargo fmt --check` | exit 0, no diff |
| Lint | `cargo clippy --all-targets -- -D warnings` | exit 0, no warnings/errors |
| Typecheck/build | `cargo check --all-targets` | exit 0 |

### 2.4 Conventions
1. **Never block a frame / callback stays RT-safe.** The cpal callback does no allocation, no locking, no I/O, no logging; it uses atomics and ring buffers only.
2. **DSP order is fixed.** decode -> EQ (`process_eq`) -> spectrum tap -> volume/balance (`process_gain`) -> device. Gain runs after tap and only over frames really popped.
3. **Bit-perfect means real bypass.** When volume is 100, balance is 0, swap is off, EQ is off/flat, and source is f32-exact/lossless as applicable, gain processing returns without touching samples.
4. **Errors are values and notices are fixed strings.** Do not match errors by text; user-facing device failures name the device and format.
5. **Config is safe.** `[audio]` defaults apply via serde; invalid config is not overwritten; save is debounced and respects read-only/unparseable config state.
6. **Action/keymap changes are complete.** Any new action updates enum, `name()`, `scope()`, `description()`, `all()`, `defaults()`, and keymap tests.

## 3. Preconditions

| Check | Command | Expect |
| --- | --- | --- |
| Working tree is known | `git status --short` | output reviewed; no unrelated edits are reverted |
| Base compiles | `cargo check --all-targets` | exit 0 |
| Base tests are green | `cargo test` | exit 0 |
| Golden fixtures exist | `ls tests/golden` | shows `40x3.txt 52x12.txt 80x24.txt 104x18.txt 160x45.txt` |

## 4. Steps

### Step 1 — Add pure DSP gain stage
**Covers:** AC1, AC2, AC5, AC7
**Files:**
- create `src/audio/dsp.rs`
- edit `src/audio/mod.rs` — export `dsp` module/types used by engine/player

**Do:**
1. Add `SharedParams` holding lock-free gain targets (`volume_gain`, `balance_left`, `balance_right` as atomic f32 bits) and `swap_channels` as an atomic bool.
2. Add `Dsp` with smoothed current gains and per-frame processing over interleaved samples.
3. Implement `volume_to_gain(v: u8) -> f32` as `(v / 100)^2` (constant exponent 2.0) and `balance_to_gains(b: i8) -> (f32, f32)` where center is `(1,1)`, left attenuates right, right attenuates left.
4. `Dsp::process` reads targets with relaxed ordering. If targets and current gains are unity and swap is off, return without touching samples. Otherwise smooth toward targets per frame (`cur += (target - cur) * 0.002`, snap when within `0.0001` of target), apply gain to frames actually in the buffer, and for stereo swap channels only after gain when enabled. For non-stereo, apply volume gain only and ignore balance/swap.
5. Add unit tests for volume curve, balance mapping, unity bit-identical buffer, smoothing settle/overshoot, balance stereo-only behavior, and swap behavior.

```rust
pub struct SharedParams {
    pub volume_gain: AtomicU32,
    pub balance_left: AtomicU32,
    pub balance_right: AtomicU32,
    pub swap_channels: AtomicBool,
}

pub struct Dsp {
    params: Arc<SharedParams>,
    channels: usize,
    cur_vol: f32,
    cur_l: f32,
    cur_r: f32,
}

impl SharedParams {
    pub fn set(&self, volume: f32, left: f32, right: f32);
    pub fn set_swap_channels(&self, swap: bool);
}

impl Dsp {
    pub fn new(params: Arc<SharedParams>, channels: usize) -> Self;
    pub fn process(&mut self, frames: &mut [f32]);
}

pub fn volume_to_gain(v: u8) -> f32;
pub fn balance_to_gains(b: i8) -> (f32, f32);
```

**Red check:** run `cargo test dsp::` after adding tests and before wiring the callback; new DSP tests fail because the module/functions do not exist yet.
**Validate:** `cargo test dsp::`
**Expect:** exit 0, DSP unit tests pass.
**If it fails:** check floating-point snap threshold (must settle to exact 1.0), and confirm swap happens after gain on stereo pairs only.

### Step 2 — Wire gain into engine callback
**Covers:** AC1, AC2, AC5, AC7
**Files:**
- edit `src/audio/engine.rs` — create `SharedParams`/`Dsp` and apply gain in callback after spectrum tap

**Do:**
1. Create `SharedParams` once in the engine startup path and pass an `Arc` clone to the callback/DSP.
2. In the callback, push mono tap samples first, then call `Dsp::process` only over the samples actually popped from the ring (never over padding silence).
3. Keep callback RT-safe: no allocations, locks, I/O, or logging.
4. Add/adjust engine-level test coverage proving padding silence is untouched and processed audio remains aligned to popped frames.

**Validate:** `cargo test engine::`
**Expect:** exit 0, engine tests pass including DSP wiring coverage.
**If it fails:** inspect callback fill path; ensure tap happens before gain and gain length equals popped sample count.

### Step 3 — Add player commands, snapshot fields, and format description
**Covers:** AC1, AC2, AC4, AC5, AC6
**Files:**
- edit `src/player/mod.rs` — add balance/swap command support types and format description helpers
- edit `src/player/real.rs` — handle volume/balance/swap commands and compute format/bit-perfect
- edit `src/player/mock.rs` — accept new commands for UI/demo parity

**Do:**
1. Add `PlayerCommand::SetBalance(i8)` and `PlayerCommand::SetSwapChannels(bool)`; keep `SetVolume(u8)`.
2. Extend `FormatInfo` with `bitrate_kbps: Option<u32>` and `lossless: bool`. Default mock format remains lossless, 44.1 kHz stereo, 16-bit, no bitrate, bit-perfect true.
3. Add `FormatInfo::describe()` and any small helper needed by the UI width ladder. Lossless renders codec/depth/rate/channels; lossy renders codec/kbps/rate/channels; omit unknown fields. Keep the existing golden-visible format shape.
4. In `RealPlayer`, handle volume/balance/swap before any empty-playlist early return. Clamp values, update shared params, and recompute bit-perfect as `lossless && volume == 100 && balance == 0 && !swap_channels` (and later `&& !eq_active`).
5. In `MockPlayer`, store balance/swap state so tests and demo stay coherent.

**Validate:** `cargo test player::`
**Expect:** exit 0, player tests pass.
**If it fails:** confirm command handling happens before transport empty-playlist guard and format description preserves the golden string.

### Step 4 — Surface format line and bitrate source
**Covers:** AC4, AC5, AC6
**Files:**
- edit `src/library/mod.rs` — capture bitrate from tags or size/duration estimate
- edit `src/ui/player.rs` — render format description with existing truncation rules

**Do:**
1. Add `bitrate_kbps` to track metadata. For lossy/tagged files use tag bitrate; if absent, estimate from file size and duration when both are known.
2. Copy codec/depth/rate/channels/lossless from decoder `StreamInfo` and bitrate from track metadata into `FormatInfo` when playback starts.
3. Update player UI to render `describe()` plus the existing bit-perfect marker location. Preserve existing width fallback behavior (drop channels then rate) and keep goldens unchanged.

**Validate:** `cargo test library:: && cargo test ui::`
**Expect:** exit 0, library and UI tests pass.
**If it fails:** check bitrate estimate units (kbps) and ensure default mock format still renders the original golden text.

### Step 5 — Add balance actions and keymap wiring
**Covers:** AC1, AC2
**Files:**
- edit `src/action.rs` — add `BalanceLeft`/`BalanceRight`
- edit `src/keymap.rs` — default `[` / `]`
- edit `src/app.rs` — dispatch balance changes and update notices/state as needed

**Do:**
1. Add `Action::BalanceLeft` and `Action::BalanceRight` with global scope, names `balance_left`/`balance_right`, defaults `[` and `]`, and help descriptions.
2. Update `Action::all()`, name/scope/description parsing/mapping, and defaults table.
3. In `App::dispatch`, adjust balance by ±5 using saturating/clamped arithmetic in i32 then clamp to -100..=100; send `PlayerCommand::SetBalance`.
4. Keep existing volume actions behavior and ensure demo/mock paths handle the new commands.

**Validate:** `cargo test keymap:: && cargo test app::`
**Expect:** exit 0, keymap table/conflict tests and app dispatch tests pass.
**If it fails:** update the keymap completeness/conflict tests and ensure the action is present in `all()` and defaults.

### Step 6 — Persist audio settings with debounce
**Covers:** AC3, AC9
**Files:**
- edit `src/config.rs` — add `[audio]` config
- edit `src/app.rs` — restore on startup, mark dirty, debounce save, flush on quit

**Do:**
1. Add `AudioConfig { volume: u8 = 100, balance: i8 = 0, swap_channels: bool = false }` with serde defaults and add `audio: AudioConfig` to `Config`.
2. Sanitize/clamp volume and balance. Save `[audio]` via `toml_edit` preserving comments and existing file mode/permissions behavior.
3. On non-demo startup, apply config audio values to the player before/when session starts.
4. On volume/balance/swap changes, update in-memory config and set a generic dirty timestamp (`config_dirty_since`); save after 500 ms of inactivity and flush on quit when dirty. Do not save in demo mode and do not overwrite unreadable config.

```toml
[audio]
volume = 100
balance = 0
swap_channels = false
```

**Validate:** `cargo test config:: && cargo test app::`
**Expect:** exit 0, config round-trip/clamp/comment-preservation and app debounce/startup tests pass.
**If it fails:** confirm save path follows existing read-only/unparseable guards and dirty timestamp is cleared after successful save.

### Step 7 — Explain silent/unplayable output and document controls
**Covers:** AC8, AC9
**Files:**
- edit `src/audio/engine.rs` — include device name and exact format in device-open/play errors
- edit `src/player/real.rs` — keep last reason in give-up notice path
- edit `README.md` — document `[audio]`, balance keys, swap_channels, and the device/format error

**Do:**
1. When device config/open fails, produce an error that names the device and requested `rate Hz channels`.
2. Preserve that reason in the user-visible give-up/skip notice instead of collapsing to a generic message.
3. Document volume/balance keys, `[audio]` config (including `swap_channels`), and the meaning of the device-format error.

**Validate:** `cargo test`
**Expect:** exit 0, full suite passes.
**If it fails:** ensure errors remain typed/fixed-format where required and no text-matching logic was introduced.

### Step 8 — Final verification
**Covers:** AC1, AC2, AC3, AC4, AC5, AC6, AC7, AC8, AC9
**Files:**
- edit `.opencode/docs/features/05-volume-balance-format.md` — only if implementing now; for this retrospective record, no code changes

**Do:**
1. Run formatting, checks, lint, and full tests.
2. Confirm goldens are unchanged.
3. Record that manual hardware checks (audible volume/balance, swap wiring, unsupported-rate message) were required for full confidence.

**Validate:** `cargo fmt --check && cargo check --all-targets && cargo clippy --all-targets -- -D warnings && cargo test`
**Expect:** all commands exit 0; `cargo test` reports no failures; `git diff -- tests/golden` is empty.
**If it fails:** stop and report the failing command and first relevant error.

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
| AC1 | volume gain/DSP tests + app dispatch tests | `cargo test dsp:: && cargo test app::` | exit 0 |
| AC2 | balance gain/DSP tests + app dispatch tests | `cargo test dsp:: && cargo test app::` | exit 0 |
| AC3 | config round-trip/startup debounce tests | `cargo test config:: && cargo test app::` | exit 0 |
| AC4 | format description and bitrate tests | `cargo test player:: && cargo test library:: && cargo test ui::` | exit 0 |
| AC5 | unity bypass and bit-perfect snapshot tests | `cargo test dsp:: && cargo test player::` | exit 0 |
| AC6 | bit-perfect false cases | `cargo test player:: && cargo test app::` | exit 0 |
| AC7 | smoothing/no-padding-mutation tests | `cargo test dsp:: && cargo test engine::` | exit 0 |
| AC8 | device-format error behavior | `cargo test player:: && cargo test engine::` | exit 0 |
| AC9 | swap config/DSP behavior | `cargo test dsp:: && cargo test config::` | exit 0 |
| AC8, AC9 | human hardware check | manual | volume/balance audible; swap corrects wiring; unsupported rate names device/format |
